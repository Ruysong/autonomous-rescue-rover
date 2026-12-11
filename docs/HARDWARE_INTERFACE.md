# Hardware interface

The field rover uses a Raspberry Pi 4 for acquisition and onboard control and a Raspberry Pi Pico 2 for drive and steering. The Pi sends motion over USB CDC. The six DC motors share two drive channels.

```text
Raspberry Pi 4
  USB CDC (/dev/ttyACM0) -> Pico 2 -> MDD10A left and right banks (three motors each)
                                -> four MG996R steering servos
                                <- two middle-wheel encoders and four HC-SR04 sensors
  I2C1 (0x29)          <- BNO055 IMU
  USB (/dev/ttyUSB0)  <- RPLIDAR C1
  USB (/dev/video0)   <- Logitech C270 camera
```

## Pi to Pico serial protocol

Send one ASCII record per line, terminated with `\n`. [Firmware](../pico/main.py) · [Pi bridge](../robot/src/hardware/PicoBridge.cpp)

| Direction | Record | Meaning |
| --- | --- | --- |
| Pi → Pico | `C,<v_left>,<v_right>,<a_fl>,<a_fr>,<a_rl>,<a_rr>` | Requested duty in the range −1 to 1 and steering angles in degrees. A zero angle centres steering. |
| Pi → Pico | `E` / `R` | Latch / clear Pico emergency stop. |
| Pico → Pi | `S,<ms>,<enc_l>,<enc_r>,<d_fl>,<d_fr>,<d_rl>,<d_rr>,<flags>` | 20 Hz status with time since boot, two encoder counts and four distances. Range is in centimetres. `-1` signals no return. |
| Pico → Pi | `X,<reason>` | Command rejection. The reason is `unknown` or `parse`. |

The flags are bit values 1 for serial timeout, 2 for E-stop, 4 for clamped commands, and 8 for startup before a drive command. The firmware samples one ultrasonic sensor per cycle. Each sensor updates at about 5 Hz.

The Pico holds drive at zero before it receives a valid command. After 300 ms without one, it stops drive and centres steering. The firmware caps duty at 0.6 with a 2.0/s slew limit. It caps steering to ±30° with a 180°/s slew limit. A single process owns the serial port during operation.

## Pico 2 pin map

FL, FR, RL and RR refer to the front-left, front-right, rear-left and rear-right corners.

| Channel | GPIO |
| --- | --- |
| MDD10A left DIR / PWM | 4 / 5 |
| MDD10A right PWM / DIR | 20 / 21 |
| Steering FL / FR / RL / RR | 18 / 6 / 19 / 7 |
| Middle-wheel encoder left A / B | 8 / 9 |
| Middle-wheel encoder right A / B | 16 / 17 |
| Ultrasonic FL trigger / echo | 0 / 1 |
| Ultrasonic FR trigger / echo | 2 / 3 |
| Ultrasonic RL trigger / echo | 10 / 11 |
| Ultrasonic RR trigger / echo | 12 / 13 |

The front-right and rear-left ultrasonic sensors face down. The other two face up. The mounted RPLIDAR runs at 460800 baud. The inverted IMU mounting, steering signs and dimensional settings are recorded in [rover.json](../robot/config/rover.json). Use the [navigation calibration checks](AUTONOMY.md#coordinates-and-calibration) when transferring that configuration to another build.
