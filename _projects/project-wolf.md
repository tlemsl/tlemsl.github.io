---
title: 'Project Wolf: High-Payload, High-Speed Quadruped Robot'
order: 20
featured: true
status: Ongoing
period: 2025 – present
org: CoCEL, POSTECH
categories:
- Robot
- Control
image: /assets/img/projects/project-wolf/riding-test.jpg
summary: Designing and building a ~40 kg quadruped robot that aims to carry a 90 kg payload and run at up to 6 m/s.
highlights:
- 'Target: 90 kg payload (on par with Barry) and 6 m/s top speed (on par with Unitree B2) at ~40 kg body mass.'
- Cheetah-inspired design that keeps the front legs and redesigns only the back legs, which carry most of the load while running.
- Coupled four-bar back leg with a short foot link to cut knee torque demand; RL locomotion policy trained in simulation.
tags:
- Legged Robot
- Hardware
- Mechanism Design
- Reinforcement Learning
links:
- label: 'Video: Wolf v0 stand-up test'
  url: https://www.youtube.com/watch?v=5C9yQrANZRU
videos:
- src: /assets/video/project-wolf/stand-test.mp4
  poster: /assets/img/projects/project-wolf/stand-test-poster.jpg
  title: Wolf standing on a safety gantry
- src: /assets/video/project-wolf/stepping-test.mp4
  poster: /assets/img/projects/project-wolf/stepping-test-poster.jpg
  title: Sim2Real failure video lol
- id: 5C9yQrANZRU
  title: Wolf v0 — stand-up test (broken back leg)
- src: /assets/video/project-wolf/back-leg-motion.mp4
  poster: /assets/img/projects/project-wolf/back-leg-motion-poster.jpg
  title: Back leg four-bar linkage — motion study in CAD
- src: /assets/video/project-wolf/rl-sim.mp4
  poster: /assets/img/projects/project-wolf/rl-sim-poster.jpg
  title: RL locomotion policy training in simulation
gallery:
- src: /assets/img/projects/project-wolf/wolf-v0.jpg
  caption: Wolf v0 assembled in the lab
- src: /assets/img/projects/project-wolf/body-electronics.jpg
  caption: Body frame with onboard electronics and emergency stops
- src: /assets/img/projects/project-wolf/back-leg-built.jpg
  caption: Built back leg with the coupled four-bar linkage
- src: /assets/img/projects/project-wolf/leg-test-stand.jpg
  caption: Single-leg test on a test stand
- src: /assets/img/projects/project-wolf/disassembled.jpg
  caption: Wolf with its legs detached from the body
- src: /assets/img/projects/project-wolf/cad-3d.jpg
  caption: Full-body CAD
  fit: contain
- src: /assets/img/projects/project-wolf/cad-side.jpg
  caption: Full-body CAD, side view
  fit: contain
- src: /assets/img/projects/project-wolf/cad-front.jpg
  caption: Full-body CAD, front view
  fit: contain
- src: /assets/img/projects/project-wolf/back-leg-cad.jpg
  caption: Back leg with coupled four-bar linkage
  fit: contain
- src: /assets/img/projects/project-wolf/back-leg-kinematics.jpg
  caption: Back leg kinematics — the knee actuator drives the ankle through the coupled linkage
  fit: contain
---

## Motivation

Quadruped robots can cross terrain that wheeled and tracked robots cannot, yet today they are used almost only for inspection. Raising payload capacity would open up new applications such as carrying loads in the field. Barry (ETH Zurich, RA-L 2023) showed that a quadruped can carry a large payload, but its knee actuators trade velocity for torque, which limits agility. Project Wolf aims to build a robot that carries a heavy payload **and** moves fast.

| Spec | Target |
| --- | --- |
| Max payload | 90 kg (same as Barry) |
| Max speed | 6 m/s (same as Unitree B2) |
| Body mass | ~40 kg (lighter than Barry) |

## Approach

- **Learning from the cheetah.** When a cheetah runs, its back legs support up to 70% of its body mass, while the front legs mainly steer and brake. The working hypothesis is that redesigning **only the back legs** is enough to get cheetah-like agility.
- **Front legs** inherit Barry's design parameters.
- **Back legs** use a coupled four-bar linkage, similar to the legs of cats and dogs. The knee actuator also drives the ankle through the linkage, giving extra velocity and torque gain, and a short foot link keeps the torque requirement low.
- **Actuator check.** Joint torque–velocity distributions were collected in simulation for both high-payload and high-velocity scenarios to check the actuator selection.
- **Controller.** A reinforcement-learning (PPO) policy outputs desired joint positions that a PD controller tracks.

## Status

- **Hardware:** Wolf v0 has been assembled. Its first stand-up test ended with a broken back leg, so the back leg is being reinforced for the next version.
- **Controller:** the RL policy transfers sim-to-sim, but it is not yet stable.
