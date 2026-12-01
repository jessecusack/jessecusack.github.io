---
title: Team
nav:
  order: 2
  tooltip: Ocean Cascades Group
---

# {% include icon.html icon="fa-solid fa-users" %}Ocean Cascades Group

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}
{% include list.html data="members" component="portrait" filter="role == 'postdoc' and group != 'alumni'" %}
{% include list.html data="members" component="portrait" filter="role == 'phd' and group != 'alumni'" %}
{% include list.html data="members" component="portrait" filter="role == 'grad-employee' and group != 'alumni'" %}
{% include list.html data="members" component="portrait" filter="role == 'technician' and group != 'alumni'" %}

## Alumni

{% include list.html data="members" component="portrait" filter="group == 'alumni'" %}
