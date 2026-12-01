---
---

{% capture profile %}
{% include portrait.html lookup="jesse-cusack" %}
{% endcapture %}

{% include float.html content=profile %}

I am an [Assistant Professor in Physical Oceanography at Oregon State University](https://ceoas.oregonstate.edu/people/jesse-cusack), where I lead the Ocean Cascades Group. I am interested in ocean physics over length scales from turbulence (millimeters) to mesoscale eddies (hundreds of kilometers) and their impact on Earth's climate. My approach combines high resolution in situ observations with numerical simulations. I practice open science by making my analysis and software [available online](https://github.com/jessecusack).

{% include section.html %}

{% capture text %}

Ice-ocean interaction, submesoscale dynamics and tools for turbulence analysis.

{%
  include button.html
  link="research"
  text="Browse projects"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/gallery/iceberg.jpg"
  link="research"
  title="Research"
  text=text
%}

**Team**
{:.center}

The people of the Ocean Cascades Group.
{:.center}

{%
  include button.html
  link="team"
  text="Meet the team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}
{:.center}

{% capture text %}

Journal articles on ocean physics.

{%
  include button.html
  link="publications"
  text="See publications"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/gallery/rainbow_vmp.jpg"
  link="publications"
  title="Publications"
  flip=true
  text=text
%}
