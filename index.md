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
    <a class="sh-btn" href="#projects">See our projects</a>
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
  <p class="sh-note">We begin with the scientific question, then shape the approach and build the AI, software, and computing needed to answer it.</p>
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
    {% for project in site.data.projects %}{% unless project.group == "participating" %}
    <li class="card{% if project.featured %} card-featured{% endif %}">
      <h3>{{ project.name }}</h3>
      <p>{{ project.summary }}</p>
      {% include project-links.html project=project %}
    </li>
    {% endunless %}{% endfor %}
  </ul>
  <div class="sh-project-group">
    <p class="sh-plabel">Participating projects</p>
    <ul class="sh-projects sh-projects-secondary">
      {% assign participating = site.data.projects | where: "group", "participating" %}
      {% for project in participating %}
      <li class="card">
        <h3>{{ project.name }}</h3>
        <p>{{ project.summary }}</p>
        {% include project-links.html project=project %}
      </li>
      {% endfor %}
    </ul>
  </div>
  <p class="sh-note"><a href="{{ '/projects' | relative_url }}">All projects</a></p>
</section>

<section class="sh-section" id="software">
  <p class="sh-eyebrow">Software</p>
  <h2>Scientific software we maintain</h2>
  <ul class="sh-software">
    {% for item in site.data.software %}
    <li><b>{% if item.url %}<a href="{{ item.url }}">{{ item.name }}</a>{% else %}{{ item.name }}{% endif %}</b> &mdash; {{ item.desc }}</li>
    {% endfor %}
  </ul>
  <p class="sh-note"><a href="{{ '/scientific-software' | relative_url }}">More on our software</a></p>
</section>

<section class="sh-section" id="collaboration">
  <p class="sh-eyebrow">Collaboration</p>
  <h2>How we work with science teams</h2>
  <p class="sh-lede">A collaboration starts with the scientific problem, not the technology.</p>
  <p>We partner with research teams at Georgia Tech and beyond to shape the approach, build the methods and software, and run them at the scale the science demands.</p>
  <div class="card sh-subnote">
    <p class="sh-plabel">Advanced AI for Science Collaboration (AASC)</p>
    <p>One route in, through Nexus. AASC pairs research teams with AI, HPC, and research engineering experts to move promising AI4Science prototypes toward scalable, reusable, and reproducible capability. It requires an active Nexus access award and does not provide computing resources.</p>
  </div>
</section>

