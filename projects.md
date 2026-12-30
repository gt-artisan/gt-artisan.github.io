---
layout: default
title: "Projects — ARTISAN"
heading: "Projects"
lede: "Platforms, tools, and research programs that connect AI, computing, and domain science."
permalink: /projects/
---

{% for area in site.data.research_areas %}
{% assign area_projects = site.data.projects | where: "area", area.id %}
<section class="page-section" id="{{ area.id }}">
  <h2>{{ area.title }}</h2>
  <p>{{ area.summary }}</p>
  <div class="card-grid">
    {% for project in area_projects %}
    {% assign label = nil %}{% if project.group == "participating" %}{% assign label = "Participating project" %}{% endif %}
    <article class="card" id="{{ project.name | slugify }}">
      {% include project-card.html project=project label=label %}
    </article>
    {% endfor %}
  </div>
</section>
{% endfor %}
