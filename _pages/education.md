---
layout: default
permalink: /education/
author_profile: false
title: Education
---

<div class="edu-card">

  <!-- Tabs -->
  <div class="edu-tabs">
    {% for edu in site.data.education %}
      <button
        class="edu-tab {% if forloop.first %}active{% endif %}"
        data-tab="edu-{{ forloop.index }}">
        {{ edu.shortDegree }}
      </button>
    {% endfor %}
  </div>

  <!-- Panels -->
  <div class="edu-tabs-content">
    {% for edu in site.data.education %}
      <div id="edu-{{ forloop.index }}"
           class="edu-panel {% if forloop.first %}active{% endif %}">

        <!-- Top section: logo, degree, university, period -->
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
          <div class="edu-desc">{{ edu.description | markdownify }}</div>
        {% endif %}

        <!-- Specialisation -->
        {% if edu.specialisation %}
          <p class="edu-spec"><strong>Specialisation:</strong> {{ edu.specialisation }}</p>
        {% endif %}

        <!-- Courses -->
        {% if edu.courses %}
          <div class="edu-section">
            <p class="edu-section-title"><strong>Courses:</strong></p>
            <ul class="edu-list">
              {% for course in edu.courses %}
                <li>{{ course }}</li>
              {% endfor %}
            </ul>
          </div>
        {% endif %}

        <!-- Projects / Research / Internship -->
        {% if edu.thesis or edu.design_project or edu.internship %}
          <div class="edu-section">
            <p class="edu-section-title"><strong>Projects & Research:</strong></p>
            <ul class="edu-list">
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
        {% endif %}

      </div>
    {% endfor %}
  </div>

</div>

<script>
document.addEventListener("DOMContentLoaded", () => {
  const card = document.querySelector(".edu-card");
  const tabs = card.querySelectorAll(".edu-tab");
  const panels = card.querySelectorAll(".edu-panel");

  tabs.forEach(tab => {
    tab.addEventListener("click", () => {
      tabs.forEach(t => t.classList.remove("active"));
      panels.forEach(p => p.classList.remove("active"));

      tab.classList.add("active");
      const panel = card.querySelector("#" + tab.dataset.tab);
      if (panel) panel.classList.add("active");
    });
  });
});
</script>
