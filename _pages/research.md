---
layout: page
permalink: /research/
title: Research
description: Vision-guided robots that can work selectively in real crops, from perception and manipulation to field autonomy.
nav: true
nav_order: 1
social: true # includes social icons at the bottom of the page
---

Many crops do not ripen all at once, and the labor to pick them carefully is hard to find. Large machines harvest everything in one pass. I study how smaller, vision-guided robots can harvest **selectively**: see the crop, decide what is ready, reach it without damage, and move on. My work follows three connected themes.

<h2 id="field-perception">1. Field perception</h2>

**The problem.** Outdoor scenes are cluttered. Targets are small, hidden by leaves, and lit differently every hour, and a robot must recognize them quickly enough to act.

**What I have found.**

- **Cotton.** On 1,008 annotated field images, I compared YOLOv8 to YOLOv13 detectors with several segmentation models. YOLOv12-m-seg gave the best balance of accuracy and speed (83.7% segmentation AP@0.5 at 20.4 ms per image). [Preprint](https://arxiv.org/abs/2609.19592)
- **Blackberries.** On 1,086 orchard images from two seasons, I compared nine YOLO models at three ripeness levels. YOLOv7-base reached 91.1% mAP at 12.6 ms per image. [Paper](https://doi.org/10.13031/ja.16300) · [Project]({{ '/projects/3_Blackberry/' | relative_url }})
- **Food processing.** For automated catfish cutting, SegFormer-B5 separated fish parts with 89.2% mIoU. [Paper](https://doi.org/10.1117/12.2663370)

**Where it is going.** Perception that reports how certain it is, needs fewer labeled images, and carries over to new crops, cameras, and seasons.

<h2 id="manipulation">2. Manipulation for selective harvesting</h2>

**The problem.** Detecting a target is only half the task. The arm must find it in three dimensions, choose an approach, and avoid the plant around it.

**What I have found.** I developed a perception-driven control system for a UR5e robotic arm that uses two stereo cameras to work on both sides of a crop row. Preliminary results, presented at IFAC AgriControl 2025, supported the accuracy and efficiency of the approach. [Paper](https://doi.org/10.1016/j.ifacol.2025.11.809)

**Where it is going.** Closer coupling between vision and motion, so a robot can adjust its approach when a target is hidden or the plant moves.

<h2 id="simulation-to-field">3. Autonomy from simulation to field</h2>

**The problem.** A harvest season lasts only weeks. Testing navigation only in the field is slow, costly, and hard to repeat.

**What I have found.** I designed and open-sourced **CottonSim**, a ROS and Gazebo simulator with a virtual cotton field and a mobile robot. The robot reached a 100% completion rate with GPS guidance and 96.7% with map guidance. [Paper](https://doi.org/10.1016/j.compag.2025.110963) · [Code](https://github.com/imtheva/CottonSim) · [Project]({{ '/projects/2_CottonSimulation/' | relative_url }})

**Where it is going.** Measuring how well simulated results predict field performance, and building shared, open test environments for other crops.

---

## Working together

I welcome collaboration with growers, engineers, plant scientists, and food processors. The [publications page]({{ '/publications/' | relative_url }}) lists all papers, and you can reach me at [theva@uga.edu](mailto:theva@uga.edu).
