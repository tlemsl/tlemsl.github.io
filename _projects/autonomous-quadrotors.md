---
title: Camera & LiDAR Quadrotors for Autonomous Flight
order: 25
period: ''
org: CoCEL, POSTECH
categories:
- Robot
- Control
- SLAM
image: /assets/img/projects/autonomous-quadrotors.jpg
summary: Two custom quadrotors built for indoor and outdoor autonomous flight, one with a 500 FPS camera and Jetson Orin NX running ORB-SLAM, the other with a Livox MID-360 LiDAR and an Intel NUC running FAST-LIO2, both flown with an SE(3) geometric controller.
tags:
- Quadrotor
- ORB-SLAM
- FAST-LIO2
- SE(3) Control
- Jetson Orin NX
links:
- label: 'Video: SE(3) controller'
  url: https://www.youtube.com/watch?v=EtA-Bhvo5A4
videos:
- id: EtA-Bhvo5A4
  title: Quadrotor SE(3) controller
gallery:
- src: /assets/img/projects/autonomous-quadrotors/indoor-flight.jpg
  caption: Indoor autonomous flight test
- src: /assets/img/projects/autonomous-quadrotors/camera-quad-920g.jpg
  caption: "Camera quadrotor: 500 FPS camera + Jetson Orin NX, 920 g"
- src: /assets/img/projects/autonomous-quadrotors/lidar-quad-944g.jpg
  caption: "LiDAR quadrotor: Livox MID-360 + Intel NUC, 944 g"
- src: /assets/img/projects/autonomous-quadrotors/lidar-quad-cad.jpg
  caption: CAD of the LiDAR quadrotor with a protective cage around the MID-360
---

## Overview

I designed and built two quadrotors for indoor and outdoor autonomous flight tasks. Both share the same control stack, an **SE(3) geometric controller**, but use different sensors for state estimation.

| | Camera quadrotor | LiDAR quadrotor |
| --- | --- | --- |
| Sensor | 500 FPS camera | Livox MID-360 LiDAR |
| Onboard computer | NVIDIA Jetson Orin NX | Intel NUC |
| State estimation | ORB-SLAM | FAST-LIO2 |
| Controller | SE(3) geometric controller | SE(3) geometric controller |
| Take-off mass | 920 g | 944 g |

## What I did

- Designed the frames and sensor mounts, including a carbon cage that protects the MID-360 LiDAR.
- Integrated the onboard computers, flight controllers and sensors on two sub-1 kg airframes.
- Connected visual SLAM (ORB-SLAM) and LiDAR-inertial odometry (FAST-LIO2) to an SE(3) geometric controller for autonomous flight.
