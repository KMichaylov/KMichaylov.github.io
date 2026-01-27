---
layout: default
permalink: /education/
author_profile: false
title: Education
---

# Education

<div class="education-cards">
  {% for edu in site.data.education %}
    <div class="edu-card">

      <!-- Top row: Logo, University/Degree, Period -->
      <div class="edu-top">
        {% if edu.logo %}
          <img src="{{ edu.logo }}" alt="{{ edu.university }} logo" class="edu-logo">
        {% endif %}
        <div class="edu-info">
          <h3 class="edu-degree">{{ edu.degree }}</h3>
          <p class="edu-institution">{{ edu.university }}</p>
        </div>
        <p class="edu-period">{{ edu.period }}</p>
      </div>

      <!-- Description -->
      {% if edu.description %}
        <p class="edu-desc">{{ edu.description }}</p>
      {% endif %}

      <!-- Details list -->
      <ul class="edu-details">
        {% if edu.thesis %}
          <li><strong>Thesis:</strong> {{ edu.thesis }}</li>
        {% endif %}
        {% if edu.design_project %}
          <li><strong>Project:</strong> {{ edu.design_project }}</li>
        {% endif %}
        {% if edu.internship %}
          <li><strong>Internship:</strong> {{ edu.internship }}</li>
        {% endif %}
      </ul>

    </div>
  {% endfor %}
</div>
