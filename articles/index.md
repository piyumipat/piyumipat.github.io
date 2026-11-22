---
layout: default
title: Writing
description: Notes and articles on AI and automation projects.
permalink: /articles/
---

<header class="page-intro">
  <p class="eyebrow">Field notes</p>
  <h1>Writing</h1>
  <p>Concise explorations of the concepts, choices, and evidence behind the projects.</p>
</header>

{% if site.posts.size > 0 %}
<div class="project-list">
{% for post in site.posts %}
  <a class="project-card" href="{{ post.url | relative_url }}">
    <span class="card-kicker">Article</span>
    <h2>{{ post.title | escape }}</h2>
    <span class="card-cta">Read article</span>
  </a>
{% endfor %}
</div>
{% else %}
<div class="empty-state">
  <span class="empty-symbol" aria-hidden="true">✦</span>
  <h2>First note in progress.</h2>
  <p>The Agent Tool Use article is being written. Explore the project while the writing desk takes shape.</p>
  <a class="text-link" href="{{ '/projects/agent-tool-use/' | relative_url }}">Explore Agent Tool Use</a>
</div>
{% endif %}
