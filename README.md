# RoverAid

RoverAid is a six-wheel rover for supervised disaster reconnaissance. It maps an unfamiliar indoor space with LiDAR, searches reachable areas, and reports person sightings to the operator. Local motion checks stay active while the laptop maps and runs AI inference.

Software Capstone Design · Sungkyunkwan University · Fall 2026

[**Watch the final demo (10:04)**](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4) · [Field results and recordings](docs/field-tests/) · [System architecture](docs/architecture/) · [Replay a recorded run](docs/FINAL_DEMO.md#rebuild-a-field-map-without-the-rover)

[<img src="docs/field-tests/field-preview.gif" width="620" alt="RoverAid driving on grass and searching indoor courses">](https://media.githubusercontent.com/media/Ruysong/autonomous-rescue-rover/main/docs/field-tests/RoverAid_Final_Demo.mp4)

## What RoverAid does

- **Searches beyond the mapped area.** The planner finds reachable *frontiers*, the edges between known free space and unexplored space. Qwen selects from those frontiers using map costs and recent person observations.
- **Reports what the camera sees.** YOLO Pose and ByteTrack track people across frames. The operator sees confirmed sightings with a track ID, image-side direction, and the rover pose at the time of observation.
- **Continues mapping through camera cover.** When the stream still delivers dark frames and LiDAR scans are fresh, the mission can switch to LiDAR-only exploration. Visual reporting resumes after the camera recovers.
- **Checks motion onboard.** The Raspberry Pi follows validated paths and checks local clearance, scan age, and command freshness. The Pico 2 applies drive and steering outputs and times out stale serial commands.

## Field results

| Chapter | What to look for | Evidence |
| --- | --- | --- |
| **00:05** · Grass slope | Manual ascent and descent on grass. | [Original footage](docs/field-tests/source-footage/01-grass-slope/) |
| **01:01** · Elevator lobby | Tracking of passing pedestrians and a lower commanded speed cap near the approach zone. | [Session and recording](docs/field-tests/2026-11-27/125706/) |
| **02:56** · Glass walkway | Side-wall returns, a blocked doorway, and a separate pedestrian pause test at 04:42. | [Session and recordings](docs/field-tests/2026-11-27/131523/) |
| **05:12** · Normal L-course | Autonomous search checks an empty branch, changes direction, and reports a person on the right. | [Map and event timeline](docs/field-tests/2026-11-27/133158/) |
| **08:13** · Camera-cover L-course | 70.12 s in LiDAR-only mode, then a person alert 2.58 s after visual search resumes. | [Mode changes and event timeline](docs/field-tests/2026-11-27/135144/) |

The two L-courses were supervised autonomous searches. The operator ended each trial with an E-stop. The [field evidence index](docs/field-tests/) explains how each video was matched to its session and where the evidence has limits.

## Find the implementation

| Area | Start here |
| --- | --- |
| Laptop | [Perception, mapping, goal selection and operator console](laptop/) |
| Raspberry Pi | [C++ control, path following and local safeguards](robot/) |
| Pico 2 | [Motor and steering firmware](pico/) |
| Interfaces | [Laptop–Pi message specification](shared/protocol/PROTOCOL.md) and [Pi–Pico serial interface](docs/HARDWARE_INTERFACE.md#pi-to-pico-serial-protocol) |
| Reproduce and verify | [Offline replay and live setup](docs/FINAL_DEMO.md) · [Automated tests](tests/) |
| Development history | [ROS 2 prototype](ros2/) · [Field-test software commit](https://github.com/Ruysong/autonomous-rescue-rover/commit/f8d16b8f68190ef8ada0f65fe65ef9d94d8b845f) |

[Documentation index](docs/)
