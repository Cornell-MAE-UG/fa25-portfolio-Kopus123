---
layout: default
title: Ahmed Arif - Portfolio
permalink: /projects/
excerpt_separator: ""
---

<!-- CURRENT PROJECTS -->
<section>
  <h2 class="section-title">⚡ Current Projects</h2>

  <div class="project-grid">
    <a href="{{ '/projects/cmr-end-effector/' | relative_url }}" class="project-card">
      <div class="card-photo"><img src="{{ '/assets/images/EndEffector/EndEffector.jpg' | relative_url }}" alt="Cornell Mars Rover End Effector"></div>
      <div class="card-text">
        <span class="badge-tag active">Active Focus</span>
        <h3>Cornell Mars Rover End Effector</h3>
        <p>Redesign and physical prototyping of a 6-DOF arm end effector. Features skeleton-reinforced molded silicone grippers, dual PETG target laser clamping mounts, CubeMars motor interfacing, and key-clicking mechanism development. <strong>Next up: manufacturing.</strong></p>
        <span class="card-link">View Project Details →</span>
      </div>
    </a>

    <a href="{{ '/projects/cmr-diff-wrist/' | relative_url }}" class="project-card">
      <div class="card-photo"><img src="{{ '/assets/images/DiffWrist/prototype.jpg' | relative_url }}" alt="Roller-Crown Differential Wrist"></div>
      <div class="card-text">
        <span class="badge-tag quiet">Independent R&amp;D · Concluded</span>
        <h3>Roller-Crown Differential Wrist</h3>
        <p>Zero-backlash 17:12 conical roller-pin bevel differential for the CMR arm, with computationally generated trochoidal teeth and a 1.42× roll torque multiplier. Three CAD revisions and two 3D-printed prototypes; the final print ran on motors and measured just 2.88 arcmin of roll backlash.</p>
        <span class="card-link">View Project Details →</span>
      </div>
    </a>

    <div class="project-card wide">
      <div class="card-photo"><img src="{{ '/assets/images/RocketEngine/Inj&CC.png' | relative_url }}" alt="LOX/RP-1 Liquid Rocket Engine"></div>
      <div class="card-text">
        <span class="badge-tag active">In Progress · Phase I Complete</span>
        <h3>5 kN LOX/RP-1 Liquid Rocket Engine</h3>
        <p>5 kN thrust chamber architecture featuring an 80-channel regenerative cooling jacket, unlike-triplet impinging injector, and multi-phase CHT CFD validation in ANSYS Fluent.</p>
        <div class="card-buttons">
          <a href="{{ '/projects/2026-Rocket-Engine/injector/' | relative_url }}">Injector →</a>
          <a href="{{ '/projects/2026-Rocket-Engine/cc-nozzle/' | relative_url }}">CC &amp; Nozzle →</a>
          <a href="{{ '/projects/2026-Rocket-Engine/full-assembly/' | relative_url }}">Assembly →</a>
        </div>
      </div>
    </div>
  </div>
</section>
 {%comment%}
