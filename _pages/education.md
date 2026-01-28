---
layout: default
permalink: /education/
author_profile: false
title: Education
---

<div class="education-cards">
  {% for edu in site.data.education %}
    <div class="edu-card">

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

      {% if edu.description %}
        <p class="edu-desc">{{ edu.description | markdownify}}</p>
      {% endif %}

      {% if edu.specialisation %}
        <p class="edu-spec"><strong>Specialisation:</strong> {{ edu.specialisation }}</p>
      {% endif %}

      {% if edu.courses %}
        <h4 class="edu-courses-title">Courses</h4>
        <ul class="edu-courses">
          {% for course in edu.courses %}
            <li>{{ course }}</li>
          {% endfor %}
        </ul>
      {% endif %}

      <ul class="edu-details">
        {% if edu.thesis %}
          <li><strong>Research Project:</strong> {{ edu.thesis }}</li>
        {% endif %}
        {% if edu.design_project %}
          <li><strong>Design Project:</strong> {{ edu.design_project }}</li>
        {% endif %}
        {% if edu.internship %}
          <li><strong>Internship:</strong> {{ edu.internship }}</li>
        {% endif %}
      </ul>

    </div>
  {% endfor %}
</div>
