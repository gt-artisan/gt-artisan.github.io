---
layout: default
title: "People — ARTISAN"
heading: "People"
lede: "A diverse and interdisciplinary group of faculty, researchers, and collaborators advancing the frontiers of science, AI, and cyberinfrastructure."
permalink: /people/
---

{% assign alphabetical_people = site.data.people | sort: "name" %}
{% assign resident_scientists = alphabetical_people | where: "people_group", "resident-scientists" %}
{% assign resident_engineers = alphabetical_people | where: "people_group", "resident-engineers" %}
{% assign affiliated_scientists = alphabetical_people | where: "people_group", "affiliated-scientists" %}
{% assign collaborators = alphabetical_people | where: "people_group", "collaborators" %}
{% assign students = alphabetical_people | where: "people_group", "students" %}
{% assign alumni = alphabetical_people | where: "people_group", "alumni" %}

<section class="page-section" id="resident-scientists">
  <h2>Resident Scientists</h2>
  <div class="person-list">
    {% for person in resident_scientists %}{% include person-profile.html person=person %}{% endfor %}
  </div>
</section>

<section class="page-section" id="resident-engineers">
  <h2>Resident Research &amp; Systems Engineers</h2>
  <div class="person-list">
    {% for person in resident_engineers %}{% include person-profile.html person=person %}{% endfor %}
  </div>
</section>

<section class="page-section" id="affiliated-scientists">
  <h2>Affiliated Scientists</h2>
  <div class="person-list">
    {% for person in affiliated_scientists %}{% include person-profile.html person=person %}{% endfor %}
  </div>
</section>

<section class="page-section" id="collaborators">
  <h2>Collaborators</h2>
  <div class="person-list">
    {% for person in collaborators %}{% include person-profile.html person=person %}{% endfor %}
  </div>
</section>

{% if students.size > 0 %}
<section class="page-section" id="students">
  <h2>Students</h2>
  <div class="person-list">
    {% for person in students %}{% include person-profile.html person=person %}{% endfor %}
  </div>
</section>
{% endif %}

{% if alumni.size > 0 %}
<section class="page-section" id="alumni">
  <h2>Alumni</h2>
  <div class="person-list">
    {% for person in alumni %}{% include person-profile.html person=person %}{% endfor %}
  </div>
</section>
{% endif %}
