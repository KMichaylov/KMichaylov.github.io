---
layout: default
permalink: /work/
author_profile: false
title: Experience
---

<div class="work-card">

  <div class="work-tabs">
    {% for work in site.data.work %}
      <button
        class="work-tab {% if forloop.first %}active{% endif %}"
        data-tab="job-{{ forloop.index }}">
        {{ work.company }}
      </button>
    {% endfor %}
  </div>

  <div >
    {% for work in site.data.work %}
      <div
        id="job-{{ forloop.index }}"
        class="work-panel {% if forloop.first %}active{% endif %}">

        <div class="work-top">
          {% if work.logo %}
            <img src="{{ work.logo }}" class="work-logo" alt="{{ work.company }} logo">
          {% endif %}

          <div class="work-info">
            <h1 class="work-company">{{ work.company }}</h1>
          </div>
        </div>

        {% for role in work.roles %}
          <div class="work-role-block {% unless forloop.last %}with-divider{% endunless %}">
          <div class="work-role-header">
            <div class="work-role-meta">
              <h4 class="work-role">{{ role.title }}</h4>
                <span class="work-location">{{ role.location }}</span>
            </div>
            <span class="work-period">{{ role.period }}</span>
          </div>

            {% if role.summary %}
              <div class="work-desc">
                {{ role.summary | markdownify }}
              </div>
            {% endif %}

            {% if role.responsibilities %}
              <ul class="work-points">
                {% for item in role.responsibilities %}
                  <li>{{ item }}</li>
                {% endfor %}
              </ul>
            {% endif %}

            {% if role.tech %}
              <ul class="tech-list">
                {% for tech in role.tech %}
                  <li>{{ tech }}</li>
                {% endfor %}
              </ul>
            {% endif %}

          </div>
        {% endfor %}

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
