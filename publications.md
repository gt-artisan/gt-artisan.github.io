---
layout: default
title: "Publications — ARTISAN"
heading: "Publications"
permalink: /publications/
---

<div class="pub-list">

{% assign pubs = site.data.publications %}
{% if pubs and pubs.size > 0 %}
  {% assign pubs_sorted = pubs | sort: "year" | reverse %}
  {% assign years = pubs_sorted | map: "year" | uniq %}

  <nav class="pub-years" aria-label="Publications by year">
    <p>{{ pubs.size }} publications. Jump to a year:</p>
    <div class="link-list">{% for y in years %}<a href="#y{{ y }}">{{ y }}</a>{% endfor %}</div>
  </nav>

  {% for y in years %}
  <section class="page-section" id="y{{ y }}">
  <h2>{{ y }}</h2>
  <ul class="pub-items">
    {% for p in pubs_sorted %}
      {% if p.year == y %}
      <li>
        {% if p.url %}{% assign link = p.url %}
        {% elsif p.doi %}{% assign link = p.doi | prepend: "https://doi.org/" %}
        {% elsif p.arxiv %}{% assign link = p.arxiv | prepend: "https://arxiv.org/abs/" %}
        {% elsif p.pdf %}{% assign link = p.pdf %}
        {% else %}{% assign link = nil %}{% endif %}

        <span class="pub-item-title">
          {% if link %}<a href="{{ link }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}
        </span>

        {% if p.authors and p.authors.size > 0 %}
        {% comment %}BibTeX stores some names as "Last, First"; show them all as "First Last".{% endcomment %}
        <span class="pub-item-authors">{% for a in p.authors %}{% assign parts = a | split: ", " %}{% if a == "others" %}et al.{% elsif parts.size == 2 %}{{ parts[1] }} {{ parts[0] }}{% else %}{{ a }}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}</span>
        {% endif %}

        {% if p.venue %}
        <span class="pub-item-venue">{{ p.venue }}, {{ p.year }}</span>
        {% endif %}
      </li>
      {% endif %}
    {% endfor %}
  </ul>
  </section>
  {% endfor %}

{% else %}
  <p>No publications found.</p>
{% endif %}

{% comment %}This list is generated from _data/publications.bib. Add an entry there and the page updates on the next build. End a shortened author list with "and others" to show "et al."{% endcomment %}

</div>
