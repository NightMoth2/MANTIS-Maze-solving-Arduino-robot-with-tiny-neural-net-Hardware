# MANTIS: Maze-Solving Arduino Robot with Tiny Neural Net — Hardware
(This readme prepared by Copilot)

MANTIS is a hardware design project for an Arduino-based robot intended to navigate a maze, with a tiny neural network planned as part of its control system. This repository documents the robot-car electronics: the controller and motor connections, sensor interfaces, and supporting power circuitry.

The main robot-car schematic shows an Arduino Nano, an L293D motor driver, two DC drive motors, a servo, an HC-SR04 ultrasonic sensor, and TSSP58038 infrared receivers arranged for directional sensing. Supporting designs cover a current limiter for the robot and a selectable power-supply isolator intended to provide separate regulated supplies for the microcontroller and motors.

Power supply isolator
![Isolator](/PS_Isolator_01.jpg)

Current limiter
![Limiter](/RobotCar_01_CurrentLim.jpg)

## Repository contents

- [`Robot car schematic.pdf`](Robot%20car%20schematic.pdf) — robot-car electronics schematic.
- [`RobotCar_01_CurrentLim.pdf`](RobotCar_01_CurrentLim.pdf) and [`RobotCar_01_CurrentLim.jpg`](RobotCar_01_CurrentLim.jpg) — current-limiter design.
- [`RobotCar_01_CurrentLim_PB_01 upd.pdf`](RobotCar_01_CurrentLim_PB_01%20upd.pdf) — current-limiter perfboard layout.
- [`PS_Isolator_01 upd.pdf`](PS_Isolator_01%20upd.pdf) and [`PS_Isolator_01.jpg`](PS_Isolator_01.jpg) — power-supply isolator schematic.
- [`PS_Isolaror_01_PB_01 upd.pdf`](PS_Isolaror_01_PB_01%20upd.pdf) — power-supply isolator perfboard layout.

## Project status and scope

These files describe hardware designs, not a finished, verified robot. The main robot-car schematic is explicitly marked **NOT IMPLEMENTED**. Arduino firmware and the tiny-neural-network implementation are not included in this repository; the project title describes the intended robot, while this repository focuses on its hardware.
