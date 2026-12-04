---
layout: single
title: "Curriculum Vitae"
permalink: /cv/
author_profile: true
---

{% assign cv_version = site.time | date: '%s' %}
{% assign cv_pdf = '/assets/Zixing_Guo_CV.pdf' | relative_url | append: '?v=' | append: cv_version %}

<div class="cv-toolbar">
  <a class="academic-btn academic-btn--primary" href="{{ cv_pdf }}" download><i class="fa-solid fa-download" aria-hidden="true"></i> Download CV (PDF)</a>
  <a class="academic-btn academic-btn--secondary" href="{{ cv_pdf }}" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> Open in New Tab</a>
</div>

<div class="cv-frame">
  <iframe class="cv-preview" title="Zixing Guo's curriculum vitae" src="{{ cv_pdf }}#navpanes=0" width="100%" height="900">
    <p>If the PDF cannot be embedded in your browser, please download it directly: <a href="{{ cv_pdf }}">Download my CV (PDF)</a>.</p>
  </iframe>
</div>
