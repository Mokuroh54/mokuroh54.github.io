---
layout: page
title: How LLM agents share information
description: A multi-agent environment for studying communication through shared notes
importance: 2
category: research
---

**Independent research, Sep 2026–present**

I built a browser-based multi-agent environment where LLM agents can communicate through shared documents and persistent notebooks. Its logging separates three things: whether an agent was *exposed* to a peer's information, whether it *retrieved* that information itself, and whether it *reused* it.

In small exploratory runs, agents readily reused peer notes that were placed in their context, sometimes copying a peer's wrong answer. However, they never opened peer notebooks unprompted, and they shared findings only when told to (0/4 runs uninstructed vs. 4/4 instructed). These are early, small-sample observations.
