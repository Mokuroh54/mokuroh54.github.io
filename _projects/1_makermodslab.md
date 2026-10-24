---
layout: page
title: MakerModsLab
description: Data collection, policy training, and inference for low-cost robot arms
importance: 1
category: robotics
github: https://github.com/makermods-robotics/makermodslab
---

**MakerMods internship, Jun–Sep 2026** · [GitHub](https://github.com/makermods-robotics/makermodslab)

MakerModsLab is a hobbyist-friendly robotics platform built on HuggingFace's LeLab. It covers the whole loop: collecting demonstrations, training policies (ACT, SmolVLA), and running them on three robot-arm platforms, including the SO-101.

- **Remote GPU inference.** Policies are served from Modal to local robots. Tailscale handles discovery and signaling, and LiveKit streams camera frames and actions.
- **Low-latency MolmoAct2.** I cut end-to-end latency from 1,200 ms to 500 ms on an H100 using BF16, flow-step tuning, and streaming optimizations. I also added latency-adaptive action prefetching and causal Butterworth filtering to smooth motion.
- **Customer deployment.** I deployed three bimanual robot systems at Dream Labs. That meant integrating and calibrating hardware, hosting MakerModsLab on their infrastructure, and debugging live data-collection workflows.

<!-- TODO: add a short demo GIF/video here, e.g.
{% include video.liquid path="assets/video/makermodslab.mp4" class="img-fluid rounded z-depth-1" controls=true %}
-->
