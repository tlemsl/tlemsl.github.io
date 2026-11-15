---
title: EMG-Based Upper-Limb Exoskeleton
order: 50
period: 2022
org: DGIST UGRP
categories:
- Robot
- Learning
image: /assets/img/projects/exoskeleton.jpg
summary: Built an exoskeleton that estimates human joint torque from EMG signals with a TCN and assists upper-limb motion with PID torque control over CAN.
tags:
- EMG
- TCN
- CAN
links: []
gallery:
- src: /assets/img/projects/exoskeleton/emg-test.jpg
  caption: EMG measurement test
- src: /assets/img/projects/exoskeleton/fabrication.jpg
  caption: Fabrication
- src: /assets/img/projects/exoskeleton/pid-torque.jpg
  caption: Measured vs. motor torque under PID control
  fit: contain
---

## Overview

An undergraduate group research project at DGIST to build an exoskeleton that assists upper-limb motion based on the wearer's muscle activity.

## What I did

- Estimated human joint torque from electromyography (EMG) signals with a temporal convolutional network (TCN).
- Controlled the exoskeleton motor with a PID torque controller.
- Wrote a CAN communication kernel module to send commands to the motor.
- Built and assembled the hardware.
