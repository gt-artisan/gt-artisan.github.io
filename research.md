---
layout: default
title: "Research — ARTISAN"
heading: "Research"
lede: "We begin with the scientific question, then shape the approach and build the AI, software, and computing needed to answer it."
permalink: /research/
---

{% for area in site.data.research_areas %}
<section class="page-section" id="{{ area.id }}">
  <h2>{{ area.title }}</h2>
  <p>{{ area.summary }}</p>
  <div class="point-grid">
    {% for point in area.points %}
    <article>
      <h3>{{ point.title }}</h3>
      <p>{{ point.text }}</p>
    </article>
    {% endfor %}
  </div>
  {% assign area_projects = site.data.projects | where: "area", area.id %}
  <div class="link-list related-links">
    <span>Related work</span>
    {% for project in area_projects %}<a href="{{ '/projects/' | relative_url }}#{{ project.name | slugify }}">{{ project.name }}</a>{% endfor %}
    {% if area.software %}<a href="{{ '/scientific-software/' | relative_url }}">Scientific software</a>{% endif %}
  </div>
</section>
{% endfor %}

<section class="page-section" id="multidisciplinary-expertise">
  <h2>Multidisciplinary expertise</h2>
  <p>Bringing AI researchers, systems experts, and domain scientists together to solve complex scientific and engineering challenges.</p>
  <div class="point-grid">
    <article>
      <h3>Co-design</h3>
      <p>Work directly with domain scientists to understand research challenges and design AI and computational approaches around real scientific needs.</p>
    </article>
    <article>
      <h3>Collaborate</h3>
      <p>Bring together expertise across artificial intelligence, advanced computing, research software, and scientific disciplines to tackle problems no single field can address alone.</p>
    </article>
    <article>
      <h3>Translate</h3>
      <p>Turn emerging AI and computing methods into practical research capabilities that scientists and engineers can use to accelerate discovery.</p>
    </article>
  </div>
</section>
