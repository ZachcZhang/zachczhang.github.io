---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% for paper in site.data.publications %}
  {% assign preview = paper.image | prepend: '/images/publications/' | relative_url %}
  <article class="publication" id="{{ paper.id }}">
    <a class="publication__preview image-popup" href="{{ preview }}" aria-label="Enlarge preview of {{ paper.title | escape }}">
      <img src="{{ preview }}" alt="{{ paper.alt | escape }}" width="1200" height="600">
      <span>{{ paper.venue }}</span>
    </a>
    <div>
      <h2>{{ paper.title | escape }}</h2>
      {{ paper.authors | markdownify }}
      <p class="publication__venue">
        <em>{{ paper.venue }}{% if paper.track %} · {{ paper.track }}{% endif %}</em>
        {% if paper.rank %}<strong>{{ paper.rank }}</strong>{% endif %}
      </p>
      {% if paper.topics %}
        <ul aria-label="Research topics">
          {% for topic in paper.topics %}<li>{{ topic }}</li>{% endfor %}
        </ul>
      {% endif %}
    </div>
  </article>
{% endfor %}

## Other publications
- **Deep Learning-based Prediction of Recurrence Patterns in Hepatocellular Carcinoma Using Multimodal Data**.
