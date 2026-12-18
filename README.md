# Digital Twin of a Biped Walking Robot

A six-servo biped walking robot reproduced as a Unity digital twin. The robot is based on an open-source Arduino-controlled biped design and has been migrated to an ESP32 controller.

## System Overview

| Element | Detail |
| --- | --- |
| Mechanism | Biped walking robot driven by six servos |
| Controller | ESP32, migrated from an Arduino Uno |
| Twin | Unity model assembled from the robot CAD parts |
| Link | Serial connection to the controller, with a wireless link under development |

## Capabilities

- Walking gait executed on the physical robot
- Unity model articulated from the CAD parts and driven from the same commands as the hardware
- Connection status and a single start command intended to move the robot and the twin together

## In Development

- Stable longer strides without inertial feedback
- Wireless link between the controller and the Unity application

## Repository Status

The Unity project and firmware are being added progressively.

## Author

Mueen U Din - Mechatronics Engineering, Air University, Islamabad
