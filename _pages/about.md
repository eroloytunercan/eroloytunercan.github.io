---
permalink: /
title: "Erol Oytun Ercan"
seo_title: "Erol Oytun Ercan | Finance Ph.D. Candidate at Georgia State University"
description: "Erol Oytun Ercan is a Finance Ph.D. candidate at Georgia State University researching corporate innovation, executive compensation, governance, and AI in finance."
author_profile: true
classes: wide
redirect_from:
  - /about/
  - /about.html
---

## Welcome!

I am a Ph.D. candidate in Finance at Georgia State University’s J. Mack Robinson College of Business.
{: .text-justify }

My research interests include corporate finance, with a particular focus on corporate innovation, executive compensation, and the applications of artificial intelligence in finance. In my current research, I am particularly interested in how AI tools can help us answer open questions in corporate finance.
{: .text-justify }

I have taught Corporate Finance at Georgia State University and served as a graduate teaching assistant for AI and Machine Learning Applications in Finance.
{: .text-justify }

[Curriculum Vitae (PDF)]({{ '/files/Erol-Oytun-Ercan-CV.pdf' | relative_url }}){: .btn .btn--primary }

## Research Interests

<div class="interest-grid">
  <div class="interest-card">
    <h3>Corporate Finance</h3>
    <p>Corporate Innovation, Executive Compensation and Corporate Governance.</p>
  </div>
  <div class="interest-card">
    <h3>FinTech</h3>
    <p>Generative AI, Large Language Models, Agentic AI and Textual Analysis.</p>
  </div>
</div>

## Research
{: .homepage-section-heading }

{% assign papers = site.data.research.working_papers | concat: site.data.research.work_in_progress %}
{% for paper in papers %}
{% assign paper_anchor = paper.anchor | default: paper.id %}
<article class="research-paper research-paper--preview">
  <h3><a href="{{ '/research/' | relative_url }}#{{ paper_anchor }}">{{ paper.title | escape }}</a></h3>
  {% include research-venues.html coauthors=paper.coauthors presentations=paper.presentations show_link_icon=true %}
</article>
{% endfor %}

## Teaching
{: .homepage-section-heading }

<ul class="homepage-teaching" role="list">
  <li>
    <strong>Corporate Finance (FI 3300)</strong>
    <span>Instructor, Fall 2025 through Fall 2026</span>
  </li>
  <li>
    <strong>AI and Machine Learning Applications in Finance (FI 8092)</strong>
    <span>Graduate teaching assistant, Spring 2026</span>
  </li>
</ul>

[View teaching experience]({{ '/teaching/' | relative_url }})

## Photography

{% assign featured_photo = site.data.photography | first %}
<figure class="homepage-photo">
  <img
    src="{{ featured_photo.src | relative_url }}"
    width="{{ featured_photo.width }}"
    height="{{ featured_photo.height }}"
    alt="{{ featured_photo.alt | escape }}"
    loading="lazy"
    decoding="async"
  >
  <figcaption>{{ featured_photo.location | escape }} · <time datetime="{{ featured_photo.year }}">{{ featured_photo.year }}</time></figcaption>
</figure>

[View the photo gallery]({{ '/photography/' | relative_url }})
