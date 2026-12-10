---
title: "Modeling Relative Velocity with a Browser Docking Game"
description: "Students compare two controlled approaches in a browser model of spacecraft docking. They use the ship and station-port velocity arrows and the readout to explain why a ship can move quickly relative to the screen yet slowly relative to the port."
date: '2026-12-10'
draft: true
author: "PlayDrop Team"
subjects:
- Physical Science
- Computer Science
grade_levels:
- 6-8
stem_discipline: "Physics, game design, data literacy"
materials: "One web browser per pair, or one projected browser for a shared class trial; a timer; paper or a table with columns for pulse duration, ship speed, port speed, relative speed, and observation. The linked simulation is playable without an account or installation. For learners who cannot use the controls, offer a partner-operated or teacher-projected trial and read the three numeric values aloud."
tags:
- CRAFT
- relative velocity
- motion
- simulation
- scientific modeling
- game design
---

# Modeling Relative Velocity with a Browser Docking Game

## Overview

Students compare two controlled approaches in a browser model of spacecraft docking. They use the ship and station-port velocity arrows and the readout to explain why a ship can move quickly relative to the screen yet slowly relative to the port.

- **Grade Level:** 6-8
- **Subject Area:** Physical Science, Computer Science
- **STEM Discipline:** Physics, game design, data literacy
- **Estimated Duration:** One 50-minute class period
- **Author:** PlayDrop Team

## CRAFT Cycle

### C — Contextualize (Why This Matters)

Ask whether two bicycles moving east at the same speed get closer together. Draw the two velocity arrows and subtract them by comparing endpoints. Connect the example to spacecraft docking, where crews must match motion as well as position and orientation.

**Career Connection:** Spacecraft guidance engineer or physics-simulation programmer

### R — Reframe (Address the Misconception)

**Common Misconception:** Students may expect the ship to stop when the thrust button is released, or assume good alignment alone is enough to dock.

**Correct Understanding:** Thrust changes velocity; releasing the control does not erase the ship’s velocity. Docking requires sufficiently small relative speed as well as alignment. The model’s visual arrows and readout represent motion relative to the port, which is moving as the station turns.

### A — Assemble (I Do → We Do → You Do)

**I Do — Teacher Demonstrates:**  
Open the [PlayDrop orbital docking simulation](https://www.playdrop.ai/create/learn/make-an-orbital-docking-game#playtest). Show the ship, rotating station, and port. Ask the class why the orange relative-speed value can be nonzero even when the ship’s white speed starts at zero. Use the visible cyan arrow to identify the port’s motion. The simulator is a simplified two-dimensional model. It uses a modeled docking threshold of less than 2 units per second and alignment within 10 degrees.

**We Do — Guided Practice:**  
Use reset to start each run from the same position. Pick a direction and agree on one consistent observation interval, such as three seconds after releasing the thrust button. Use keyboard arrow controls with focus inside the simulator, or press the visible on-screen rotation and thrust arrows. Point out the readout at the start and after a short thrust pulse. Ask students to describe what the ship does after the pulse ends and how the orange relative-speed value compares with the white ship-speed value. In a sample desktop run with a half-second pulse, ship speed was about 6.0 when thrust stopped and remained about 6.0 three seconds later. The port speed was about 9.1 throughout, while the relative-speed reading changed from about 12.7 to 10.3 as the port continued to rotate. Exact values depend on timing.

**You Do — Independent/Group Practice:**  
In pairs, give one person the controls and the other the recording sheet; switch roles after two trials. Reset for each trial. Keep the initial orientation and observation interval as similar as you can. Compare two runs by changing only the duration of the thrust pulse (for example, about half a second versus one second). Record thrust duration, white ship speed, cyan port speed, orange relative speed and whether the ship coasted or contacted the station. If contact interrupts the measurement, make both pulses shorter and repeat. Draw the directions of the ship and port velocity arrows for one run; explain why subtracting only speed magnitudes can give the wrong answer when directions differ.

**Materials Needed:**  
One web browser per pair, or one projected browser for a shared class trial; a timer; paper or a table with columns for pulse duration, ship speed, port speed, relative speed, and observation. The linked simulation is playable without an account or installation. For learners who cannot use the controls, offer a partner-operated or teacher-projected trial and read the three numeric values aloud.

### F — Fortify (Verify Understanding)

**Formative Assessment:** Ask students to predict whether a contact at a relative speed of 4 units per second will dock when the angle is perfect. Ask them to justify the answer using the model’s threshold and then check their prediction against the optional quiz on the page.

### T — Transfer (Connect Forward)

**Connection to Next Lesson:** Apply the same reasoning to a moving platform, a boat on a current, or a graph of position over time. Compare the same velocity measurements from two different reference frames.

**Extension / Homework:** Sketch a decision rule for successful docking using two conditions. Choose four sample inputs near the boundaries, including one that is aligned but too fast and one slow input with the wrong angle. Predict the rule’s output for each case.

## Assessment

Collect the two trial rows, one labeled vector sketch, and a two-sentence explanation. Check for a fair comparison, correct identification of relative motion, and use of both speed and angle in the docking prediction.

## Notes & Reflections

PlayDrop Team prepared this lesson with AI assistance and browser-tested the linked AI-assisted prototype. No student account, AI prompt, or student data is needed. This plan has been checked in the browser and has not yet been classroom-tested. The lesson text is offered under CC BY-SA 4.0. The linked simulator remains a separately hosted resource.



## Citation

**Cite this lesson template:** Borowczak, A. & Borowczak, M. (2026). *CRAFT PD Series Lesson Template.* UCF DRACO Lab & School of Teacher Education. [cxedhub.com](https://www.cxedhub.com)
