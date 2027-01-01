---
layout: page
wide: true   # lists are scanned, not read: the width of the header
title: Blog
lead: Writing on research, mathematics, machine learning and statistics.
permalink: /blog/
---

{% capture chips %}{% assign cats = site.categories | sort %}{% for cat in cats %}<button class="filter-chip" type="button" data-filter-chip="{{ cat[0] | slugify }}" aria-pressed="false">{{ cat[0] }}</button>{% endfor %}{% endcapture %}
{% include filter-bar.html label="Search posts" placeholder="Search posts…" noun="posts" chips=chips %}

<ul class="post-list post-list--rows">
{% for post in site.posts %}
  {% include post-row.html post=post %}
{% endfor %}
</ul>
