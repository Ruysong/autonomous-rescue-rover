# ROS 2 prototype

This workspace captures the team's initial sensor and odometry experiments before the field demonstration. The [final driving stack](../docs/architecture/) uses the Python laptop runtime and C++ rover controller.

| Package | Purpose |
| --- | --- |
| [rover_sandbox](ros2_ws/src/rover_sandbox/) | Publish and subscribe to simulated wheel tick data. |
| [rover_localization](ros2_ws/src/rover_localization/) | Convert simulated encoder increments into incremental straight-line odometry. |

With ROS 2 Jazzy sourced, build the packages from the repository root.

```bash
source /opt/ros/jazzy/setup.bash
cd ros2/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 run rover_sandbox mock_encoder
```

In a second sourced shell, run `ros2 run rover_sandbox encoder_listener` or record `/wheel_ticks` with `ros2 bag record --topics /wheel_ticks`. The [ROS 2 prototype snapshot](https://github.com/Ruysong/autonomous-rescue-rover/tree/11f72e820556ee4150637497627d42c3479ab9da/ros2) preserves the development notes.
