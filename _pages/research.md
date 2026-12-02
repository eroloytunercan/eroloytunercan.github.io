---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

## Working papers {#working-paper}

{% for paper in site.data.research.working_papers %}
{% include research-paper.html paper=paper %}
{% endfor %}

## Work in progress

{% for paper in site.data.research.work_in_progress %}
{% include research-paper.html paper=paper %}
{% endfor %}
