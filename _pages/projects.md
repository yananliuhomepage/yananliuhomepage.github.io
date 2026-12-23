---
layout: page
title: Research
permalink: /projects/
description: Research directions in quantum control.
nav: true
nav_order: 2
---

Quantum technologies will only be as good as our ability to control them. Real quantum systems are open, noisy, delayed and imperfect, and the controller itself must often be a quantum system. My research builds the control theory for this regime: how to steer, stabilize and protect quantum states when measurement disturbs the system, when noise is structured and unknown, and when classical intuition about feedback no longer applies.

Three questions organize the work:

## Feedback in a quantum world

Classical feedback assumes we can observe a system without changing it and act on it from outside. Neither holds at the quantum scale. I study measurement-based and coherent feedback for open quantum systems — Lyapunov and fault-tolerant designs that keep working under time delay, parameter drift and component faults, and that can prepare and hold fragile states such as entanglement. The goal is feedback that is provably stable, not merely tuned until it works.

## Learning and optimization for quantum controllers

Many quantum control problems have no tractable analytic solution: the dynamics are nonlinear, the cost landscape is rugged, and the controller may itself be a dynamical quantum device. I develop learning-based and evolutionary optimization methods that design controllers directly against performance objectives, bringing modern machine learning into quantum control while keeping physical realizability in view.

## Noise as a signal, not just an enemy

Decoherence is usually treated as something to endure. Structured noise, however, carries information: a spectator qubit can listen to the environment that disturbs its neighbour, and that listening can be turned into mitigation. I work on sensing, characterizing and cancelling random telegraph noise and related imperfections, so that quantum hardware can correct for its own environment in real time.

Together, these directions aim at quantum systems that are robust by design — controlled, learned and self-correcting — on the path from laboratory demonstrations to dependable quantum computation, sensing and communication.

See [Publications](/publications/) for the full list.
