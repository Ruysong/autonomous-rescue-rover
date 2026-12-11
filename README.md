# RoverAid

A six-wheel search rover built for the Software Capstone Design course at Sungkyunkwan University, Fall 2026. On an unmapped indoor course it can choose a route, report a person to the operator, and keep mapping when a covered camera leaves LiDAR as its usable sensor.

[**Watch the final demonstration · 10 min 04 s**](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4)  ·  [Field logs and maps](docs/field-tests/)  ·  [Filmed software revision](https://github.com/Ruysong/autonomous-rescue-rover/tree/field-demo-2026-11-27)

[<img src="docs/field-tests/field-preview.gif" width="620" alt="Five short excerpts: a grass slope, elevator lobby, glass passage, and two autonomous classroom searches">](docs/field-tests/RoverAid_Final_Demo.mp4)

## What the field tests showed

| Video chapter | What to look for |
| --- | --- |
| 00:05 · Grass slope | The operator drives uphill and downhill on grass. |
| 01:01 · Elevator lobby | YOLO tracks passing pedestrians. The controller lowers its speed cap near a person. |
| 02:56 · Glass walkway | Side-wall returns appear on the map. The path follower stops at the closed door. A separate pedestrian pause test starts at 04:42. |
| 05:12 · Normal L-course | The rover changes direction after exploring an empty branch and reports a person on the right. |
| 08:13 · Camera-cover L-course | The rover spends 70.12 s mapping in LiDAR-only mode and reports a person 2.58 s after vision returns. |

## How the rover works

```text
Operator laptop (Python)                 Raspberry Pi 4 (C++)          Pico (MicroPython)
Camera -> YOLO tracks                     LiDAR + IMU                  Encoders + ultrasonics
Scans + odometry -> map -> frontiers      Wheel odometry               Motors + steering
Qwen selects a reachable frontier         Path following
Planner sends waypoints  ------------->  Command checks  ---------->  Wheel outputs
Dashboard / Foxglove     <-------------  Pose, scans and telemetry  <---  Sensor readings
```

A frontier is a reachable point on the edge of mapped space. Qwen chooses among the candidates supplied by navigation using map and camera observations. The Pi follows the path and checks motion locally. A person alert records the track and viewing direction. The operator issued the final E-stop in both L-course runs.

## Where to look

| Purpose | Repository entry |
| --- | --- |
| Code used as the final demo reference | [`field-demo-2026-11-27`](https://github.com/Ruysong/autonomous-rescue-rover/tree/field-demo-2026-11-27) pins `jh/final-demo`. Start with the [demo guide](https://github.com/Ruysong/autonomous-rescue-rover/blob/f8d16b8f68190ef8ada0f65fe65ef9d94d8b845f/docs/FINAL_DEMO.md) or [architecture diagrams](https://github.com/Ruysong/autonomous-rescue-rover/tree/f8d16b8f68190ef8ada0f65fe65ef9d94d8b845f/docs/architecture). |
| Evidence for the five scenarios | [Field-test index](docs/field-tests/) on `main` links the film, timestamped sessions and classroom event timelines. |
| Original camera and console views | [`jh/final-demo-media` media archive](https://github.com/Ruysong/autonomous-rescue-rover/tree/8d2806e032298210c5dfaf1f5e097ab835ffbe60/docs/demo-evidence/final-presentation) contains the five source folders. |

Team 2 · Kang Yeon Woo, Lee Jinseong and Song Junhyuk.
