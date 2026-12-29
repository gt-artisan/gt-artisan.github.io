---
layout: default
title: "Scientific Software — ARTISAN"
heading: "Scientific Software"
lede: "ARTISAN develops and supports open software platforms that enable scientific workflows, secure access, data movement, and research applications across distributed computing environments."
permalink: /scientific-software/
---

<section class="page-section">
  <h2>Software we maintain</h2>
  <div class="card-grid">
    {% for item in site.data.software %}
    <article class="card">
      <h3>{{ item.name }}</h3>
      <p>{{ item.desc }}</p>
      <span class="link-list"><a href="{{ item.url }}">Learn more<span class="visually-hidden"> about {{ item.name }}</span></a></span>
    </article>
    {% endfor %}
  </div>
</section>