<section class="sh-section" id="people">
  <p class="sh-eyebrow">People</p>
  <h2>Who we are</h2>

  <div class="sh-group">
    <p class="sh-group-label">Team</p>
    <ul class="sh-names">
      <li><b>Suresh Marru</b>Principal Research Scientist</li>
      <li><b>Eroma Abeysinghe</b>Senior Research Scientist</li>
      <li><b>Giri Krishnan</b>Principal Research Scientist</li>
      <li><b>Sudhakar Pamidighantam</b>Principal Research Scientist</li>
      <li><b>Dimuthu Wannipurage</b>Senior Research Engineer</li>
      <li><b>Lahiru Jayathilake</b>Research Scientist I</li>
      <li><b>Yasith Jayawardana</b>Research Scientist II</li>
      <li><b>David Chamberlin</b>Research Assistant</li>
    </ul>
  </div>

  <div class="sh-group">
    <p class="sh-group-label">Collaborators</p>
    <ul class="sh-names">
      <li><b>Aditya Prakash</b>College of Computing, Georgia Tech</li>
      <li><b>Alison Marsden</b>Stanford University</li>
      <li><b>Amanda Randles</b>Duke University</li>
      <li><b>Anand Iyer</b> College of Computing, Georgia Tech</li>
      <li><b>James C Gumbart</b>Georgia Tech </li>
      <li><b>Jeff Skolnick</b>School of Biological Sciences, Georgia Tech</li>
      <li><b>Justin Tran</b> Mechanical Engineering, Cal State Fullerton</li>
      <li><b>Kostas T. Konstantinidis</b>Georgia Tech</li>
      <li><b>Maxim Bazhenov</b>School of Medicine, UC San Diego</li>
      <li><b>Mohammed AlQuraishi</b>Systems Biology (in Computer Science), Columbia University</li>
      <li><b>Nabil Imam</b>College of Computing, Georgia Tech</li>
      <li><b>Polo Chau</b>College of Computing, Georgia Tech</li>
      <li><b>Rafael Bernardi</b>Auburn University </li>
      <li><b>Amitava Bhattacharjee</b>Princeton University and Princeton Plasma Physics Laboratory</li>
      <li><b>Anton Arkhipov</b>Allen Institute</li>
      <li><b>Cameron Smith</b>Rensselaer Polytechnic Institute</li>
      <li><b>Emad Tajkhorshid</b> UIUC</li>
      <li><b>Seid Koric</b>NCSA</li>
      <li><b>Shava Smallen</b>San Diego Supercomputer Center</li>
    </ul>
  </div>

  <div class="sh-group">
    <p class="sh-group-label">Strategic Advisors</p>
    <ul class="sh-names">
      <li><b>Chris Klaus</b>Entrepreneur, Fusen World</li>
      <li><b>David Sherrill</b>Executive Director, Institute for Data Engineering and Science (IDEaS), Georgia Tech</li>
      <li><b>Srinivas Aluru</b>Senior Associate Dean, College of Computing, Georgia Tech</li>
    </ul>
  </div>

  <div class="sh-group">
    <p class="sh-group-label">Students</p>
    <ul class="sh-names">
      <li><b>Ishan Khire</b>Undergraduate student, Georgia Tech</li>
      <li><b>Lucheng Fu</b>Graduate student, Georgia Tech</li>
      <li><b>Shangqing Xu</b>Graduate student, Georgia Tech</li>
      <li><b>Taylor Del Matto</b>Graduate student, Georgia Tech</li>
      <li><b>Wooseok Gwak</b>Graduate student, Georgia Tech</li>
    </ul>
  </div>

  <p class="sh-note">Alumni: Marcus Christie; Tyler Hayes, AI Research Scientist, Arsenale Bioyards.</p>
  <div class="sh-campus-partners">
    <p class="sh-plabel">Georgia Tech partners</p>
    <ul class="sh-partner-links link-list">
      <li><a href="https://www.cc.gatech.edu/">College of Computing</a></li>
      <li><a href="https://ideas.gatech.edu/">IDEaS</a></li>
      <li><a href="https://pace.gatech.edu/">PACE</a></li>
      <li><a href="https://ai4science.ai.gatech.edu/">College of Sciences AI4Science</a></li>
      <li><a href="https://petitinstitute.gatech.edu/">Petit Institute for Bioengineering and Bioscience</a></li>
      <li><a href="https://manufacturing.gatech.edu/facilities/ampf">AMPF</a></li>
      <li><a href="https://tech.ai.gatech.edu/techai">Tech AI</a></li>
    </ul>
  </div>
</section>

<section class="sh-section" id="publications">
  <p class="sh-eyebrow">Publications</p>
  <h2>Selected publications</h2>
  <ul class="sh-pubs">
    <li><span class="sh-ptitle">Federated HPC Account Provisioning Using CILogon, COmanage, and PAM-Based OAuth2 Device Flow.</span> Jayathilake, Jayawardana, Wannipurage, and Marru. PEARC '26, Article 67, 2026. <a class="sh-pid" href="https://doi.org/10.1145/3785462.3815896">doi:10.1145/3785462.3815896</a></li>
    <li><span class="sh-ptitle">A Composable and Modular Framework for Protein Structure Prediction on HPC.</span> Vennamreddy, Virani, Yin, Ramasubramanian, Ramasamy, Krishnan, and Marru. PEARC '26, 2026. <a class="sh-pid" href="https://doi.org/10.1145/3785462.3815886">doi:10.1145/3785462.3815886</a></li>
    <li><span class="sh-ptitle">&Delta;-ML ensembles for selecting quantum chemistry methods to compute intermolecular interactions.</span> Wallace, Sherrill, and Krishnan, 2025. <a class="sh-pid" href="https://arxiv.org/abs/2511.17753">arXiv:2511.17753</a></li>
    <li><span class="sh-ptitle">Quantifying the role of OpenFold components in protein structure prediction.</span> Hayes and Krishnan, 2025. <a class="sh-pid" href="https://arxiv.org/abs/2511.14781">arXiv:2511.14781</a></li>
    <li><span class="sh-ptitle">Cybershuttle: An end-to-end cyberinfrastructure continuum to accelerate discovery in science and engineering.</span> Marru et al. PEARC, 2023. <a class="sh-pid" href="https://doi.org/10.1145/3569951.3593602">doi:10.1145/3569951.3593602</a></li>
  </ul>
  <p class="sh-note"><a href="{{ '/publications' | relative_url }}">All publications</a></p>
</section>

