# Automated checks

Run these commands from the repository root. Python tests cover command framing, telemetry, frontier planning, model-response validation, person alerts, and motion policy. The suite uses simulated inputs and local TCP sockets.

```bash
python -m pip install "numpy>=1.24,<3" "opencv-python-headless>=4.8,<5" "Pillow>=10" pytest
python -m pytest tests -q
```

The C++ suites exercise runtime messages, command gating, wheel geometry, and path following. Use a Linux environment with CMake, a C++17 compiler and nlohmann/json. [Build and run CTest](../docs/FINAL_DEMO.md#build-the-raspberry-pi-controller) · [C++ test sources](../robot/tests/)

The [field evidence](../docs/field-tests/) records separate supervised hardware trials. The [ROS 2 prototype](../ros2/) has its own workspace and test context.
