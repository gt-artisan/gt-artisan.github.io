---
layout: default
title: "ARTISAN — Georgia Tech"
---

<div class="simple-home">

<section class="sh-section sh-hero">
  <h1>How does AI change the questions scientists can ask?</h1>
  <p class="sh-lede">Decades ago, computational science let us run experiments in simulation that we could never run in a lab. Today, AI is changing how we choose which experiments to run and what we can learn from them.</p>
  <p class="sh-lede">At ARTISAN, we start with a question that scientists at Georgia Tech and beyond have struggled to answer. We work with them to rethink the problem, advance the AI methods it demands, and build the open source software and computing systems to test new ideas.</p>
  <div class="sh-actions">
    <a class="sh-btn sh-btn-solid" href="#contact">Bring us a research question</a>
    <a class="sh-btn" href="{{ '/projects/' | relative_url }}">Explore our projects</a>
  </div>
</section>

<section class="sh-section" id="research">
  <h2>Questions we’re working on</h2>
  <div class="sh-questions">
    <article>
      <h3>Where is a more accurate calculation worth the cost?</h3>
      <p>Our team used machine learning to estimate the error in different methods for calculating how molecules interact. That could help chemists decide where extra computing time will make a difference.</p>
      {% comment %}Numbers: arXiv:2511.17753, HF/aug-cc-pVDZ/CP against the CCSD(T)/CBS/CP reference. Bar widths are to scale.{% endcomment %}
      <figure class="sh-bars">
        <figcaption>Average error of one low-cost method, in kcal/mol</figcaption>
        <dl>
          <div><dt>On its own</dt><dd><span class="sh-bar" style="width: 100%"></span>2.89</dd></div>
          <div><dt>With the machine learning correction</dt><dd><span class="sh-bar" style="width: 2.8%"></span>0.08</dd></div>
        </dl>
        <p>From one test on the study’s dataset. A smaller error means closer agreement with its high-accuracy reference.</p>
      </figure>
      <p class="link-list"><a href="https://arxiv.org/abs/2511.17753">Read the study<span class="visually-hidden"> on quantum chemistry methods</span></a></p>
    </article>
    <article>
      <h3>What makes a protein structure prediction accurate?</h3>
      <p>The answer can depend on the protein. We study which parts of a model matter and build tools that let researchers see what happens inside it.</p>
      <p class="sh-plabel">The finding</p>
      <p>In a study of the OpenFold model, some components mattered for most proteins, while the importance of others varied. For several, it was linked to the protein’s length.</p>
      <p class="sh-plabel">The tool</p>
      <p>VizFold, a related project, lets researchers explore protein structure models in the browser.</p>
      <p class="link-list"><a href="https://arxiv.org/abs/2511.14781">Read the study<span class="visually-hidden"> of OpenFold</span></a> <a href="https://vizfold.github.io/">Explore VizFold</a></p>
    </article>
  </div>
  <p class="sh-note sh-after"><a href="{{ '/research/' | relative_url }}">More on our research</a></p>
</section>

<section class="sh-section" id="approach">
  <h2>What it takes to test an idea</h2>
  <ul class="point-grid">
    <li><strong>Models and scientific tests</strong> We start by asking what evidence would change a scientist’s mind. That decision guides how we design a model, what we compare it with, and where we look for failures.</li>
    <li><strong>AI harnesses</strong> A model needs software around it to connect data and scientific tools, run comparisons, and record the results. We call this an AI harness. The <a href="https://github.com/cyber-shuttle/cybershuttle-ai4science-foundry">Cybershuttle AI4Science Foundry</a> is a community registry where teams can share models, workflows, and benchmarks.</li>
    <li><strong>Cyberinfrastructure and open source</strong> Large experiments need computing power that is easy to reach. Through open source projects such as <a href="https://airavata.apache.org/">Apache Airavata</a>, other teams can adapt the software that runs scientific workflows and contribute improvements.</li>
  </ul>
</section>

<section class="sh-section" id="projects">
  <p class="sh-eyebrow">Projects</p>
  <h2>What we are building</h2>
  <ul class="sh-projects">
    {% for area in site.data.research_areas %}
    {% assign home_projects = site.data.projects | where: "area", area.id | where: "home", true %}
    {% for project in home_projects %}
    <li class="card">
      {% include project-card.html project=project label=area.short summary=project.home_summary %}
    </li>
    {% endfor %}
    {% endfor %}
  </ul>
  <p class="sh-note sh-more"><a href="{{ '/projects/' | relative_url }}">See all {{ site.data.projects.size }} projects</a> <a href="{{ '/open-source/' | relative_url }}">Explore our open source software</a></p>
</section>

<section class="sh-section" id="contact">
  <p class="sh-eyebrow">Work with us</p>
  <h2>What question have you had to set aside?</h2>
  <p class="sh-lede">Tell us what you want to understand, what gets in the way, and what evidence would help you move forward. You can start a conversation with us while the question is still taking shape.</p>

  <div class="sh-contact">
    <div class="card sh-contact-main">
      <p class="sh-plabel">Write to the center</p>
      <p><a class="sh-email" href="mailto:artisan@groups.gatech.edu">artisan@groups.gatech.edu</a></p>
      <p class="sh-note">This reaches the whole team. You do not need a finished plan or a funded project to get in touch.</p>
    </div>

    <div class="sh-contact-more">
      <p class="sh-plabel">Or reach out directly</p>
      <p>Contact the Center Director, <a href="{{ '/people/' | relative_url }}#suresh-marru">Suresh Marru</a>, or look through the <a href="{{ '/people/' | relative_url }}">individual team profiles</a> for a specific contact.</p>
      <p class="sh-plabel">Already have a Nexus award?</p>
      <p>The Advanced AI for Science Collaboration (AASC) pairs research teams with AI, HPC, and research engineering experts to turn promising AI4Science prototypes into scalable, reusable, and reproducible capability. It requires an active Nexus access award and does not provide computing resources.</p>
    </div>
  </div>
</section>

<section class="sh-section" id="publications">
  <p class="sh-eyebrow">Publications</p>
  <h2>Selected publications</h2>
  <ul class="sh-pubs">
    <li><span class="sh-ptitle">Federated HPC Account Provisioning Using CILogon, COmanage, and PAM-Based OAuth2 Device Flow.</span> Jayathilake, Jayawardana, Wannipurage, and Marru. PEARC '26, Article 67, 2026. <a class="sh-pid" href="https://doi.org/10.1145/3785462.3815896">doi:10.1145/3785462.3815896</a></li>
    <li><span class="sh-ptitle">A Composable and Modular Framework for Protein Structure Prediction on HPC.</span> Vennamreddy, Virani, Yin, Ramasubramanian, Ramasamy, Krishnan, and Marru. PEARC '26, 2026. <a class="sh-pid" href="https://doi.org/10.1145/3785462.3815886">doi:10.1145/3785462.3815886</a></li>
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

</div>
