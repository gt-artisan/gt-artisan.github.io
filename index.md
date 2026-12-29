---
layout: default
title: "ARTISAN — Georgia Tech"
---

<div class="simple-home">

<section class="sh-section sh-hero">
  <h1>Where science, AI, and infrastructure come together.</h1>
  <p class="sh-lede">We bring science, AI, and high-performance computing together. Grand scientific challenges demand <span class="sh-accent-cross">interdisciplinary</span> teams that combine domain insight, advanced models, and HPC infrastructure <span class="sh-accent-scale">at scale</span>.</p>
  <div class="sh-actions">
    <a class="sh-btn sh-btn-solid" href="#contact">Bring us a challenge</a>
    <a class="sh-btn" href="{{ '/projects/' | relative_url }}">See our projects</a>
  </div>
  <div class="sh-why" aria-label="Why interdisciplinary work and scale matter">
    <article class="sh-why-item sh-why-cross">
      <p class="sh-why-kicker">Why interdisciplinary?</p>
      <h2>Grand challenges cross boundaries.</h2>
      <p>Combining scientific expertise with AI and deep engineering engagement is key to addressing grand scientific challenges.</p>
    </article>
    <article class="sh-why-item sh-why-scale">
      <p class="sh-why-kicker">Why scale?</p>
      <h2>Capability grows with scale.</h2>
      <p>Scalable approaches have transformative power. Grand challenges often require data, training, and infrastructure at scale.</p>
    </article>
  </div>
</section>

<section class="sh-section" id="research">
  <h2>Areas of focus</h2>
  <p class="sh-note">Our work spans three connected areas, from the models scientists use to the systems that run them.</p>
  <ul class="point-grid">
    <li><strong>AI-driven solutions for science and engineering.</strong> Foundation and domain models, AI agents, and surrogate models, trained and run at HPC scale.</li>
    <li><strong>Cyberinfrastructure and distributed systems.</strong> Gateways, workflows, data movement, and identity, connecting laptops, clouds, and national supercomputers.</li>
    <li><strong>Interpretable AI for scientific discovery.</strong> Methods that show what a scientific model has learned, from protein structure prediction to molecular simulation.</li>
  </ul>
</section>

<section class="sh-section" id="projects">
  <p class="sh-eyebrow">Projects</p>
  <h2>What we are building</h2>
  <ul class="sh-projects">
    {% assign home_projects = site.data.projects | where: "home", true %}
    {% for project in home_projects %}
    <li class="card{% if project.featured %} card-featured{% endif %}">
      <h3>{{ project.name }}</h3>
      <p>{{ project.summary }}</p>
      {% include project-links.html project=project %}
    </li>
    {% endfor %}
  </ul>
  <p class="sh-note sh-more"><a href="{{ '/projects/' | relative_url }}">See all {{ site.data.projects.size }} projects</a> <a href="{{ '/scientific-software/' | relative_url }}">Scientific software we maintain</a></p>
</section>

<section class="sh-section" id="publications">
  <p class="sh-eyebrow">Publications</p>
  <h2>Selected publications</h2>
  <ul class="sh-pubs">
    <li><span class="sh-ptitle">Federated HPC Account Provisioning Using CILogon, COmanage, and PAM-Based OAuth2 Device Flow.</span> Jayathilake, Jayawardana, Wannipurage, and Marru. PEARC '26, Article 67, 2026. <a class="sh-pid" href="https://doi.org/10.1145/3785462.3815896">doi:10.1145/3785462.3815896</a></li>
    <li><span class="sh-ptitle">A Composable and Modular Framework for Protein Structure Prediction on HPC.</span> Vennamreddy, Virani, Yin, Ramasubramanian, Ramasamy, Krishnan, and Marru. PEARC '26, 2026. <a class="sh-pid" href="https://doi.org/10.1145/3785462.3815886">doi:10.1145/3785462.3815886</a></li>
    <li><span class="sh-ptitle">&Delta;-ML ensembles for selecting quantum chemistry methods to compute intermolecular interactions.</span> Wallace, Sherrill, and Krishnan, 2025. <a class="sh-pid" href="https://arxiv.org/abs/2511.17753">arXiv:2511.17753</a></li>
  </ul>
  <p class="sh-note"><a href="{{ '/publications/' | relative_url }}">See all {{ site.data.publications.size }} publications</a></p>
