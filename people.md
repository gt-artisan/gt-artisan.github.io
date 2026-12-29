---
layout: default
title: "People"
heading: "People"
lede: "Meet the staff, students and research partners who work together at ARTISAN."
permalink: /people/
directory:
  - id: center-research-staff
    label: Center Research Staff
    aliases: [resident-scientists, resident-engineers]
    description: Scientists and engineers who lead research, develop software and run computing systems at ARTISAN.
    sort_by: display_order
  - id: strategic-advisors
    label: Strategic Advisors
    description: Leaders who advise ARTISAN on its direction and partnerships.
  - id: students
    label: Students
    description: Undergraduate and graduate students working with ARTISAN.
  - id: affiliated-researchers
    label: Affiliated Researchers
    aliases: [affiliated-scientists]
    description: Researchers based in other units or institutions who have an ongoing role at ARTISAN across projects.
  - id: collaborating-researchers
    label: Collaborating Researchers
    aliases: [collaborators]
    description: Researchers who work with ARTISAN on a specific study, grant or software project.
  - id: alumni
    label: Alumni
    description: Former members of ARTISAN and the work they contributed to the center.
---

<nav class="link-list page-section" id="people-sections" aria-label="People by role">
  {% for category in page.directory %}
    {% assign members = site.data.people | where: "people_group", category.id %}
    {% if members.size > 0 %}
      <a href="#{{ category.id }}">{{ category.label }} ({{ members.size }})</a>
    {% endif %}
  {% endfor %}
</nav>

{% for category in page.directory %}
{% assign sort_by = category.sort_by | default: "name" %}
{% assign members = site.data.people | where: "people_group", category.id | sort: sort_by %}
{% if members.size > 0 %}
<section class="page-section" id="{{ category.id }}">
  {% comment %}Preserve links to the former section names.{% endcomment %}
  {% for old_id in category.aliases %}
    <span id="{{ old_id }}" aria-hidden="true"></span>
  {% endfor %}
  <h2>{{ category.label }}</h2>
  <p>{{ category.description }}</p>
  <div class="person-list">
    {% for person in members %}{% include person-profile.html person=person %}{% endfor %}
  </div>
  <a href="#people-sections">Back to directory sections</a>
</section>
{% endif %}
{% endfor %}