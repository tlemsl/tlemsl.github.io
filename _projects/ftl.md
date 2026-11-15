---
title: Flash Translation Layer
order: 110
period: 2022
org: Data Lab, DGIST
categories:
- System
image: /assets/img/projects/ftl.jpg
image_fit: contain
summary: Designed and implemented a page-mapping FTL for NAND flash and verified it on an FPGA SSD board.
tags:
- FTL
- SSD
- FPGA
links:
- label: Code
  url: https://github.com/tlemsl/FTL
---

## Background

NAND flash behaves very differently from a hard disk: any page can be read, but a page can only be written after its block is erased, so updates must be written out of place, and writing a page too often wears it out. The Flash Translation Layer (FTL) hides this behind a normal block interface.

## What I did

- Designed and implemented a page-mapping FTL with garbage collection.
- Verified it on a real FPGA-based SSD board and measured sequential / random read and write throughput.
