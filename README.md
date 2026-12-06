# mqtt-iothub-bridge

A small Java service (2025) that subscribes to an MQTT topic carrying device telemetry, flattens each reading into its own message, and sends those messages to Azure IoT Hub on a fixed interval.

## What it does

- Connects to Azure IoT Hub as a device (Azure IoT device SDK, MQTT transport) and to an MQTT broker (Eclipse Paho, username and password auth).
- Subscribes to one topic and keeps the most recent payload.
- Every 30 seconds, parses that payload and sends one IoT Hub message per reading.

Expected input on the MQTT topic:

```json
{
  "timestamp": 1756121229,
  "hardwareId": "3",
  "readings": { "energy": 11904.837, "power": 12.4 }
}
```

Messages sent to IoT Hub, one per entry in `readings`:

```json
{ "timestamp": 1756121229, "tagName": "energy", "value": 11904.837, "deviceName": "<device name>", "deviceID": "3" }
{ "timestamp": 1756121229, "tagName": "power",  "value": 12.4,      "deviceName": "<device name>", "deviceID": "3" }
```

## How it works

```
MQTT broker --(subscribe)--> MqttCallback.messageArrived
                                   |  stores payload in a volatile field (latest wins)
                                   v
              ScheduledExecutorService (1 thread, every SEND_INTERVAL_SECONDS)
                                   |  parse JSON (Jackson), one message per readings.<tag>
                                   v
              DeviceClient.sendEventAsync --> Azure IoT Hub   (result logged via callback)
```

## Tech stack

Java 8+, Maven, Azure IoT device SDK (`iot-device-client`), Eclipse Paho MQTT v3, Jackson, SLF4J with `slf4j-simple`.

## How to run

Prerequisites:

- JDK 8 or newer, Maven 3.6+
- An Azure IoT Hub with a registered device and its device connection string
- An MQTT broker (for example Mosquitto or HiveMQ)

Configuration is read from environment variables. All five are required, and the program stops at startup if one is missing. See `.env.example`.

| Variable | Purpose |
| --- | --- |
| `IOT_HUB_DEVICE_CONNECTION_STRING` | Device connection string from IoT Hub |
| `MQTT_BROKER` | Broker URI, for example `tcp://localhost:1883` |
| `MQTT_TOPIC` | Topic to subscribe to |
| `MQTT_USERNAME`, `MQTT_PASSWORD` | Broker credentials |

The forwarding interval is the `SEND_INTERVAL_SECONDS` constant (30).

```bash
export IOT_HUB_DEVICE_CONNECTION_STRING="HostName=...;DeviceId=...;SharedAccessKey=..."
export MQTT_BROKER="tcp://localhost:1883"
export MQTT_TOPIC="devices/telemetry"
export MQTT_USERNAME="..."
export MQTT_PASSWORD="..."

cd IoTDevice-Cloud-Service
mvn compile exec:java
```

The main class is already configured in the pom for `exec:java`. Stop with Ctrl+C. To watch messages arriving, use Azure IoT Explorer or `az iot hub monitor-events`.

## Project structure

```
IoTDevice-Cloud-Service/
  pom.xml                                              dependencies, exec:java main class
  src/main/java/com/socomech/MqttToIotHubBridge.java   the whole bridge
.env.example                                           required environment variables
```

## Design notes

- **Receive and send are decoupled.** The MQTT callback only records the latest payload, and a single scheduled thread does parsing and sending. This caps the IoT Hub message rate at one batch per interval, whatever the device publish rate, which helps with IoT Hub message quotas. The cost is that readings between ticks are dropped.
- **Wide to narrow.** One device payload with many readings becomes one `(timestamp, tagName, value)` message per reading. Downstream routing and querying then never need to know each device's field layout.
- **Device identity, not service identity.** The bridge authenticates to IoT Hub as a device (`DeviceClient`), so IoT Hub's per-device features (routing, monitoring, device twins) apply to it.
- **Asynchronous sends.** `sendEventAsync` with a callback keeps the scheduler thread from blocking on network round trips. Failures are logged.

## Limitations and next steps

- If no new MQTT message arrives, the last payload is re-sent every interval, which duplicates data. Clear the field after sending, or track a sequence number.
- Readings published between ticks are lost. If every reading matters, use a bounded queue and drain it each tick.
- There is no MQTT reconnect: Paho automatic reconnect is not enabled, and `connectionLost` only logs.
- `mvn package` produces a thin jar that `java -jar` cannot run. Add the Maven Shade or Assembly plugin for a runnable artifact.
- The device name in outgoing messages is a hardcoded string, a new `ObjectMapper` is created on each tick, and there are no tests.
