---
title: Gallery
nav:
  order: 4
  tooltip: Photos
---

# {% include icon.html icon="fa-regular fa-image" %}Gallery

{% capture content %}

{% include figure.html image="images/gallery/iceberg.jpg" link="images/gallery/iceberg.jpg" %}
{% include figure.html image="images/gallery/rainbow_vmp.jpg" link="images/gallery/rainbow_vmp.jpg" %}
{% include figure.html image="images/gallery/jesse_jonathan.jpg" link="images/gallery/jesse_jonathan.jpg" %}
{% include figure.html image="images/gallery/bayou.jpg" link="images/gallery/bayou.jpg" %}

{% endcapture %}

{% include grid.html style="square" content=content %}
