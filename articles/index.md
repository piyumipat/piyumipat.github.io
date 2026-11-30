---
layout: default
title: Articles
description: Notes and articles on AI and automation projects.
permalink: /articles/
---

<header class="page-intro">
  <p class="eyebrow">Field notes</p>
  <h1>Articles</h1>
  <p>Concise explorations of the concepts, choices, and evidence behind the projects.</p>
</header>

{% if site.posts.size > 0 %}
<div class="project-list">
{% for post in site.posts %}
  <a class="project-card" href="{{ post.url | relative_url }}">
    <span class="card-kicker">Article · {{ post.date | date: '%d %B %Y' }}</span>
    <h2>{{ post.title | escape }}</h2>
    <p>{{ post.description | escape }}</p>
    <span class="card-cta">Read article</span>
  </a>
{% endfor %}
</div>
{% else %}
<div class="empty-state">
  <span class="empty-symbol" aria-hidden="true">✦</span>
  <h2>Articles in progress.</h2>
  <p>Articles will appear here as they are prepared.</p>
</div>
{% endif %}