</section>

<section class="sh-section" id="people">
  <p class="sh-eyebrow">People</p>
  <h2>Who we are</h2>
  <p>ARTISAN brings together research staff, students, advisors, and collaborators from Georgia Tech and partner institutions.</p>
  {% comment %}The groups and their names come from people.md, so the two pages always match.{% endcomment %}
  {% assign people_page = site.pages | where: "path", "people.md" | first %}
  <div class="link-list">
    {% for group in people_page.directory %}
      {% assign members = site.data.people | where: "people_group", group.id %}
      {% if members.size > 0 %}<a href="{{ '/people/' | relative_url }}#{{ group.id }}">{{ group.label }} ({{ members.size }})</a>{% endif %}
    {% endfor %}
  </div>
</section>

<section class="sh-section" id="partners">
  <p class="sh-eyebrow">Partners</p>
  <h2>Funding and support</h2>
  <div class="sh-logos">
    <a class="sh-logo" href="https://www.nsf.gov/"><img src="{{ '/assets/images/partners/nsf.png' | relative_url }}" alt="U.S. National Science Foundation"></a>
    <a class="sh-logo" href="https://www.nih.gov/"><img src="{{ '/assets/images/partners/nih.png' | relative_url }}" alt="National Institutes of Health"></a>
    <a class="sh-logo sh-logo-dark" href="https://www.darpa.mil/"><img src="{{ '/assets/images/partners/darpa.svg' | relative_url }}" alt="DARPA"></a>
    <a class="sh-logo" href="https://www.nasa.gov/"><img src="{{ '/assets/images/partners/nasa.png' | relative_url }}" alt="NASA"></a>
    <a class="sh-logo" href="https://www.google.org/"><img src="{{ '/assets/images/partners/google-org.svg' | relative_url }}" alt="Google.org"></a>
    <a class="sh-logo sh-logo-fine" href="https://gra.org/"><img src="{{ '/assets/images/partners/gra.png' | relative_url }}" alt="Georgia Research Alliance"></a>
  </div>
  <p class="sh-note"><a href="{{ '/partners/' | relative_url }}">See our industry, university, and Georgia Tech partners</a></p>
</section>

<section class="sh-section" id="contact">
  <p class="sh-eyebrow">Work with us</p>
  <h2>Have a scientific challenge?</h2>
  <p class="sh-lede">A collaboration starts with the scientific problem, not the technology.</p>
  <p>Tell us what you are trying to solve. We work with research teams at Georgia Tech and beyond to shape the approach, build the methods and software, and run them at the scale the science demands. You do not need a finished plan or a funded project to get in touch.</p>

  <div class="sh-contact">
    <div class="card sh-contact-main">
      <p class="sh-plabel">Write to the center</p>
      <p><a class="sh-email" href="mailto:artisan@groups.gatech.edu">artisan@groups.gatech.edu</a></p>
      <p class="sh-note">This reaches the whole team. It helps to say what the scientific question is, and where you need collaboration: the science, the data, AI methods, or the computing.</p>
    </div>

    <div class="sh-contact-more">
      <p class="sh-plabel">Or reach out directly</p>
      <p>Contact the Center Director, <a href="{{ '/people/' | relative_url }}#suresh-marru">Suresh Marru</a>, or look through the <a href="{{ '/people/' | relative_url }}">individual team profiles</a> for a specific contact.</p>
      <p class="sh-plabel">Already have a Nexus award?</p>
      <p>The Advanced AI for Science Collaboration (AASC) pairs research teams with AI, HPC, and research engineering experts to turn promising AI4Science prototypes into scalable, reusable, and reproducible capability. It requires an active Nexus access award and does not provide computing resources.</p>
    </div>
  </div>
</section>

</div>
