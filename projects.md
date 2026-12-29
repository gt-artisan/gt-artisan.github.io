---
layout: default
title: "Projects — ARTISAN"
heading: "Projects"
lede: "Platforms, tools, and research programs that connect AI, computing, and domain science."
permalink: /projects/
---

{% assign participating = site.data.projects | where: "group", "participating" %}

<section class="page-section">
  <h2>What we are building</h2>
  <div class="card-grid">
    {% for project in site.data.projects %}{% unless project.group == "participating" %}
    <article class="card{% if project.featured %} card-featured{% endif %}">
      <h3>{{ project.name }}</h3>
      <p>{{ project.summary }}</p>
      {% include project-links.html project=project %}
    </article>
    {% endunless %}{% endfor %}
  </div>
</section>

<section class="page-section">
  <h2>Participating projects</h2>
  <div class="card-grid">
    {% for project in participating %}
    <article class="card">
      <h3>{{ project.name }}</h3>
      <p>{{ project.summary }}</p>
      {% include project-links.html project=project %}
    </article>
    {% endfor %}
  </div>
</section>
