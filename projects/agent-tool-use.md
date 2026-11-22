---
layout: default
title: Agent Tool Use
description: A shipping experiment with local and MCP agent tools.
areas:
  - generative-ai
permalink: /projects/agent-tool-use/
---

<article class="project-detail">
  <header class="page-intro">
    <p class="eyebrow">Agent systems · experiment</p>
    <h1>Agent Tool Use</h1>
    <p>A small shipping scenario that makes the boundaries of agent tool use visible.</p>
  </header>

  <div class="detail-panel">
    <h2>What the agent does</h2>
    <p>The assistant calculates billable weight with a local tool, asks an MCP server for shipping options, and recommends a choice within a deadline and budget. A fictional booking requires explicit approval and server-side write permission.</p>
    <h2>What the experiment shows</h2>
    <p>The repository includes a reusable agent loop, client and server code, a study guide, and 28 automated checks. Fixed rates and process-local records keep the scenario reproducible; it does not connect to a real carrier.</p>
    <div class="link-row">
      <a class="button button-primary" href="https://github.com/piyumipat/agent-tool-use">Source code</a>
      <a class="button button-secondary" href="https://github.com/piyumipat/agent-tool-use/blob/main/docs/study-guide.md">Study guide</a>
    </div>
  </div>
</article>
