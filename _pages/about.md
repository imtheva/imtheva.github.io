---
layout: about
title: About
permalink: /
subtitle: >
  <strong>Ph.D. Candidate</strong>, <a href='https://engineering.uga.edu/schools/ecam/'>School of Environmental, Civil, Agricultural and Mechanical Engineering</a>,
  <a href='https://engineering.uga.edu/'>College of Engineering</a>,
  <a href='https://www.uga.edu/'>University of Georgia</a> ·
  <a href='https://sites.google.com/view/xin-zhang-lab/home'>SAAS Lab</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Riverbend Research Lab North, 001E</p>
    <p>110 Riverbend Rd, Athens, GA 30605</p>
    <p><a href="mailto:theva@uga.edu">theva@uga.edu</a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 7 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I build **robots that can see well enough to harvest**. I am a Ph.D. candidate in Agricultural Engineering at the University of Georgia, working with **Dr. [Xin Zhang](https://sites.google.com/view/xin-zhang-lab/home)** in the Sensing and Automation in Agri-Systems (SAAS) Lab. My work combines computer vision, robot navigation, and manipulation so that machines can work selectively and gently in real crops.

Before my doctoral studies I spent four years as a full-time Lecturer at Uva Wellassa University in Sri Lanka, where I was instructor of record for eight undergraduate courses.

<div class="job-callout">
  <p><strong>I am seeking tenure-track faculty and postdoctoral positions beginning in 2027</strong> in agricultural robotics, computer vision, and autonomous field systems.</p>
  <p class="job-links">
    <a class="job-link job-link-main" href="{{ '/cv/' | relative_url }}">View CV</a>
    <a class="job-link" href="{{ '/research/' | relative_url }}">Research</a>
    <a class="job-link" href="{{ '/teaching/' | relative_url }}">Teaching</a>
    <a class="job-link" href="mailto:theva@uga.edu">Email me</a>
  </p>
</div>

{% include profile_facts.liquid %}

## CottonSim in action

<figure class="feature-video">
  <video controls muted loop playsinline preload="none" width="1280" height="720" poster="{{ '/assets/img/projects/project_2/CottonSim-poster.jpg' | relative_url }}" aria-label="CottonSim simulation: a mobile robot driving between cotton rows">
    <source src="{{ '/assets/video/CottonSim-navigation.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>CottonSim, my open-source simulator: a mobile robot drives itself through a virtual cotton field using GPS. Left, the map it builds and its camera view; right, the field from above. Simulation, shown at 20&times; speed. <a href="{{ '/projects/2_CottonSimulation/' | relative_url }}">About the project</a></figcaption>
</figure>

## Research

<div class="theme-grid">
  <a class="theme-card" href="{{ '/research/#field-perception' | relative_url }}">
    <h3>Field perception</h3>
    <p>Finding the right fruit or boll in clutter, shade, and changing light.</p>
  </a>
  <a class="theme-card" href="{{ '/research/#manipulation' | relative_url }}">
    <h3>Manipulation</h3>
    <p>Turning what the camera sees into careful, selective robot motion.</p>
  </a>
  <a class="theme-card" href="{{ '/research/#simulation-to-field' | relative_url }}">
    <h3>Simulation to field</h3>
    <p>Testing autonomy in virtual crops before the short harvest season.</p>
  </a>
</div>

## Service and mentoring

{% include review_totals.liquid %}
I have completed {{ review_count }} peer reviews for {{ review_journals }} journals, including _Computers and Electronics in Agriculture_, _The International Journal of Robotics Research_, and _Frontiers in Plant Science_. I have mentored six undergraduate and visiting researchers in the SAAS Lab and supervised 15 final-year projects at Uva Wellassa University, twelve of which led to peer-reviewed conference papers. [More on teaching and mentoring]({{ '/teaching/#research-mentoring' | relative_url }}).
