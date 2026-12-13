# Raspberry Pi controller

The C++17 runtime reads the Pi sensors, consumes the laptop's path and mode messages, and sends motion to the Pico 2. Local checks apply to both manual and autonomous motion. [Build and test](../docs/FINAL_DEMO.md#build-the-raspberry-pi-controller)

| Area | What to read |
| --- | --- |
| Entry point | [src/main.cpp](src/main.cpp) connects sensors, control, telemetry and the network. |
| Local checks | [src/control/CommandGate.cpp](src/control/CommandGate.cpp) checks source, stop state and freshness before applying motion. |
| Navigation | [src/navigation/Odometry.cpp](src/navigation/Odometry.cpp) estimates pose. [src/navigation/PathFollower.cpp](src/navigation/PathFollower.cpp) follows map-frame waypoints. |
| Hardware | [src/hardware/](src/hardware/) contains the LiDAR, IMU and Pico drivers. |
| Calibration | [config/rover.json](config/rover.json) records geometry, units, sensor offsets and control limits. |

[Protocol](../shared/protocol/PROTOCOL.md) · [Hardware wiring](../docs/HARDWARE_INTERFACE.md) · [Control and navigation tests](tests/)
