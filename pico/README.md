# Pico 2 firmware

[main.py](main.py) is the MicroPython firmware used by the field rover. It receives drive and steering commands over USB serial, returns encoder counts and ultrasonic readings, and drives the motor and steering outputs. The serial watchdog stops drive when valid control messages stop arriving.

The [hardware interface guide](../docs/HARDWARE_INTERFACE.md) lists wiring, serial commands, telemetry fields and GPIO assignments. The Pi communicates through [PicoBridge.cpp](../robot/src/hardware/PicoBridge.cpp). [pico_teleop.py](pico_teleop.py) is a standalone bench utility that requires sole access to the serial port.
