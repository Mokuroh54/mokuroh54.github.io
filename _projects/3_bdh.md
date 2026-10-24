---
layout: page
title: Training dynamics of BDH
description: Why encoder norms grow in Pathway's Baby Dragon Hatchling
importance: 1
category: research
---

**Independent research, Aug 2026–present**

Baby Dragon Hatchling (BDH) is a recurrent, state-space-style language model from Pathway. Training it, I noticed that its encoder norms grow steadily. Using recurrent-state comparisons and finite-difference gradient checks, I found that one contributing cause is that backpropagation is truncated at the boundaries of each recurrent window.

Connecting gradients across windows reduced encoder norm growth and lowered validation loss. I saw this on two small-model seeds and on a 38M-parameter run trained on 66M byte-level tokens on an H100, where validation loss dropped from 0.939 to 0.896.
