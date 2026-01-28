---
layout: default
permalink: /work/
author_profile: false
title: Work Experience
---

<div class="work-card">

  <!-- Tabs for companies -->
    {% for work in site.data.work %}
      <button class="work-tab {% if forloop.first %}active{% endif %}" data-tab="job-{{ forloop.index }}">
        {{ work.company }}
      </button>
    {% endfor %}
  </div>

  <div class="work-tabs-content">
    {% for work in site.data.work %}
      <div id="job-{{ forloop.index }}" class="work-panel {% if forloop.first %}active{% endif %}">

        <!-- Header -->
        <div class="work-top">
          {% if work.logo %}
            <img src="{{ work.logo }}" class="work-logo" alt="{{ work.company }} logo">
          {% endif %}

          <div class="work-info">
            <h3 class="work-role">{{ work.role }}</h3>
            <p class="work-company">{{ work.company }}</p>
          </div>

          <span class="work-period">{{ work.period }}</span>
        </div>

        <!-- Full content -->
        {% if work.summary %}
          <div class="work-desc">{{ work.summary | markdownify }}</div>
        {% endif %}

        {% if work.responsibilities %}
          <ul class="work-points">
            {% for item in work.responsibilities %}
              <li>{{ item }}</li>
            {% endfor %}
          </ul>
        {% endif %}

        {% if work.tech %}
          <ul class="tech-list">
            {% for tech in work.tech %}
              <li>{{ tech }}</li>
            {% endfor %}
          </ul>
        {% endif %}

      </div>
    {% endfor %}
  </div>

</div>

<script>
document.addEventListener("DOMContentLoaded", () => {
  const card = document.querySelector(".work-card");
  const tabs = card.querySelectorAll(".work-tab");
  const panels = card.querySelectorAll(".work-panel");

  tabs.forEach(tab => {
    tab.addEventListener("click", () => {
      tabs.forEach(t => t.classList.remove("active"));
      panels.forEach(p => p.classList.remove("active"));

      tab.classList.add("active");
      card.querySelector("#" + tab.dataset.tab).classList.add("active");
    });
  });
});
</script>
