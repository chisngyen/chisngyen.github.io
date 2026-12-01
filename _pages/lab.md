---
layout: single
title: ""
seo_title: "Lab"
description: "Laboratory for Multi-Agent and Trustworthy Artificial Intelligence at VNUHCM, University of Science, led by Prof. Long Tran-Thanh."
permalink: /lab/
author_profile: false
classes: home-barron
---

{% include base_path %}
{% assign lab = site.data.lab %}

<header class="lab-hero">
  <div class="lab-hero__top">
    <h1 class="lab-hero__title">{{ lab.name }}</h1>
    <a class="lab-hero__btn" href="{{ lab.url }}">Official lab page <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i></a>
  </div>
  <p class="lab-hero__meta">Faculty of Information Technology, VNUHCM, University of Science &middot; Led by <span class="nowrap">Prof. Long Tran-Thanh</span></p>
</header>

<h2 class="sec-title">Research areas</h2>
<div class="lab-grid">
  <article class="lab-pillar">
    <h3 class="lab-pillar__title">Multi-agent foundations</h3>
    <p>Game-theoretic models of strategic interaction, multi-agent reinforcement learning, and task decomposition across coordinating agents that remain reliable under tight compute and data budgets.</p>
  </article>
  <article class="lab-pillar">
    <h3 class="lab-pillar__title">Steering black-box models</h3>
    <p>Multi-agent inference methods that align foundation models accessed only through APIs with local culture, ethics, and safety rules without retraining.</p>
  </article>
  <article class="lab-pillar lab-pillar--focus">
    <h3 class="lab-pillar__title">Reliable learning in real conditions <span class="lab-focus">My focus</span></h3>
    <p>Continual learning, online streaming learning, and robust visual perception under changing conditions. Most of my research in the lab sits here.</p>
  </article>
</div>

<h2 class="sec-title">Members</h2>

<h3 class="pp__label">Lab Lead</h3>
<a class="lab-lead" href="{{ lab.lead.url }}">
  <img src="{{ base_path }}/images/people/{{ lab.lead.photo }}" alt="{{ lab.lead.name }}" loading="lazy" width="240" height="300">
  <div class="lab-lead__body">
    <span class="pp-m__role">{{ lab.lead.role }}</span>
    <span class="lab-lead__name">{{ lab.lead.name }}</span>
    <span class="pp__org">{{ lab.lead.org }}</span>
  </div>
</a>

<h3 class="pp__label">Faculty</h3>
<ul class="lab-faculty">
{% for p in lab.faculty %}
  <li>
    <a class="lab-fcard" href="{{ p.url }}">
      <img src="{{ base_path }}/images/people/{{ p.photo }}" alt="{{ p.name }}" loading="lazy" width="240" height="300">
      <span class="lab-fcard__text">
        <span class="lab-fcard__name">{{ p.name }}</span>
        <span class="pp__org">{{ p.org }}</span>
      </span>
    </a>
  </li>
{% endfor %}
</ul>

<h3 class="pp__label">Students</h3>
<ul class="lab-students">
{% for p in lab.students %}
  <li>
    <a class="lab-scard" href="{{ p.url }}">
      <img src="{{ base_path }}/images/people/{{ p.photo }}" alt="{{ p.name }}" loading="lazy" width="240" height="300">
      <span class="lab-scard__name">{{ p.name }}</span>
    </a>
  </li>
{% endfor %}
</ul>
