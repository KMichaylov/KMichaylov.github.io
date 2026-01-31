---
permalink: /about/
author_profile: true
title: About Me
classes: wide
---
<!-- TODO: Polish it later, for now it is good -->

{: style="text-align: justify" }
Hi, I’m **Kristiyan Michaylov**, currently working as a Junior Software Engineer at IKEA in Amsterdam, the Netherlands.

{: style="text-align: justify" }
My interest in computers began early in childhood. When my father brought our first computer home, I was immediately fascinated by what it could do. That curiosity quickly turned into a love for computer games, and over time, into a deeper interest in software and in understanding how computers truly work.

{: style="text-align: justify" }
Today, my interests in software engineering span multiple directions. Areas such as software engineering, software design, project management, software architecture, and web development genuinely excite me. At the same time, I find compilers and programming language design particularly intriguing. Whenever I have the opportunity, I enjoy exploring them further. I strongly believe that successful software development goes beyond technical expertise. Teamwork, planning, and clear communication are just as essential. My goal is to apply my technical knowledge while balancing social and organizational perspectives to create effective and meaningful solutions.

{: style="text-align: justify" }
Despite this technical background, my life does not revolve solely around technology. I am an avid sports fan, especially when it comes to football and volleyball, and I enjoy watching both whenever I can. Reading is another important part of my daily routine - from technical literature to classic fiction, psychology, and economics. Additionally, I have a deep appreciation for architecture, with Art Nouveau being my favorite style.

{: style="text-align: justify" }
I hope this introduction gives you a clear picture of who I am as a person first and foremost.

## Personal Mottos

Having some personal mottos or guiding principles in life is crucial. Here are a few that are especially important to me:

1. Trust the process.

2. Do your best and expect that eventually good things will follow.

3. Commit to lifelong learning.

## Quotes

Here are some quotes that I really like:

> He who has a why to live for can bear almost any how. – Nietzsche

> To live is to suffer; to survive is to find meaning in the suffering. – Nietzsche

> Be yourself; everyone else is already taken. ― Oscar Wilde

## Technologies

Below you can find the technologies I have predominantly worked with.
{% for group in site.data.technologies %}

### {{ group.category }}

<div class="tech-grid">
  {% for tech in group.items %}
    <div class="tech-card">
      <div class="tech-icon">
        <img src="{{ tech.icon }}" alt="{{ tech.name }} logo" loading="lazy">
      </div>
      <span class="tech-name">{{ tech.name }}</span>
    </div>
  {% endfor %}
</div>
{% endfor %}

## Hobbies

- ⚽ **Sports** - Football and volleyball enthusiast  
- 📚 **Reading** - Technical books, classic fiction, psychology, and economics  
- 🏛 **Architecture** - Strong appreciation for Art Nouveau  
- 🎵 **Music** - I enjoy a wide range of genres, including rock, pop, also classical music
- 🎬 **Movies** - Enjoying to watching movies and go to the cinema

## Languages

- **Bulgarian** - Native (C2)  
- **English** - Professional proficiency (C1)  
- **Dutch** - Intermediate (B1)  
- **French** - Pre-Intermediate (A2)
