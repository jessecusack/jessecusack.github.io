---
title: Publications
nav:
  order: 3
  tooltip: Published works
---

# {% include icon.html icon="fa-solid fa-microscope" %}Publications

{% include search-box.html %}

{% include search-info.html %}

{% assign publications = site.data.citations | sort: "date" | reverse %}
{% for publication in publications %}
  {% include citation.html lookup=publication.id %}
{% endfor %}
