---
layout: page
permalink: /research/
title: Research
description: Artificial intelligence, sensing, and robotics for agricultural production and food processing.
nav: true
nav_order: 1
social: true # includes social icons at the bottom of the page
---

My research combines **artificial intelligence, sensing, and robotics** to develop intelligent systems for agricultural production and food processing. My main focus is agricultural robotics, supported by four connected areas.

<h2 id="ai-computer-vision">1. Artificial Intelligence & Computer Vision</h2>

**The problem.** Outdoor scenes are cluttered. Targets are small, hidden by leaves, and lit differently every hour, and a machine must recognize them quickly enough to act.

**What I have done.**

- **Cotton.** Compared YOLOv8 to YOLOv13 detectors and several segmentation models on 1,008 annotated field images. YOLOv12-m-seg gave the best balance among the direct segmentation models (83.7% AP@0.5 at 20.4 ms per image). [Preprint](https://arxiv.org/abs/2609.19592)
- **Blackberries.** Compared nine YOLO models at three ripeness levels on 1,086 field images from two seasons. YOLOv7-base reached 91.1% mAP at 12.6 ms per image. [Paper](https://doi.org/10.13031/ja.16300) · [Project]({{ '/projects/3_Blackberry/' | relative_url }})
- **Food processing.** Segmented fish parts for automated catfish cutting, reaching 89.2% mIoU with SegFormer-B5. [Paper](https://doi.org/10.1117/12.2663370)
- **Road safety.** Co-authored a system that recognizes Sri Lankan traffic signs and alerts the driver by voice (87.55% mAP). [Paper](https://doi.org/10.1109/SCSE61872.2024.10550615)

**Where it is going.** Models that report how certain they are, need fewer labeled images, and carry over to new crops, cameras, and seasons.

<h2 id="robotics-autonomous-systems">2. Robotics & Autonomous Systems</h2>

**The problem.** Detecting a target is only half the task. A robot must also drive to it, reach it in three dimensions, and avoid the plants around it, and a harvest season gives only weeks to test.

**What I have done.**

- **Simulation and navigation.** Designed and open-sourced **CottonSim**, a ROS and Gazebo simulator with a virtual cotton field. The robot reached a 100% completion rate with GPS guidance and 96.7% with map guidance. [Paper](https://doi.org/10.1016/j.compag.2025.110963) · [Code](https://github.com/imtheva/CottonSim) · [Project]({{ '/projects/2_CottonSimulation/' | relative_url }})
- **Manipulation.** Developed perception-driven control for a UR5e robotic arm that uses two stereo cameras to work on both sides of a crop row, presented at IFAC AgriControl 2025. [Paper](https://doi.org/10.1016/j.ifacol.2025.11.809)
- **Robotics education.** Co-authored a virtual reality platform for learning robot manipulators without costly hardware. [Paper](https://doi.org/10.1109/MERCon60487.2023.10355455)

**Where it is going.** Measuring how well simulated results predict field performance. I am also developing interests in robot learning and active perception, where a robot moves to get a better view.

<h2 id="sensing-instrumentation">3. Sensing & Instrumentation</h2>

**The problem.** Many decisions in farming and processing still rely on human judgment, because the right measurement is slow, costly, or not available on site.

**What I have done.**

- **Tea processing.** Built a device that tracks temperature, humidity, moisture, and leaf color during black tea fermentation, and related the readings to tea quality (R² of 96.6%). [Paper]({{ '/assets/pdf/Indian_conf.pdf' | relative_url }})
- **Health monitoring.** Developed an Internet of Things (IoT) system for monitoring patients remotely. [Project]({{ '/projects/1_project/' | relative_url }})
- **Laboratory and field devices.** Supervised student projects on an automated colony counter, zebrafish embryo imaging, and a tree-cutting warning system for forests.
- **Industry experience.** Contributed to seven automation projects in garment manufacturing as a research and development intern.

**Where it is going.** Combining cameras with other sensors, so that a system can judge what a single camera cannot see.

<h2 id="precision-agriculture">4. Precision Agriculture & Decision Support</h2>

**The problem.** Images and sensor readings help growers only when they become clear, timely information.

**What I have done.**

- **Crop ripeness.** Showed that ripeness can be detected berry by berry in the field, information that can guide picking and help estimate crop load. [Paper](https://doi.org/10.1117/12.2663367)
- **Livestock.** Co-authored a book chapter on computer vision for animal tracking, health monitoring, and body measurement. [Chapter](https://doi.org/10.1016/B978-0-323-98385-3.00002-5)

**Where it is going.** This is a growing part of my program: decision-support tools that combine crop images with other field data and explain their advice in plain terms.

---

## Working together

I welcome collaboration with growers, engineers, plant and animal scientists, and food processors. The [publications page]({{ '/publications/' | relative_url }}) lists all papers, and you can reach me at [theva@uga.edu](mailto:theva@uga.edu).
