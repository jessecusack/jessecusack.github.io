---
title: Publications
nav:
  order: 3
  tooltip: Published works
redirect_from:
  - /publication/
  - /publication/carter-2019/
  - /publication/cusack-2017/
  - /publication/cusack-2019/
  - /publication/cusack-2020/
  - /publication/cusack-2023/
  - /publication/girton-2019/
  - /publication/goncu-2011/
  - /publication/tan-2022/
  - /publication/voet-2023/
---

# {% include icon.html icon="fa-solid fa-microscope" %}Publications

{% include search-box.html %}

{% include search-info.html %}

{% assign publications = site.data.citations | sort: "date" | reverse %}
{% for publication in publications %}
  {% include citation.html lookup=publication.id %}
{% endfor %}
