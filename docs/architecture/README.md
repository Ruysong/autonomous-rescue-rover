# RoverAid architecture

```text
Laptop
  Camera stream -> YOLO pose and ByteTrack -> person observations -> operator alert
                                         |
  LiDAR and odometry -> ScanSlam -> Planner -> reachable goals
                                         |          |
                                         +-----> AISelector
                                                    |
                                             validated waypoints
                                                    v
Raspberry Pi 4
  LiDAR and IMU -> wheel odometry -> map pose -> PathFollower
                                                    |
                                                CommandGate
                                                    |
                                                Kinematics
                                                    |
                                               USB serial
                                                    v
Pico 2
  Motor driver and steering servos <- PWM outputs
  Encoders and ultrasonic sensors  -> serial feedback back to the Pi
```

| Layer | Responsibility |
| --- | --- |
| [Perception and mission](../../laptop/mission/) | Tracks a person across frames, records viewing direction and rover pose, selects a frontier, and handles lighting transitions. |
| [Mapping and planning](../../laptop/navigation/) | Aligns scans to a 5 cm occupancy grid, identifies reachable frontiers, and searches the inflated free space with Dijkstra. The laptop sends the path and the correction from odometry to map coordinates. |
| [Onboard control](../../robot/src/) | Estimates motion from encoder counts and IMU yaw. Uses Pure Pursuit to follow map-frame waypoints. Checks command age, scan age and direction-dependent LiDAR clearance locally. |
| [Firmware](../../pico/main.py) | Applies drive and steering outputs, returns sensor readings, and removes drive output after a serial timeout. |

The laptop listens on TCP 9998 for the command channel and TCP 9997 for telemetry. The Pi opens both sockets. The application sends waypoints or manual commands to the Pi, while scans and state travel to the laptop. Each TCP message has a four-byte length followed by UTF-8 JSON. The camera uses a separate stream. [Protocol specification](../../shared/protocol/PROTOCOL.md) · [Hardware and USB serial](../HARDWARE_INTERFACE.md)

The operator receives alerts and can pause or stop independently of inference. Qwen receives structured map and vision observations and proposes an ID. The laptop validates the choice against the active map before sending a path, leaving motion outputs under the Pi and Pico controllers.

[Earlier design diagrams](https://github.com/Ruysong/autonomous-rescue-rover/tree/f8d16b8f68190ef8ada0f65fe65ef9d94d8b845f/docs/architecture) · [ROS 2 prototype](../../ros2/)
