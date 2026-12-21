---
layout: page
title: YouTube
lead: Videos on machine learning and science, explained step by step and coded.
permalink: /youtube/
---

{% for group in site.data.videos %}
<h2 class="reading-list__heading" id="{{ group.section | slugify }}">{{ group.section }}</h2>
<ul class="video-list">
{%- for video in group.videos %}
  {%- assign video_url = "https://youtu.be/" | append: video.id %}
  <li class="video">
    <a class="video__thumb" href="{{ video_url }}" tabindex="-1" aria-hidden="true">
      <img src="{{ video.thumbnail }}" alt="" loading="lazy">
      <span class="video__play"><svg viewBox="0 0 24 24" fill="currentColor"><path d="M8 5.5v13l11-6.5z"/></svg></span>
    </a>
    <div class="video__body">
      <h3 class="video__title"><a href="{{ video_url }}">{{ video.title }}</a></h3>
      <p class="video__text">{{ video.description }}</p>
      <p class="video__meta">{{ video.label }} · <a href="{{ video_url }}" aria-label="Watch {{ video.title | escape }} on YouTube">Watch</a>{% for link in video.links %} · <a href="{{ link.url }}">{{ link.label }}</a>{% endfor %}</p>
    </div>
  </li>
{%- endfor %}
</ul>
{% endfor %}
