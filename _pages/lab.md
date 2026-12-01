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
  <h1 class="lab-hero__title">{{ lab.name }}</h1>
  <p class="lab-hero__meta">Faculty of Information Technology, VNUHCM, University of Science &middot; Led by <span class="nowrap">Prof. Long Tran-Thanh</span></p>
  <p class="lab-hero__link"><a href="{{ lab.url }}">Official lab page <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i></a></p>
</header>

<h2 class="sec-title">Research</h2>
<ol class="rs lab-pillars">
  <li class="rs__item">
    <span class="rs__thread">Multi-agent foundations</span>
    <p>Machine learning problems seen through many agents: game-theoretic models of strategic interaction, multi-agent reinforcement learning, and splitting one large task into coordinating parts that stay cheaper and sturdier when compute, data, and connectivity are limited.</p>
  </li>
  <li class="rs__item">
    <span class="rs__thread">Steering black-box foundation models</span>
    <p>Multi-agent methods that align models reached only through an API with local culture, ethics, and safety rules, without retraining them.</p>
  </li>
  <li class="rs__item rs__item--focus">
    <span class="rs__thread">Reliable learning in real conditions <span class="lab-focus">My focus</span></span>
    <p>Continual learning, online learning, and robust visual perception under changing conditions. Most of my research in the lab sits here.</p>
  </li>
</ol>

<h2 class="sec-title">Members</h2>
<h3 class="pp__label">Faculty</h3>
<ul class="pp-m pp-m--2">
{% for p in lab.faculty %}{% include person-card.html p=p %}{% endfor %}
</ul>
<h3 class="pp__label">Students</h3>
<ul class="pp-t pp-t--lab">
{% for p in lab.students %}
  <li><a class="pp-t__card pp-t__card--box" href="{{ p.url }}"><img src="{{ base_path }}/images/people/{{ p.photo }}" alt="{{ p.name }}" loading="lazy" width="240" height="300"><span class="pp__name">{{ p.name }}</span></a></li>
{% endfor %}
</ul>
