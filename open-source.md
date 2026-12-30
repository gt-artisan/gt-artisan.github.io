---
layout: default
title: "Open Source for Science"
browser_title: "Open Source for Science | ARTISAN"
heading: "Open Source for Science"
lede: "ARTISAN builds and sustains open source software that advances scientific discovery. We work with researchers, developers and global open source communities to create reusable tools, platforms and cyberinfrastructure for science and engineering."
permalink: /open-source/
---

<section class="page-section">
  <h2>Open source software we maintain</h2>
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
