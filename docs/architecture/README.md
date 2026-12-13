# System architecture

RoverAid separates decisions about where to search from the timed control loop that moves the rover. The laptop chooses a reachable goal and sends waypoints. The Raspberry Pi 4 and Pico 2 turn those waypoints into motor and steering outputs under local motion checks.

```text
Operator laptop
  Camera stream -> YOLO Pose + ByteTrack -> person observations -> operator alerts
  LiDAR scans + encoder/IMU odometry -> occupancy grid -> reachable frontiers
  Frontiers + observations + mission state -> Qwen -> validate goal -> map-frame path
       |  Waypoints and odometry-to-map correction     ^  Scans, pose, status
       v                                               |
Raspberry Pi 4
  Encoder counts + IMU yaw -> wheel odometry
  Corrected pose + waypoints -> Pure Pursuit -> motion request
  Motion request + local LiDAR checks -> CommandGate -> wheel duty and steering
       |  USB serial commands                          ^  Encoder and range feedback
       v                                               |
Pico 2
  Serial watchdog -> motor PWM and steering servos
```

## Follow one search decision

1. **Map.** The Pi timestamps LiDAR scans against its wheel-odometry history. The laptop aligns the scans to a 5 cm occupancy grid and estimates the correction from the odometry frame to the map frame.
2. **Choose.** The planner looks for reachable boundaries of unexplored space. Qwen receives candidate IDs, travel costs and recent person observations as structured metadata. It proposes a goal ID and a reason.
3. **Validate and follow.** The laptop checks the proposal against the current mission and map. The Pi applies the same frame correction and uses Pure Pursuit to follow the waypoints. Its command gate checks scan clearance, command freshness and stop states.
4. **Report.** A confirmed track produces an operator alert with the image-side direction and the rover pose. The operator can pause or latch an E-stop while the model is still running.

## Source map

| Function | Entry point |
| --- | --- |
| Laptop runtime, replay and operator console | [run_explore.py](../../laptop/navigation/run_explore.py) and [dashboard.py](../../laptop/navigation/dashboard.py) |
| Person detection and alerts | [person_detector.py](../../laptop/perception/person_detector.py) and [person_alert.py](../../laptop/mission/person_alert.py) |
| Frontier generation, mapping and AI | [planner.py](../../laptop/navigation/planner.py), [slam.py](../../laptop/navigation/slam.py) and [ai_selector.py](../../laptop/mission/ai_selector.py) |
| Pi control and motion checks | [main.cpp](../../robot/src/main.cpp), [PathFollower.cpp](../../robot/src/navigation/PathFollower.cpp) and [CommandGate.cpp](../../robot/src/control/CommandGate.cpp) |
| Low-level drive and steering | [Pico firmware](../../pico/main.py) and [Pi serial bridge](../../robot/src/hardware/PicoBridge.cpp) |

The Pi connects to two TCP listeners on the laptop. Waypoints and commands travel over port 9998. Scans and telemetry travel over port 9997. Messages use a four-byte length prefix and UTF-8 JSON. The camera stream uses a separate channel. [Protocol specification](../../shared/protocol/PROTOCOL.md) · [Hardware and USB serial](../HARDWARE_INTERFACE.md)

[Autonomous navigation](../AUTONOMY.md) · [Mission AI](../MISSION_AI.md) · [Field results](../field-tests/)
