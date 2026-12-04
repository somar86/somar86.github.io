---
title: "Thermal Modeling of Liquid- and Air-Cooled GPU Racks"
excerpt: "A verified 3D finite-volume thermal model of a 72-GPU rack with hybrid direct-to-chip liquid and air cooling, built to evaluate rack cooling designs in seconds rather than with a CFD run for each one."
order: 8
toc: true
tags: [thermal modeling, data centers, finite volume, digital twins, HPC]
header:
  teaser: /assets/images/projects/gpu-rack-thermal-modeling/rack-section-through-hottest-gpu.png
---

**Role:** Formulation, implementation, and verification · **Organization:** SLB

## Overview

AI-training racks such as the NVIDIA GB200/GB300 NVL72 pack 72 GPUs into a stack of compute trays. **Direct-to-chip (D2C) cold plates** remove most of that heat, but the rest flows into the trays and the air between them. I developed a **3D finite-volume thermal model** of the rack that couples conduction in every tray with the air flowing through every gap, so cooling designs can be evaluated quickly.

## The problem

Even when most of the GPU heat goes to liquid, the air still carries a large share of the rack's heat. Whether a design keeps the GPUs within their limits depends on how heat spreads in the trays, how well it transfers to the air, and how the air heats up as it crosses the rack. Full CFD answers this for one design at a time and is too slow to explore the design space. Designers need a fast, verified model.

## Approach

- **Conjugate heat transfer on one grid:** trays and air on a single finite-volume grid, with upwind advection in the air gaps and heat-transfer coefficients at the solid–air faces
- **Fast solves:** the steady state is one sparse linear solve (about 10 s). Heat-up uses implicit, unconditionally stable time stepping
- **Sensitivity studies** across the main design and operating inputs

## Verification

- Reproduces the **MATLAB PDE Toolbox** solution to **0.016 K** over a 0–300 s heat-up
- Matches **exact gap-conduction and heat-spreading solutions** to **0.09 K**
- Energy balance closes to about **10⁻⁸ W** at steady state

## Results

{% include figure popup=true image_path="/assets/images/projects/gpu-rack-thermal-modeling/rack-section-through-hottest-gpu.png" alt="Temperature section through the rack along the airflow" caption="Steady-state temperature on a vertical section through the hottest GPU: nine trays (thin bands) separated by air gaps, with air entering from the left." %}

- **Heat-up:** after a full-power step, the rack reaches 95% of its steady temperature rise in about 12 minutes
- The model resolves the temperature of every tray and every air gap, so the hottest GPUs and the limiting design inputs can be found in seconds

## Impact

- Evaluates cooling design options in seconds instead of running a CFD case for each
- Identifies what to measure next to make absolute temperatures predictive: heat-sink performance against air speed, and the liquid share against coolant flow, to be calibrated against CFD or rack thermocouple data
