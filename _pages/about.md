---
permalink: /
title: "About Me"
seo_title: "Zixing Guo"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% assign cv_version = site.time | date: '%s' %}
{% assign cv_pdf = '/assets/Zixing_Guo_CV.pdf' | relative_url | append: '?v=' | append: cv_version %}
{% assign working_paper = site.publications | where: "category", "manuscripts" | first %}

<p class="home-lead">I am a Lecturer / Assistant Professor in the School of Economics at Renmin University of China. I received my Ph.D. in Economics from Boston University. My research interests are in macroeconomics, monetary economics, and financial economics, with a current focus on firm dynamics.</p>

<div class="home-actions">
  <a class="academic-btn academic-btn--primary" href="{{ cv_pdf }}" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-file-pdf" aria-hidden="true"></i> Curriculum Vitae</a>
  <a class="academic-btn academic-btn--secondary" href="{{ '/publications/' | relative_url }}">All Research <span aria-hidden="true">&rarr;</span></a>
</div>

{% if working_paper %}
  {% assign working_paper_pdf = '' %}
  {% if working_paper.paperurl %}
    {% if working_paper.paperurl contains '://' %}
      {% assign working_paper_pdf = working_paper.paperurl | replace: ' ', '%20' %}
    {% else %}
      {% assign working_paper_pdf = working_paper.paperurl | relative_url | replace: ' ', '%20' %}
    {% endif %}
  {% endif %}

  {% assign working_paper_slides = '' %}
  {% if working_paper.slidesurl %}
    {% if working_paper.slidesurl contains '://' %}
      {% assign working_paper_slides = working_paper.slidesurl | replace: ' ', '%20' %}
    {% else %}
      {% assign working_paper_slides = working_paper.slidesurl | relative_url | replace: ' ', '%20' %}
    {% endif %}
  {% endif %}

<section class="home-section" aria-labelledby="featured-paper-heading">
  <h2 id="featured-paper-heading" class="section-eyebrow">Working Paper</h2>
  <article class="featured-paper">
    <h3 class="featured-paper__title">
      {% if working_paper_pdf != '' %}
        <a href="{{ working_paper_pdf }}" target="_blank" rel="noopener noreferrer">{{ working_paper.title }}</a>
      {% else %}
        {{ working_paper.title }}
      {% endif %}
    </h3>
    {% if working_paper.presentation %}
      <p class="featured-paper__meta">{{ working_paper.presentation }}</p>
    {% endif %}
    <div class="research-actions">
      {% if working_paper_pdf != '' %}
        <a class="action-pill action-pill--primary" href="{{ working_paper_pdf }}" target="_blank" rel="noopener noreferrer">Paper (PDF)</a>
      {% endif %}
      {% if working_paper_slides != '' %}
        <a class="action-pill" href="{{ working_paper_slides }}" target="_blank" rel="noopener noreferrer">Slides (PDF)</a>
      {% endif %}
      <a class="action-link" href="{{ '/publications/' | relative_url }}">Read full abstract <span aria-hidden="true">&rarr;</span></a>
    </div>
  </article>
</section>
{% endif %}