<!-- High-Impact Machined Crimson Centered Gradient Header Area -->
  <div style="margin-bottom: 35px; width: 100%; text-align: center;">
    <h2 style="font-size: 2.8rem; font-weight: 900; margin: 0; text-transform: uppercase; letter-spacing: 2px;
               background: linear-gradient(to right, #dd1c1a, #900c3f, #4a001f);
               -webkit-background-clip: text;
               -webkit-text-fill-color: transparent;">
      Featured Projects
    </h2>
    <div style="height: 4px; width: 100%; background: linear-gradient(to right, #dd1c1a, #900c3f, #4a001f); margin-top: 12px; margin-bottom: 40px; border-radius: 2px;"></div>
  
 
  <!-- Scaled-Up Premium Showcase Block (No loop required) -->
<div class="featured-item" style="margin-bottom: 50px; width: 100%; border: 2px solid #dcdcdc; padding: 25px; border-radius: 18px; background-color: #85e5ff; box-sizing: border-box;">
  
  <!-- Engine Image with Crimson Border -->
  <div style="overflow: hidden; border-radius: 14px; border: 3px solid #900c3f; box-sizing: border-box;">
    <!-- CHANGE THIS IMAGE PATH TO YOUR ACTUAL RENDER -->
    <img src="{{ '/assets/images/RocketEngine/Inj&CC.png' | relative_url }}" alt="LOX/RP-1 Liquid Rocket Engine" style="width: 100%; max-height: 500px; object-fit: cover; display: block;" />
  </div>
  
  <h3 style="font-weight: 800; font-size: 1.75rem; margin-top: 22px; margin-bottom: 10px; color: #111; text-align: left; letter-spacing: -0.5px;">
    Personal LOX/RP-1 Liquid Rocket Engine
  </h3>
  <p style="color: #333; font-size: 1.05rem; line-height: 1.65; margin: 0 0 20px 0; text-align: left;">
    End-to-end geometry design, system integration, and multi-phase ANSYS Fluent transient simulations of a custom liquid rocket engine, featuring cold flow impinging injector analysis and full thermal management profiling.
  </p>

  <!-- Multi-Link Routing Buttons -->
  <style>
    .engine-btn {
      background: #900c3f;
      color: white;
      padding: 10px 18px;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
      font-size: 0.95rem;
      display: inline-block;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    
    .engine-btn:hover {
      transform: translateY(-4px);
      box-shadow: 0 6px 15px rgba(144, 12, 63, 0.4);
      color: white; /* Prevents theme from changing text color on hover */
    }
  </style>

  <div style="display: flex; justify-content: center; gap: 15px; flex-wrap: wrap;">
    <a href="{{ '/projects/2026-Rocket-Engine/injector/' | relative_url }}" class="engine-btn">
      Injector Design and CFD ➔
    </a>
    <a href="{{ '/projects/2026-Rocket-Engine/cc-nozzle/' | relative_url }}" class="engine-btn">
      CC & Nozzle Design and CFD ➔
    </a>
    <a href="{{ '/projects/2026-Rocket-Engine/full-assembly/' | relative_url }}" class="engine-btn">
      Full System Assembly ➔
    </a>
  </div>
</div>

</div>
{%endcomment%}

<hr class="section-rule">

<!-- COURSEWORK: any project with a coursework_date, newest first -->
{% assign coursework = site.projects | where_exp: "p", "p.coursework_date" | sort: "coursework_date" | reverse %}
<section>
  <h2 class="section-title">Cornell University Coursework Projects</h2>
  <div class="project-grid small">
    {% for project in coursework %}
      <a href="{{ project.url | relative_url }}" class="project-card">
        {% if project.image %}<div class="card-photo"><img src="{{ project.image | relative_url }}" alt="{{ project.title }}"{% if project.image_fit %} style="object-fit: {{ project.image_fit }}; background: {{ project.image_bg | default: '#fff' }};"{% endif %}></div>{% endif %}
        <p>{{ project.title }}</p>
      </a>
    {% endfor %}
  </div>
</section>

<hr class="section-rule">

<!-- FOUNDATIONAL: everything that isn't current or coursework -->
{% assign archive = site.projects | where_exp: "p", "p.current != true" | where_exp: "p", "p.coursework_date == nil" %}
<section>
  <h2 class="section-title">Foundational Projects &amp; Archives</h2>
  <div class="project-grid small">
    {% for project in archive %}
      <a href="{{ project.url | relative_url }}" class="project-card">
        {% if project.image %}<div class="card-photo"><img src="{{ project.image | relative_url }}" alt="{{ project.title }}"{% if project.image_fit %} style="object-fit: {{ project.image_fit }}; background: {{ project.image_bg | default: '#fff' }};"{% endif %}></div>{% endif %}
        <p>{{ project.title }}</p>
      </a>
    {% endfor %}
  </div>
</section>
