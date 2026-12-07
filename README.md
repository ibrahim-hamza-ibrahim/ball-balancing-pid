# ball-balancing-pid
PID-controlled ball balancing system using Arduino and MATLAB.
# Ball on Beam – PID Controller

A real-time ball-on-beam balancing system. An Arduino reads the ball position
from a VL53L1X time-of-flight sensor and drives a servo motor that tilts the
beam, using a tuned PID controller with anti-windup protection.

![Demo](docs/demo.gif)

## Features
- Real-time position control of an unstable system
- PID controller with anti-windup protection
- Distance sensing with VL53L1X (ToF)
- Model and response validated in MATLAB/Simulink

## Hardware
| Component | Purpose |
|---|---|
| Arduino (add model) | Main controller |
| VL53L1X | Ball position sensing |
| Servo motor | Beam actuation |
| Beam + frame | Mechanical structure |

## Software
- Arduino C/C++ (firmware)
- MATLAB / Simulink (modeling and validation)

## How it works
1. The VL53L1X measures the distance to the ball.
2. The error between the measured position and the setpoint is calculated.
3. The PID controller outputs a servo angle to tilt the beam.
4. Anti-windup limits the integral term when the servo saturates.

## Results
Add your real numbers here, for example:
- Settling time: __ s
- Overshoot: __ %
- Steady-state error: __ mm

## PID parameters
Kp = __ , Ki = __ , Kd = __

## Repository structure
```
src/    Arduino firmware
sim/    MATLAB / Simulink files
docs/   Photos, GIF/video, wiring diagram
```

## Author
Ibrahim Hamza – Embedded & Mechatronics Engineer
