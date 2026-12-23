---
layout: page
wide: true   # lists are scanned, not read: the width of the header
title: Software
lead: Open-source libraries from his research, with documentation and tutorials.
permalink: /software/
---

<div class="soft-grid">
{% for lib in site.data.software %}{% include software-card.html lib=lib %}{% endfor %}
</div>
