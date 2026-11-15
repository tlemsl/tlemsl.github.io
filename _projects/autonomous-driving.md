---
title: 'Autonomous Driving: Hyundai IONIQ & ERP42'
order: 80
period: 2020
org: DGIST UGRP · Hyundai Motor Group
categories:
- Control
image: /assets/img/projects/ioniq-mptg.jpg
summary: Dynamic obstacle avoidance with a Model Predictive Trajectory Generator and GPS-based autonomous parking, on top of an IMU driver, software GPS/INS and CARLA / Morai simulation bridges over ROS.
tags:
- MPC
- GPS/INS
- CARLA
links:
- label: 'Video: IONIQ obstacle avoidance'
  url: https://www.youtube.com/watch?v=KWBubw8ciBU
- label: 'Video: ERP42 obstacle avoidance'
  url: https://www.youtube.com/watch?v=E_8HAf1OwA8
- label: 'Video: Autonomous parking'
  url: https://www.youtube.com/watch?v=-xkI9TswtBQ
videos:
- id: KWBubw8ciBU
  title: Dynamic obstacle avoidance with MPTG — Hyundai IONIQ
- id: E_8HAf1OwA8
  title: Dynamic obstacle avoidance with MPTG — ERP42
- id: -xkI9TswtBQ
  title: Autonomous parking with GPS and geometric tracking
gallery:
- src: /assets/img/projects/autonomous-driving/erp42-night.jpg
  caption: ERP42 night test
---

## Overview

An undergraduate group research program at DGIST supported by Hyundai Motor Group, building an autonomous driving stack on a Hyundai IONIQ Electric and an ERP42 platform.

## What I did

- Wrote an IMU driver and a software GPS/INS.
- Local planning with a **Model Predictive Trajectory Generator** (state-space sampling-based trajectory optimization), with geometric tracking and MPC for control.
- Dynamic obstacle avoidance and GPS-based autonomous parking.
- Simulation bridges to CARLA and Morai over ROS.
