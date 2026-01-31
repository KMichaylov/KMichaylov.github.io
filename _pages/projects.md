---
layout: default
permalink: /projects/
title: Projects
author_profile: false
---
<!-- TODO: For the beginning, add your design project and the thesises you created and also your personal project -->

<div class="projects-grid">

  {% for project in site.projects %}
    <div class="project-card">

      {% if project.teaser %}
        <img
          class="project-image"
          src="{{ project.teaser | relative_url }}"
          alt="{{ project.title }}">
      {% endif %}

      <h3 class="project-title">
        <a href="{{ project.url | relative_url }}">
          {{ project.title }}
        </a>
      </h3>

      {% if project.excerpt %}
        <p class="project-excerpt">
          {{ project.excerpt }}
        </p>
      {% endif %}

      {% if project.tags %}
        <div class="project-tags">
          {% for tag in project.tags %}
            <span class="project-tag">{{ tag }}</span>
          {% endfor %}
        </div>
      {% endif %}

      <div class="project-links">

        {% if project.article %}
          <a class="project-btn" href="{{ project.article }}" target="_blank">
            Article
          </a>
        {% endif %}

        {% if project.demo %}
          <a class="project-btn" href="{{ project.demo }}" target="_blank">
            Demo
          </a>
        {% endif %}

        {% if project.source %}
          <a class="project-btn" href="{{ project.source }}" target="_blank">
            Source
          </a>
        {% endif %}

      </div>

    </div>
  {% endfor %}

</div>
