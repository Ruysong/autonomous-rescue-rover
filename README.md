# RoverAid

RoverAid is a six-wheel rover for supervised disaster reconnaissance in unfamiliar indoor spaces. It builds a LiDAR map, chooses where to search next, and reports person sightings to the operator. Onboard controllers check motion while the laptop handles mapping and AI inference.

Software Capstone Design · Sungkyunkwan University · Fall 2026

[**Watch the final demonstration (10:04)**](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4) · [Field evidence](docs/field-tests/) · [Architecture](docs/architecture/) · [Run or replay](docs/FINAL_DEMO.md)

[<img src="docs/field-tests/field-preview.gif" width="620" alt="RoverAid drives a grass slope, tracks people, and searches two classroom courses">](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4)

## What the system does

- **Searches an unmapped area.** The planner finds reachable boundaries between mapped and unexplored space. A local Qwen model chooses among those goals using map costs and recent YOLO tracking observations.
- **Adapts when the camera is covered.** The rover can continue mapping from fresh LiDAR scans after the mission controller approves a mode change. It resumes visual search when the camera and detector recover.
- **Keeps motion checks onboard.** The Raspberry Pi follows paths and checks scan and command freshness. The Pico 2 applies motor and steering outputs and monitors its serial link.

```text
Operator laptop   Camera -> person tracks       LiDAR + odometry -> map
                  Observations + reachable frontiers -> Qwen -> path
                         |  Waypoints / commands       ^  Scans / state
                         v                             |
Raspberry Pi 4    Odometry -> path tracking -> motion checks
                         |  USB serial                 ^  Encoder / range data
                         v                             |
Pico 2            Motor duty / steering         Encoders / ultrasonics
```

## Field results

| Video chapter | Observed result |
| --- | --- |
| 00:05 · Grass slope | The operator drives uphill and downhill on grass. |
| 01:01 · Elevator lobby | The camera tracks passing pedestrians. The controller lowers its speed cap near a person. |
| 02:56 · Glass walkway | LiDAR shows side-wall returns. The follower stops at a closed door. A pedestrian pause and resume test starts at 04:42. |
| 05:12 · Normal L-course | The rover checks an empty branch, changes direction, and reports a person on the right. |
| 08:13 · Camera-cover L-course | Mapping continues for 70.12 s in LiDAR-only mode. A person alert follows 2.58 s after vision returns. |

The operator ended both autonomous searches with an emergency stop. The [evidence index](docs/field-tests/) provides recordings, maps, and timestamped events for each matched trial.

## Repository guide

| Location | Contents |
| --- | --- |
| [laptop/](laptop/) | Python operator console, perception, mapping, frontier planning, and local AI |
| [robot/](robot/) | Raspberry Pi C++ controller, odometry, path following, and motion checks |
| [pico/](pico/) | MicroPython firmware for motor duty, steering, encoders, and ultrasonic sensors |
| [shared/protocol/](shared/protocol/) | Command, telemetry, and framing specification |
| [scripts/](scripts/) and [tests/](tests/) | Launchers and automated runtime checks |
| [docs/](docs/) and [ros2/](ros2/) | Operating guides, field evidence, and the earlier ROS 2 prototype |

The [field-demo snapshot](https://github.com/Ruysong/autonomous-rescue-rover/tree/field-demo-2026-11-27) identifies the software revision used as the November 27 test reference.

