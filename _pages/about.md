---
permalink: /
title: ""
seo_title: "Chi-Nguyen Tran"
author_profile: false
classes: home-barron
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

<div class="hb">
<a class="hb__zoom" href="{{ base_path }}/images/profile.jpg?v=2" data-zoom aria-label="Enlarge photo"><img class="hb__photo" src="{{ base_path }}/images/profile.jpg?v=2" alt="Chi-Nguyen Tran" width="264" height="330"></a>
<div class="hb__text" markdown="1">
<h1 class="hb__name">Chi-Nguyen Tran</h1>
<p class="hb__status">{{ site.data.profile.phd_target.intake_status_line }}</p>

I'm a final-year B.Sc. student in Artificial Intelligence at <a href="https://hcmus.edu.vn">VNUHCM, University of Science</a> (HCMUS), in the <a href="{{ base_path }}/lab/">Laboratory for Multi-Agent and Trustworthy AI</a> led by <span class="nowrap">Prof. Long Tran-Thanh</span>. Since February 2026, I have been AI R&D Lead at **Realtime Robotics**, working on onboard UAV visual localization and 2.5D mapping/SLAM.

My research focuses on reliable perception, edge deployment, and trustworthy decision-making for embodied agents and multi-robot systems under changing real-world conditions.

With my teammates, I have **five accepted papers at NeurIPS 2026** (four in the Main Track, two co-first), **one accepted paper at ICLR 2027** (co-first), a co-authored article in **Interface Focus** (Royal Society, Q1), and **1st place in both tracks** of the NeurIPS 2025 Mouse vs. AI competition.

<ul class="hb__links">
  <li><a href="mailto:{{ site.data.profile.emails.public }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email</a></li>
  <li><a href="{{ base_path }}/files/cv.pdf" data-cv><i class="fa-solid fa-file-lines" aria-hidden="true"></i>CV</a></li>
  <li><a href="{{ site.author.googlescholar }}"><i class="fa-brands fa-google-scholar" aria-hidden="true"></i>Scholar</a></li>
  <li><a href="{{ site.author.orcid }}"><i class="fa-brands fa-orcid" aria-hidden="true"></i>ORCID</a></li>
  <li><a href="https://github.com/{{ site.author.github }}"><i class="fa-brands fa-github" aria-hidden="true"></i>GitHub</a></li>
  <li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}/"><i class="fa-brands fa-linkedin" aria-hidden="true"></i>LinkedIn</a></li>
</ul>
</div>
</div>

<h2 class="sec-title">Timeline</h2>
{% include timeline.html %}

<h2 class="sec-title">Research</h2>
{% assign selected = site.publications | where: "selected", true | sort: "rank" %}
<ol class="rs">
{% for post in selected %}
  <li class="rs__item"><span class="rs__thread">{{ post.thread }}</span>
  {% include pub-card.html compact=true %}
  </li>
{% endfor %}
</ol>
<p class="sec-more"><a href="{{ base_path }}/publications/">All publications &rarr;</a></p>

<h2 class="sec-title">People</h2>
{% include people.html %}
