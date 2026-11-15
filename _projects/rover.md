---
title: High-Speed Outdoor Rover (60 km/h)
order: 30
period: 2024
org: ETRI
categories:
- Robot
- Control
image: /assets/img/projects/rover.jpg
summary: Turned an RC car into an autonomous research platform reaching 60 km/h, with custom STM32 firmware and nonlinear MPC / H∞ control for navigation.
tags:
- STM32
- MPC
- Firmware
links: []
gallery:
- src: /assets/img/projects/rover/internals.jpg
  caption: Chassis, motor and firmware board
- src: /assets/img/projects/rover/system-diagram.jpg
  caption: Firmware signal flow
  fit: contain
- src: /assets/img/projects/rover/calibration.jpg
  caption: Command-to-actual acceleration / steering calibration
  fit: contain
- src: /assets/img/projects/rover/road-test.jpg
  caption: Road test
- src: /assets/img/projects/rover/outdoor.jpg
  caption: Outdoor mapping run
- src: /assets/img/projects/rover/lio-map.jpg
  caption: LiDAR-inertial mapping
---

## Overview

During my time at ETRI I turned an off-the-shelf RC car into a research rover that can drive autonomously at up to 60 km/h.

## Hardware & firmware

- STM32 firmware that reads the RC receiver, drives the ESC and steering servo over PWM, and talks to the onboard PC through a ring-buffered high-speed UART.
- Calibrated the mapping from commands to actual acceleration and steering angle.

## Localization & control

- Mapping and odometry with FAST-LIO2 and ORB-SLAM3.
- LiDAR global localization on a prebuilt point-cloud map using Quatro registration and Monte Carlo localization.
- Nonlinear model predictive control and H∞ control for path tracking.
