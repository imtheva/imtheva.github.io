---
layout: page
title: CottonSim
description: An open-source ROS and Gazebo simulator for testing vision-guided robots in a virtual cotton field.
img: assets/img/projects/project_2/CottonSim.png
importance: 1
category: Research
---

<p class="job-links">
  <a class="job-link job-link-main" href="https://doi.org/10.1016/j.compag.2025.110963">Paper</a>
  <a class="job-link" href="https://github.com/imtheva/CottonSim">Code</a>
  <a class="job-link" href="https://arxiv.org/abs/2505.05317">arXiv</a>
  <a class="job-link" href="https://imtheva.github.io/CottonSim-ProjectSite/">Project site</a>
</p>

<figure class="feature-video">
  <video autoplay muted loop playsinline controls preload="auto" width="1280" height="720" poster="{{ '/assets/img/projects/project_2/CottonSim-poster.jpg' | relative_url }}" aria-label="CottonSim simulation: a mobile robot driving between cotton rows">
    <source src="{{ '/assets/video/CottonSim-navigation.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>GPS-guided navigation through the virtual cotton field. Left, the map being built and the robot's camera view; right, the field from above. Simulation, shown at 20&times; speed.</figcaption>
</figure>

## Why it matters

Conventional cotton pickers are heavy and expensive, and they depend on chemical defoliants. They can lose yield, lower fiber quality, and compact the soil. A small robot that drives between rows is a possible alternative, but the harvest season is short, so there is little time to test one in the field. CottonSim lets researchers test navigation and perception at any time of year.

## What I built

- **A virtual cotton field** in Gazebo, with rows of plants and open bolls
- **A simulated mobile robot** based on the Clearpath Husky, with GPS and an RGB-depth camera
- **Cotton-Eye**, a perception module that uses YOLOv8n-seg to segment the scene in front of the robot
- **Two navigation methods**, one guided by GPS and one by a map
- **Open ROS packages**, code, and data that others can reuse

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/projects/project_2/CottonSim-top.jpg" alt="Top view of the simulated robot between two rows of cotton plants" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  The simulated robot between two rows, seen from above.
</div>

## Results

<dl class="profile-facts">
  <div>
    <dt>GPS-guided completion</dt>
    <dd>100%</dd>
  </div>
  <div>
    <dt>Map-guided completion</dt>
    <dd>96.7%</dd>
  </div>
  <div>
    <dt>Segmentation mAP</dt>
    <dd>85.2%</dd>
  </div>
  <div>
    <dt>Precision</dt>
    <dd>93.0%</dd>
  </div>
</dl>

Map-guided completion was measured within 0.25 m of the target. Recall was 88.9%.

## Citation

T. Thayananthan, X. Zhang, Y. Huang, J. Chen, N. K. Wijewardane, V. S. Martins, G. D. Chesser, and C. T. Goodin, "CottonSim: A vision-guided autonomous robotic system for cotton harvesting in Gazebo simulation," _Computers and Electronics in Agriculture_, vol. 239, 110963, 2025.
