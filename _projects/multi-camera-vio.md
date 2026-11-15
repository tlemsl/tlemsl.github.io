---
title: Multi-Camera Visual-Inertial SLAM
order: 70
period: 2023 – 2024
org: URL Lab, KAIST
categories:
- SLAM
image: /assets/img/projects/multi-camera-vio.jpg
summary: Extended ORB-SLAM3 / HFNet-SLAM to multi-camera rigs with non-overlapping fields of view, tackling scale ambiguity during initialization, for a last-mile delivery robot.
tags:
- ORB-SLAM3
- VIO
- Multi-Camera
links: []
gallery:
- src: /assets/img/projects/multi-camera-vio/pipeline.jpg
  caption: Tracking and local mapping pipeline
  fit: contain
---

## Overview

As a research intern at the KAIST Urban Robotics Lab, I worked on LVIO / LVI-SLAM for a last-mile delivery robot equipped with four cameras whose fields of view do not overlap.

## What I did

- Extended a state-of-the-art visual-inertial SLAM system (HFNet-SLAM, based on ORB-SLAM3) to use multiple cameras.
- Studied the **scale ambiguity** that appears when initializing visual odometry on such rigs: each camera's structure-from-motion is only up to scale, while the camera extrinsics are metric.
- Showed that with pure translation the scale is unobservable, but rotational motion yields a unique scale that satisfies the extrinsics.
