---
layout: page
wide: true   # the width of the header, like Publications
title: About
permalink: /about/
---

<div class="print-header" aria-hidden="true">
<p class="print-header__name">Arrykrishna Mootoovaloo</p>
<p class="print-header__meta">London · arrykrish@gmail.com · amootoovaloo.github.io · linkedin.com/in/arrykrishna</p>
</div>

<p align="justify">Arrykrishna Mootoovaloo is a quantitative researcher in London who develops probabilistic and machine learning models, with work spanning cosmology, generative AI and energy markets. Before moving into industry, he was an LSSTC Research Fellow at the University of Oxford, developing deep learning and probabilistic models to accelerate scientific computation. He completed his PhD at Imperial College London, specialising in statistical machine learning, where his research focused on building <b>Gaussian Process</b> emulators to accelerate computationally expensive calculations in cosmology. He also makes <a href="/youtube/">YouTube videos</a> on machine learning and science, explained step by step and coded.</p>

<h2 id="experience">Professional Experience</h2>

<div class="timeline">
{% for role in site.data.experience %}
<div class="role{% if role.end == "present" %} role--current{% endif %}">
<h3>{{ role.title }} · {% if role.url %}<a href="{{ role.url }}">{{ role.org | escape }}</a>{% else %}{{ role.org | escape }}{% endif %}</h3>
<p class="role__meta">{{ role.start }} – {{ role.end }}<br><span class="role__place">{{ role.place }}</span></p>
<ul>
  <li>{{ role.summary }}</li>
</ul>
</div>
{% endfor %}
</div>

<h2>Skills</h2>

<dl class="skills">
{%- for skill in site.data.skills %}
  <dt>{{ skill.area }}</dt>
  <dd>{{ skill.items }}</dd>
{%- endfor %}
</dl>

<h2>Education</h2>

<div class="timeline">
{% for school in site.data.education %}
<div class="role">
<h3>{{ school.degree }} · {{ school.institution }}</h3>
<p class="role__meta">{{ school.start }} – {{ school.end }}</p>
<p align="justify">{{ school.details }}</p>
</div>
{% endfor %}
<!-- <h3>Consultant - Data Science (<a href="https://www.voxcroft.com/">Voxcroft Analytics</a>)</h3>
<p align="justify">At Voxcroft, he was involved in two projects related to Natural Language Processing. The first project involved the analysis of Twitter data while the second project was on speech-to-text analysis.</p> -->
<!--
<h3>Lead Data Scientist (Vensy)</h3>
<p align="justify">Much of his work at Vensy was to investigate a Twitter database in order to understand the engagement rate of atheletes, which eventually helps in driving the business forward.</p>

<h3>Data Scientist (<a href="https://gimmer.com/">Gimmer</a>)</h3>
<p align="justify">Part of the RnD team, working on predictive analysis and statistics, to build both data pipelines and machine learning algorithms to produce insightful metrics while designing ways to integrate these algorithms as tools within an automated crypto-trading platform.</p>

<h3>Private Tutor (Mauritius)</h3>
<p align="justify">Taught Mathematics, Physics, Additional Mathematics and Further Mathematics to more than 150 O-Level and A-Level students in Mauritius over a course of 4 years (2011 to 2014).</p> -->

</div>