<section class="sh-section" id="partners">
  <p class="sh-eyebrow">Partners</p>
  <h2>Funding, industry, and research partners</h2>
  <div class="sh-partners">
    <div>
      <p class="sh-plabel">Funding and support</p>
      <div class="sh-logos">
        <a class="sh-logo" href="https://www.nsf.gov/"><img src="{{ '/assets/images/partners/nsf.png' | relative_url }}" alt="U.S. National Science Foundation"></a>
        <a class="sh-logo" href="https://www.nih.gov/"><img src="{{ '/assets/images/partners/nih.png' | relative_url }}" alt="National Institutes of Health"></a>
        <a class="sh-logo sh-logo-dark" href="https://www.darpa.mil/"><img src="{{ '/assets/images/partners/darpa.svg' | relative_url }}" alt="DARPA"></a>
        <a class="sh-logo" href="https://www.nasa.gov/"><img src="{{ '/assets/images/partners/nasa.png' | relative_url }}" alt="NASA"></a>
        <a class="sh-logo" href="https://www.google.org/"><img src="{{ '/assets/images/partners/google-org.svg' | relative_url }}" alt="Google.org"></a>
        <a class="sh-logo sh-logo-fine" href="https://gra.org/"><img src="{{ '/assets/images/partners/gra.png' | relative_url }}" alt="Georgia Research Alliance"></a>
      </div>
    </div>
    <div>
      <p class="sh-plabel">Industry</p>
      <div class="sh-logos">
        <a class="sh-logo" href="https://www.google.com/"><img src="{{ '/assets/images/partners/google.png' | relative_url }}" alt="Google"></a>
        <a class="sh-logo" href="https://www.nvidia.com/"><img src="{{ '/assets/images/partners/nvidia.svg' | relative_url }}" alt="NVIDIA"></a>
      </div>
    </div>
    <div>
      <p class="sh-plabel">Research institutions</p>
      <div class="sh-logos">
        <a class="sh-logo" href="https://illinois.edu/"><img src="{{ '/assets/images/partners/uiuc.svg' | relative_url }}" alt="University of Illinois Urbana-Champaign"></a>
        <a class="sh-logo" href="https://ucsd.edu/"><img src="{{ '/assets/images/partners/ucsd.svg' | relative_url }}" alt="UC San Diego"></a>
        <a class="sh-logo sh-logo-dark" href="https://alleninstitute.org/"><img src="{{ '/assets/images/partners/allen-institute.svg' | relative_url }}" alt="Allen Institute"></a>
        <a class="sh-logo" href="https://www.princeton.edu/"><img src="{{ '/assets/images/partners/princeton.svg' | relative_url }}" alt="Princeton University"></a>
        <a class="sh-logo" href="https://www.columbia.edu/"><img src="{{ '/assets/images/partners/columbia.svg' | relative_url }}" alt="Columbia University"></a>
        <a class="sh-logo sh-logo-dark" href="https://www.ucla.edu/"><img src="{{ '/assets/images/partners/ucla.svg' | relative_url }}" alt="UCLA"></a>
        <a class="sh-logo" href="https://www.harvard.edu/"><img src="{{ '/assets/images/partners/harvard-dark.svg' | relative_url }}" alt="Harvard University"></a>
      </div>
    </div>
  </div>
  <p class="sh-note"><a href="{{ '/partners' | relative_url }}">More on our partners</a></p>
</section>

<section class="sh-section" id="contact">
  <p class="sh-eyebrow">Contact</p>
  <h2>Have a scientific challenge?</h2>
  <p>Tell us what you are trying to solve. We would like to hear about it, and we are ready to collaborate towards scientific challenges. You do not need a finished plan or a funded project to get in touch.</p>

  <div class="sh-contact">
    <div class="card sh-contact-main">
      <p class="sh-plabel">Write to the center</p>
      <p><a class="sh-email" href="mailto:artisan@groups.gatech.edu">artisan@groups.gatech.edu</a></p>
      <p class="sh-note">This reaches the whole team. It helps to say what the scientific question is, and where you need collaboration: the science, the data, AI methods, or the computing.</p>
    </div>

    <div class="sh-contact-people">
      <p class="sh-plabel">Or reach out directly</p>
      <p>Contact the Center Director, <a href="{{ '/people/' | relative_url }}#suresh-marru">Suresh Marru</a>, or look through the <a href="{{ '/people/' | relative_url }}">individual team profiles</a> for a specific contact.</p>
    </div>
  </div>
</section>

</div>
