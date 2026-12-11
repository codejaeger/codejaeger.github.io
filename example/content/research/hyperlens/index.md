---
title: "HyperLens: Behavior-Guided Exploration of Optical Design Spaces for Discovering Diverse Lens Designs"
tags:
  - "computational-optics"
  - "computer-vision"
  - "deep-learning"
date: 2026-12-10
venue: "Arxiv Preprint"
authors:
  - "Hisham Hanif"
  - name: "Debabrata Mandal"
    url: "https://codejaeger.github.io"
  - name: "Praneeth Chakravarthula"
    url: "https://www.cs.unc.edu/~cpk/"
path: "research/hyperlens"
excerpt: "A quality-diversity search approach for structured optical design space exploration that recovers canonical lens designs and diverse high-performance alternatives in hours."
selected: true
cover: "./preview.png"
links:
  - name: "arxiv"
    url: "https://arxiv.org/abs/2612.13732"
priority: 5
---

## Abstract

Designing high-performance lens systems is a difficult, iterative process, heavily dependent on the initial design configuration in a highly non-convex optimization landscape. Existing automated methods typically optimize a single solution or produce unstructured candidate sets, revealing little about the broader space of viable designs. HyperLens treats ab initio lens design as a structured design space exploration problem. Rather than following a single optimization path, it uses quality-diversity search guided by Seidel aberration coefficients to map a broad range of candidate designs, avoiding premature convergence and escaping local minima. A single run recovers canonical designs and viable alternatives with comparable performance across lens systems of increasing complexity, reducing the automated design process to hours.

## Key Contributions

- **Quality-Diversity Search**: Applies quality-diversity optimization to explore the lens design space broadly, producing a structured archive of diverse, high-performance designs rather than a single local optimum.
- **Aberration-Guided Behavior Space**: Uses Seidel aberration coefficients as behavior descriptors to guide exploration and prevent premature convergence.
- **Canonical Design Recovery**: Demonstrates recovery of known canonical lens designs alongside novel alternatives in a single automated run.
- **Scalable Design Exploration**: Scales to lens systems of increasing complexity, reducing hours-long manual design iteration to automated exploration.
