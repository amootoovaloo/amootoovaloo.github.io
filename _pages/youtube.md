---
layout: page
wide: true   # the width of the header, like Publications
title: YouTube
lead: Videos on machine learning and science, explained step by step and coded.
permalink: /youtube/
# Series in the order they appear; each video lives in _videos/.
sections:
  - "AI for Science"
---

{% for section in page.sections %}
{%- assign videos = site.videos | where: "section", section | sort: "episode" | reverse %}
{%- if videos.size > 0 %}
<h2 class="reading-list__heading" id="{{ section | slugify }}">{{ section }}</h2>
<ul class="video-grid">
{%- for video in videos %}
  <li class="video-card">
    <a class="video-card__link" href="{{ video.url | relative_url }}" aria-label="{{ video.label }}: {{ video.title | escape }}">
      <span class="video__thumb">
        <img src="{{ video.thumbnail | relative_url }}" alt="" loading="lazy">
        <span class="video__play"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M8 5.5v13l11-6.5z"/></svg></span>
      </span>
      <span class="video-card__label">{{ video.label }}</span>
    </a>
  </li>
{%- endfor %}
</ul>
{%- endif %}
{% endfor %}
