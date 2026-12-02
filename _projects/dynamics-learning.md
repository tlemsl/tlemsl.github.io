---
title: Lie-Group-Based Robot Dynamics Learning
order: 10
featured: true
status: Ongoing
period: 2024 – present
org: CoCEL, POSTECH
categories:
- Learning
- Control
image: /assets/img/projects/dynamics-learning.jpg
image_fit: contain
summary: Learning robot dynamics directly on the pose manifold so that learned models respect the geometry and symmetries of rigid-body motion, and using them for model predictive control.
highlights:
- On-manifold equivariant graph neural networks (OM-EGNN) for multi-step robot dynamics prediction on ℝⁿ × SO(n).
- SE(2)+ morphological equivariant network for sample-efficient mobile robot dynamics.
- Handling asynchronous, low-rate localization data with Lie-group B-spline interpolation for variable-Δt dynamics.
tags:
- Lie Groups
- Equivariance
- GNN
- MPC
links:
- label: NeurIPS WS (World Models)
  url: https://openreview.net/forum?id=rUGxNEMmbr
- label: Poster (World Models)
  url: /assets/posters/world-models-2026-om-egnn.pdf
- label: NeurIPS WS (NeurReps)
  url: https://openreview.net/forum?id=chmEx79pb4
- label: Poster (NeurReps)
  url: /assets/posters/neurreps-2026-om-egnn.pdf
- label: ICCAS 2025
  url: https://ieeexplore.ieee.org/abstract/document/11301277/
gallery:
- src: /assets/img/projects/dynamics-learning/problem.jpg
  caption: "Problem setup: from a history of poses, velocities and controls, the model predicts the future poses of the vehicle"
  fit: contain
- src: /assets/img/projects/dynamics-learning/equivariance.jpg
  caption: "Equivariance of the update: a change of world frame g leaves the tangent-space vectors identical, so the prediction transforms with g"
  fit: contain
- src: /assets/img/projects/dynamics-learning/horizon-rmse.jpg
  caption: "Position RMSE over the prediction horizon on the 2D Ackermann-steering task: OM-EGNN vs. canonicalized sequence models (a) and graph baselines (b)"
  fit: contain
- src: /assets/img/projects/dynamics-learning/mppi-traces.jpg
  caption: "Closed-loop MPPI traces on four reference trajectories. Euclidean lifts leave the circle and lemniscate, while OM-EGNN tracks them"
  fit: contain
---

## Motivation

Model predictive control is only as good as its model. First-principles models miss effects such as tire slip, actuator delay and drag, while generic neural networks ignore the structure of rigid-body motion: poses live on Lie groups rather than in Euclidean space, and the dynamics should not change when the world frame is rotated or translated.

## Method

The figure above shows a single pose update of **OM-EGNN (On-Manifold Equivariant Graph Neural Network)**.

- **Manifold-valued nodes.** A history of states becomes a graph whose nodes carry the robot pose on the product manifold of translation and rotation (ℝⁿ × SO(n)), together with Euclidean features such as body-frame velocity and control input.
- **Receiver-local tangent coordinates.** Each node expresses its neighbours' poses relative to itself with the logarithm map. These local coordinates do not change when the whole scene is moved to another reference frame, so messages built from them are equivariant.
- **Update and retract.** The displacement update is computed in the tangent space and mapped back onto the pose manifold with the exponential map, instead of adding raw coordinates as a standard E(n)-EGNN does.
- **Tangent residual.** A standard EGNN can only move a node along scalar-weighted combinations of pairwise displacements; a robot starting from rest has none. A learned tangent-space residual escapes that span, which matters for control-driven motion, while keeping the equivariance.

## Results

- **Planar Ackermann-steered vehicle:** mean-horizon position RMSE of 0.026 m, versus 0.033 m for the best canonicalized sequence model and 0.047 m for the best Euclidean EGNN lift; the gap grows with the prediction horizon.
- **Spatial quadrotor (NeuroBEM):** lowest position RMSE (0.018 m), where Euclidean graph baselines fail on SO(3) attitude.
- **Closed loop:** inside an MPPI controller, OM-EGNN gives the best progress, success rate and tracking error on feasible 2D trajectories.
