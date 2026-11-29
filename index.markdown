---
layout: home
title: Guanfang Dong
update: "Last Updated: Nov 2026"
---

<section class="hero-card">
  <div class="hero-avatar-wrap">
    <img class="hero-avatar" src="{{ '/assets/profile.jpg' | relative_url }}" alt="Guanfang Dong">
  </div>
  <div class="hero-info">
    <span class="hero-kicker">Ph.D. in Computing Science</span>
    <h1 class="hero-name">Guanfang Dong, Ph.D.</h1>
    <p class="hero-role">Researcher · Huawei Edmonton Research Centre</p>
    <p class="hero-sub">Ph.D., Department of Computing Science, University of Alberta (2020–2025)</p>
    <p class="hero-focus">
      Research Focus: Efficient Diffusion Transformers · Distribution Learning · Computer Vision · Explainable &amp; Medical AI
    </p>
    <p class="hero-sub">
      Google Scholar: <strong>410</strong> Citations · h-index <strong>9</strong> · i10-index <strong>8</strong>
    </p>
    <div class="hero-links">
      <a class="social-pill social-pill--primary" href="mailto:{{ site.email }}">Email</a>
      <a class="social-pill" href="{{ site.scholar_url }}" target="_blank" rel="noopener">Google Scholar</a>
      <a class="social-pill" href="{{ site.semantic_scholar_url }}" target="_blank" rel="noopener">Semantic Scholar</a>
      <a class="social-pill" href="https://orcid.org/{{ site.orcid_id }}" target="_blank" rel="noopener">ORCID</a>
      <a class="social-pill" href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener">GitHub</a>
      <a class="social-pill" href="https://www.linkedin.com/in/{{ site.linkedin_username }}/" target="_blank" rel="noopener">LinkedIn</a>
    </div>
  </div>
</section>

<section class="section-block">
  <div class="section-header">
    <h2 class="section-title">About</h2>
  </div>
  <div class="bio-card">
    <p>
      I am a Researcher at the <strong>Huawei Edmonton Research Centre</strong>. I received my Ph.D. in Computing Science from the <strong>University of Alberta</strong> in 2025 under the supervision of Professor <a href="https://scholar.google.com/citations?user=M6f0bX0AAAAJ" target="_blank" rel="noopener">Anup Basu</a> at the Multimedia Research Centre. Previously, I earned my M.Sc. in Information Technology from the <strong>Hong Kong University of Science and Technology (HKUST)</strong> in 2020 (Top Student Award) and my B.Sc. in Computing Science from the University of Alberta in 2019.
    </p>
    <p>
      My research centers on generative modeling, efficient Vision Foundation Model representations for Diffusion Transformers, explicit and differentiable distribution learning, frequency-domain neural acceleration, and explainable AI for medical imaging.
    </p>
  </div>
</section>

<section class="section-block">
  <div class="section-header">
    <h2 class="section-title">News &amp; Highlights</h2>
  </div>
  <ul class="news-list">
    <li class="news-item">
      <span class="news-date">2026</span>
      <span class="news-text"><strong>ICML 2026:</strong> Our paper <em>RePack then Refine: Efficient Diffusion Transformers with Vision Foundation Models</em> was accepted to ICML 2026 (<a href="https://github.com/guanfangdong/RePack-then-Refine" target="_blank" rel="noopener">Code</a>, <a href="https://arxiv.org/abs/2512.12083" target="_blank" rel="noopener">arXiv</a>).</span>
    </li>
    <li class="news-item">
      <span class="news-date">2026</span>
      <span class="news-text"><strong>IEEE TNNLS:</strong> <em>Monte Carlo Marginalization: A Differentiable Method to Learn High-Dimensional Distributions</em> is published in <em>IEEE Transactions on Neural Networks and Learning Systems</em>.</span>
    </li>
    <li class="news-item">
      <span class="news-date">2026</span>
      <span class="news-text"><strong>Bioengineering:</strong> Co-authored <em>MARU-MTL: A Mamba-Enhanced Multi-Task Learning Framework for Continuous Blood Pressure Estimation Using Radar Pulse Waves</em>.</span>
    </li>
    <li class="news-item">
      <span class="news-date">2025</span>
      <span class="news-text"><strong>Ph.D. Graduation &amp; New Role:</strong> Successfully completed my Ph.D. in Computing Science at the University of Alberta and joined the <strong>Huawei Edmonton Research Centre</strong> as a Researcher.</span>
    </li>
    <li class="news-item">
      <span class="news-date">2024</span>
      <span class="news-text"><strong>IEEE TIP &amp; ACM MMAsia:</strong> Published <em>Learning Temporal Distribution and Spatial Correlation Toward Universal Moving Object Segmentation</em> in <em>IEEE TIP</em> and <em>Accelerating Inference of Networks in the Frequency Domain</em> in <em>ACM MMAsia</em>.</span>
    </li>
  </ul>
</section>

<section class="section-block">
  <div class="section-header">
    <h2 class="section-title">Research Interests</h2>
  </div>
  <div class="interest-grid">
    <div class="interest-card">
      <h3>Generative Models &amp; Diffusion Transformers</h3>
      <p>Efficient DiT training and inference via compressed Vision Foundation Model representations and latent-guided refinement.</p>
    </div>
    <div class="interest-card">
      <h3>Distribution Learning</h3>
      <p>Monte Carlo marginalization, differentiable density estimation, and high-dimensional distribution modeling for vision and clustering.</p>
    </div>
    <div class="interest-card">
      <h3>Frequency-Domain Neural Networks</h3>
      <p>Frequency regularization and inference acceleration to eliminate redundancy in deep convolutional architectures.</p>
    </div>
    <div class="interest-card">
      <h3>Medical Imaging &amp; Explainable AI</h3>
      <p>Gradient-based XAI feature-preserving losses, portable ultrasound denoising, and interpretable medical segmentation.</p>
    </div>
  </div>
</section>

<section class="section-block">
  <div class="section-header">
    <h2 class="section-title">Selected Publications</h2>
    <a class="section-link" href="{{ '/publications/' | relative_url }}">View all {{ site.data.publications | size }} publications &rarr;</a>
  </div>
  <div class="pub-list">
    {%- assign selected_pubs = site.data.publications | where: "selected", true -%}
    {%- for pub in selected_pubs -%}
      {%- include pub_card.html pub=pub prefix="home" -%}
    {%- endfor -%}
  </div>
</section>

<section class="section-block">
  <div class="section-header">
    <h2 class="section-title">Open-Source Projects</h2>
    <a class="section-link" href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener">GitHub Profile &rarr;</a>
  </div>
  <div class="project-grid">
    {%- for proj in site.data.projects -%}
    <a class="project-card" href="{{ proj.url }}" target="_blank" rel="noopener">
      <div>
        <div class="project-tag">{{ proj.tag }}</div>
        <h3 class="project-name">{{ proj.name }}</h3>
        <p class="project-desc">{{ proj.description }}</p>
      </div>
      <div class="project-footer">
        <span>{{ proj.language }}</span>
        <span>View Repository &rarr;</span>
      </div>
    </a>
    {%- endfor -%}
  </div>
</section>

<section class="section-block">
  <div class="visitor-map-wrap">
    <script type="text/javascript" id="clustrmaps" src="//cdn.clustrmaps.com/map_v2.js?cl=ffffff&w=260&t=m&d=N-UhLNh1aPr-MNvJ51WE7W80gYu6JH8niQ-sYwR71Tk&co=2d78ad&cmo=3acc3a&cmn=ff5353&ct=ffffff"></script>
  </div>
</section>
