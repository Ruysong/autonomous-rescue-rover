# Laptop–Raspberry Pi protocol

The field build uses protocol **1.2** and advertises the mission-protection extension in telemetry. The laptop listens on two independent TCP connections. The Pi connects to both listeners, receives control messages, and sends state and scan updates.

| Laptop port | Application data direction | Payloads |
| --- | --- | --- |
| 9998 | Laptop → Pi | Mode, motion, path, pose correction, stop and protection |
| 9997 | Pi → laptop | Robot telemetry and LiDAR scans |

Camera frames use a separate stream. The Pi and Pico exchange [ASCII serial messages](../../docs/HARDWARE_INTERFACE.md#pi-to-pico-serial-protocol).

## Frame format

Each TCP message contains a four-byte unsigned payload length in big-endian byte order, followed by a UTF-8 JSON object. The payload limit is 65,536 bytes. The receiver reads the complete length and payload before parsing. Every object contains `_version` and `type`. Malformed payloads and invalid command fields are rejected.

```text
[4-byte payload length][UTF-8 JSON payload]
```

[Python framing](../../laptop/communication/framing.py) · [C++ framing](../../robot/src/communication/FramedSocket.cpp)

## Control messages

| Type | Required payload or role |
| --- | --- |
| `motion` | `source` is `manual` or `autonomous`. `steer_mode` is `normal` or `spin`. Linear velocity `v` is in m/s, curvature `kappa` in 1/m, and angular velocity `wz` in rad/s. Positive curvature turns left. |
| `set_mode` | Set `mode` to `manual` or `autonomous`. A mode change begins from a stop. |
| `path` | Path ID, target `speed` and ordered map-frame `[x, y]` waypoints in meters. Zero speed selects the configured default. An empty list cancels the path. |
| `pose_correction` | The map-from-odometry transform as `x`, `y` in meters and `yaw` in radians. |
| `stop` / `estop` / `resume` | Stop cancels the active path. E-stop latches. Resume requests clearance subject to local checks. |
| `protection` | Boolean `hold` and a finite `speed_limit` in m/s, from 0 to 0.5. |

Example path request during autonomous mode

```json
{
  "_version": "1.2",
  "type": "path",
  "id": 12,
  "speed": 0.10,
  "points": [[0.0, 0.0], [0.15, 0.02]]
}
```

The C++ parser bounds a path to 2,000 points and coordinates within ±1,000 m. The controller applies its configured motion limits. [Command parser](../../robot/src/communication/Protocol.cpp) · [Message definitions](../../laptop/communication/messages.py)

## Telemetry and scans

The 20 Hz rover loop sends telemetry at about 10 Hz. It publishes LiDAR scans on the telemetry connection as they become available.

| Type | Fields used during review |
| --- | --- |
| `telemetry` | Control mode and safety state, left/right duty, four steering angles, encoder ticks, ultrasonic distance, `odom_pose`, `map_pose`, `sensors`, and `follow`. Wheel duty is a controller output. |
| `scan` | Timestamp, sequence, odometry pose when the scan was captured and 360 `ranges_mm` bins. Bin zero is rover-forward, angles increase counterclockwise, and zero range indicates a missing return. |

Pose vectors are `[x, y, yaw]` in meters and radians. Steering angles are in degrees. Ultrasonic ranges are in centimeters. The order for four-corner arrays is front-left, front-right, rear-left, rear-right. Common follower states include `following`, `reversing`, `blocked`, `no_scan`, and `reached`.

## Stop and timeout behavior

The command gate checks the selected mode and the freshness of motion. The supplied configuration uses a 500 ms command timeout. Lost command connections, stale scans and a local obstruction in the requested direction can also stop motion. The Pico has a separate serial timeout.

The laptop repeats protection messages every 150 ms. After protection is enabled, a gap of 500 ms latches a protection hold. Clearing requires a fresh clear message, an explicit resume, and usable local state. The field runtime verifies the Pi advertises `protection_supported` before enabling that path. [Command gate](../../robot/src/control/CommandGate.cpp) · [Protection sender](../../laptop/mission/protection_link.py)

## Compatibility

The Pi parser retains `drive` and `stop` from the 1.0 bench protocol. Version 1.1 introduced modes, velocity requests and extended telemetry. Use 1.2 with the field application for paths, pose correction and LiDAR scans. [Live setup](../../docs/FINAL_DEMO.md)
