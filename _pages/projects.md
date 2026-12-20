---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

{% assign projects = site.projects | where_exp: "project", "project.overview" | sort: "overview.order" %}
{% for project in projects %}
  {% assign info = project.overview %}
  {% assign image = info.image | prepend: '/images/' | relative_url %}
  <article class="project">
    <a class="project__preview" href="{{ image }}" aria-label="Enlarge {{ info.title | escape }} preview">
      <img src="{{ image }}" alt="{{ info.alt | escape }}" loading="lazy">
    </a>
    <div>
      <h2><a href="{{ project.url | relative_url }}">{{ info.title | escape }}</a></h2>
      <p class="project__organization">
        {% if project.partner %}With {{ project.partner | escape }}{% else %}{{ project.venue | escape }}{% endif %}
        {% if info.status %}<span> · {{ info.status }}</span>{% endif %}
        {% if info.code %} · <a href="{{ info.code }}">GitHub</a>{% endif %}
      </p>
      {{ info.summary | markdownify }}
    </div>
  </article>
{% endfor %}
