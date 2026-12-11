# Manual control

The operator console sends manual motion requests to the Pi at 20 Hz. The Pi's command gate checks the mode, freshness, and local motion constraints. The Pico 2 applies wheel duty and steering.

| Input | Behaviour |
| --- | --- |
| Hold **LB** | Enable motion while held. Release it to send stop. |
| Left stick | Forward or reverse and steering, including diagonal movement. |
| **RT** | Scale the manual speed request from 30% to 100% of the configured command limit. |
| **A** | Normal steering. The front and rear steering angles oppose each other. |
| **B** | Spin request. The shipped rover configuration disables this mode. |
| **Back** | Latch emergency stop. |
| **Start** | Handle the current drive state, including mode selection. Use the console to review and re-arm after a stop. |

The final demo uses a standard XInput gamepad. The controls are shown in the operator console. The Pi's command age limit is 500 ms under the supplied configuration. The Pico has its own 300 ms serial timeout.

Use the [integrated launcher](FINAL_DEMO.md) for a connected session. Bench tests can use `rover_controller --pico mock`. Keep the Pico serial port assigned to one controlling process. Steering trim, motor direction, and channel assignments are recorded in the [hardware guide](HARDWARE_INTERFACE.md) and [reference configuration](../robot/config/rover.json).

[Gamepad commands](../laptop/teleop/controller.py) · [Command gate](../robot/src/control/CommandGate.cpp) · [Control tests](../robot/tests/control_tests.cpp)
