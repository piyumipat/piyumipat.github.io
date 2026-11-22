---
layout: default
title: Home
permalink: /
---

<div class="hero-art">
  <img src="{{ '/assets/images/banner.png' | relative_url }}" alt="An engineer and a glowing digital companion at work in a purple-lit studio" width="2172" height="724" fetchpriority="high">
</div>

<section class="hero" aria-labelledby="hero-title">
  <div class="hero-copy">
    <p class="eyebrow"><span class="signal-dot" aria-hidden="true"></span> A digital atelier for AI &amp; automation</p>
    <h1 id="hero-title">Building AI for <em>real-world systems.</em></h1>
    <p class="hero-lede">I explore how AI can make systems more capable and useful, from data-driven models and machine learning to intelligent agents. My interests include industrial automation and robotics, with room for new applications as they emerge.</p>
    <div class="topic-overview" aria-labelledby="topics-title">
      <p class="eyebrow" id="topics-title">Areas of work</p>
      <ul class="topic-list">
        <li>Data analysis</li>
        <li>Data-driven system modelling</li>
        <li>Machine learning</li>
        <li>Deep learning</li>
        <li>Image processing</li>
        <li>Generative AI</li>
      </ul>
    </div>
    <div class="hero-actions">
      <a class="button button-primary" href="{{ '/projects/' | relative_url }}">Explore projects</a>
      <a class="button button-secondary" href="{{ '/articles/' | relative_url }}">Read the writing</a>
    </div>
  </div>
</section>

<section class="section-block" aria-labelledby="work-title">
  <div class="section-heading">
    <div>
      <p class="eyebrow">Selected work</p>
      <h2 id="work-title">Ideas, built and tested.</h2>
    </div>
    <a class="text-link" href="{{ '/projects/' | relative_url }}">All projects</a>
  </div>
  <a class="featured-card" href="{{ '/projects/agent-tool-use/' | relative_url }}">
    <div class="card-orbit" aria-hidden="true"><span class="orbit-core">✦</span></div>
    <div>
      <p class="card-kicker">Agent systems · experiment</p>
      <h3>Agent Tool Use</h3>
      <p>A shipping scenario for exploring local tools, MCP, authorization, and human approval in an agent workflow.</p>
      <span class="card-cta">View the project</span>
    </div>
  </a>
</section>

<section class="section-block closing" aria-labelledby="writing-title">
  <div>
    <p class="eyebrow">Field notes</p>
    <h2 id="writing-title">The thinking behind the work.</h2>
    <p>Short articles will unpack design choices, experiments, and lessons from the projects.</p>
  </div>
  <a class="button button-secondary" href="{{ '/articles/' | relative_url }}">Visit the writing desk</a>
</section>
