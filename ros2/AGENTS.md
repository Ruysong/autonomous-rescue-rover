# Development guidance for the ROS 2 prototype

This guidance covers `ros2/`. Workflows for the field software are in the [project guide](../README.md).

- Develop and test with simulated wheel data under ROS 2 Jazzy. Record whether results came from simulation or physical hardware.
- Preserve package interfaces, topic names, coordinate frames, units, Pico messages, and shared command contracts unless the requested change includes an interface migration.
- Follow the hardware configuration for the target vehicle when using the bench scripts. Check the documented stop path before applying power. Confirm any physical deployment separately.
- Record changes and verification under `docs/daily_notes/` when making changes to this prototype. Keep logs free of device credentials.

The [original prototype guidance](https://github.com/Ruysong/autonomous-rescue-rover/blob/11f72e820556ee4150637497627d42c3479ab9da/ros2/AGENTS.md) is preserved with the development notes.
