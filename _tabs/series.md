---
# Hidden until the first post has `series` in its front matter. Change to `published: true` to show it.
published: false
layout: page
title: Series
icon: fas fa-layer-group
order: 6
permalink: /series/
---

{% assign series_posts = site.posts | where_exp: 'p', 'p.series' %}
{% assign series_names = series_posts | map: 'series' | uniq %}
{% if series_names.size == 0 %}
No series yet.
{% endif %}
{% for name in series_names %}
  {% assign info = site.data.series[name] %}
  {% assign parts = series_posts | where: 'series', name | sort: 'series_order' %}

## {{ info.title | default: name }}
{: #{{ name | slugify }} }

{% if info.description %}{{ info.description }}{% endif %}

{% for part in parts %}
{{ part.series_order }}. [{{ part.title }}]({{ part.url | relative_url }}) ({{ part.date | date: '%b %-d, %Y' }})
{% endfor %}
{% endfor %}
