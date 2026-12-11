---
title: "Compact Snapshot Meta-Optic HDR Camera for Handheld, Edge-Deployable Imaging"
tags:
  - "computational-optics"
  - "metalens"
  - "hdr-imaging"
  - "computer-vision"
  - "deep-learning"
date: 2026-11-20
venue: "Research Square Preprint"
authors:
  - name: "Praneeth Chakravarthula"
    url: "https://www.cs.unc.edu/~cpk/"
  - "Zhihan Peng"
  - name: "Debabrata Mandal"
    url: "https://codejaeger.github.io"
  - "Yujie Wang"
  - "Zihao Zou"
  - "Myunghoo Lee"
  - "Arka Majumdar"
  - "Johannes Fröch"
path: "research/snapshot-hdr"
excerpt: "A 2×3 metalens array camera that captures six exposure levels in a single snapshot for motion-free HDR imaging, reconstructed on a portable Jetson Orin Nano edge device."
selected: true
cover: "./preview.png"
links:
  - name: "preprint"
    url: "https://www.researchsquare.com/article/rs-11254042/v1"
priority: 5
---

## Abstract

We present a compact snapshot HDR camera based on a 2×3 metalens array with engineered transmittance levels. The array simultaneously captures six differently attenuated exposures in a single sensor frame, extending dynamic range by approximately 23 dB over a conventional single-aperture camera while completely eliminating inter-exposure motion artifacts. Spatially varying blur and aberrations introduced by the metalens optics are handled by content- and position-adaptive filters paired with a lightweight restoration network (DAFNet, 15.3M parameters). The full pipeline runs on an NVIDIA Jetson Orin Nano (8 GB) at 2.7 fps for 256×256 and 8.5 fps for 128×128 inference, enabling handheld, mobile-class HDR imaging.

## Key Contributions

- **Single-Snapshot HDR**: A 2×3 metalens array encodes six exposure levels in one frame, eliminating motion ghosting inherent to temporal burst HDR methods.
- **23 dB Dynamic Range Extension**: Engineered transmittance across the array significantly extends HDR over single-aperture cameras.
- **Edge-Deployable Reconstruction**: DAFNet (15.3M parameters) runs on a Jetson Orin Nano — 20× less compute and 18× less power than a workstation GPU.
- **Compact Form Factor**: 2.5 mm optical track length, handheld prototype demonstrated on real high-contrast, low-light, and fast-moving scenes.
