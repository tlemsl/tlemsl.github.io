---
title: Real-Time Linux for Robots
order: 100
period: 2022 – 2023
org: Data Lab, DGIST
categories:
- System
image: /assets/img/projects/rt-linux.jpg
summary: Built PREEMPT-RT kernels for embedded boards (Jetson Nano), kernel modules and dockerized kernel development / CI environments for real-time control.
tags:
- PREEMPT-RT
- Kernel
- Docker
links: []
---

## Motivation

It started with one question from a control engineer: *can your controller guarantee real-time? Is Ubuntu even a real-time OS?* That question led me to take computer science fundamentals seriously and add it as a second major.

## What I did

- Compiled and deployed PREEMPT-RT Ubuntu kernels on embedded boards such as the Jetson Nano.
- Wrote device drivers and kernel modules, including a UART module for debugging Android kernel boot.
- Extended Valgrind to analyze memory-access patterns for optimization.
- Set up fully dockerized kernel development environments with CI, and used ROS 2's real-time APIs on top of RT kernels.
