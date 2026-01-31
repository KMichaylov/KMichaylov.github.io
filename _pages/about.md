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

## Principles

## Interests

### Technologies
Here are few technologies with which I have worked with.
<!-- TODO: Add the technologies as SVGs here -->
<!-- TODO: Divide the Technologies per category -->
{% for group in site.data.technologies %}
#### {{ group.category }}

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
<!-- TODO: Try to improve this and make it more visually appealing -->
- ⚽ **Sports** - Football and volleyball enthusiast  
- 📚 **Reading** - Technical books, classic fiction, psychology, and economics  
- 🏛 **Architecture** - Strong appreciation for Art Nouveau  
- 🎵 **Music** - Strong appreciation for Art Nouveau  
- 🎬 **Movies** - Enjoying to watching movies and go to the cinema

## Languages

- **Bulgarian** - Native (C2)  
- **English** - Professional proficiency (C1)  
- **Dutch** - Intermediate (B1)  
- **French** - Basic (A2)
