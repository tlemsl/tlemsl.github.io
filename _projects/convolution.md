---
title: Convolution Filter Optimization
order: 120
period: 2022
org: System Programming course
categories:
- System
image: /assets/img/projects/convolution.jpg
image_fit: contain
summary: Up to 70% faster image convolution without im2col, using cache locality, quantization, ILP, multithreading and AVX SIMD.
tags:
- SIMD
- Optimization
links: []
gallery:
- src: /assets/img/projects/convolution/line-convolution.jpg
  caption: Line convolution approach for spatial locality
  fit: contain
---

## Overview

A system programming course project: make an image convolution filter as fast as possible without using im2col (convolution lowering).

## What I did

- Proposed a line-based convolution that walks the target row to improve spatial locality.
- Combined it with quantization, instruction- and data-level parallelism, multithreading and AVX SIMD.
- Achieved up to a 70% speed-up over a straightforward implementation, benchmarked on Apple M1, Intel i5 and Xeon Silver.
