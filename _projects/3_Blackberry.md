---
layout: page
title: Blackberry Detection
description: Deep learning models that find blackberries in the orchard and tell ripe fruit from unripe, for soft robotic harvesting.
img: assets/img/projects/project_3/4-YOLOv7base-255.jpg
importance: 2
category: Research
---

<p class="job-links">
  <a class="job-link job-link-main" href="https://doi.org/10.13031/ja.16300">Paper</a>
  <a class="job-link" href="https://github.com/Zhanglab-abe/Multi-Ripeness_Blackberry">Code and data</a>
  <a class="job-link" href="https://imtheva.github.io/Blackberry_ProjectSite/">Project site</a>
</p>

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/projects/project_3/4-YOLOv7base-255.jpg" alt="Blackberry plant with colored boxes around berries at three ripeness levels" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  YOLOv7-base detections in the orchard. Box color shows the ripeness level.
</div>

## Why it matters

Blackberries on one plant ripen at different times, so workers pick the same rows again and again. The fruit is also delicate. A soft robotic hand could help, but first the robot must know which berries are ready.

## What I did

- Worked with **1,086 field images** from two harvest seasons
- Used three ripeness levels: ripe, ripening, and unripe
- Trained and compared **nine YOLO models**, from YOLOv5 to YOLOv12, for both accuracy and speed

## Results

<dl class="profile-facts">
  <div>
    <dt>mAP, all ripeness levels</dt>
    <dd>91.1%</dd>
  </div>
  <div>
    <dt>F1-score</dt>
    <dd>84.9%</dd>
  </div>
  <div>
    <dt>Time per image</dt>
    <dd>12.6 ms</dd>
  </div>
  <div>
    <dt>Models compared</dt>
    <dd>9</dd>
  </div>
</dl>

YOLOv7-base gave the best balance of accuracy and speed on the test images. An earlier conference paper from this project received a **Best Paper Award at SPIE 2023**.

## Citation

T. Thayananthan, X. Zhang, J. Harjono, Y. Huang, W. Liu, A. L. McWhirt, R. T. Threlfall, and Y. Chen, "In-field multi-ripeness blackberry detection for soft robotic harvesting," _Journal of the ASABE_, vol. 68, no. 6, pp. 1073–1089, 2025.
