# Portfolio concept

## Core idea

An AI and automation portfolio about **finding useful applications for AI, building them, and explaining what the evidence shows**. The site presents breadth across data and machine learning while giving current generative and agentic AI work more prominence. Industrial systems and robotics are possible application areas, not boundaries for future work.

The intended readers are AI engineering hiring teams, technical collaborators, and people who want to inspect the work behind a claim.

## What belongs here

- **Projects** show a concrete problem, the approach, the author's contribution, results or observations, limitations, and a link to code or other evidence.
- **Articles** explore one worthwhile question or design decision at a time. They stay concise and connect back to the relevant project, experiment, or primary source.
- **Research** belongs beside implementation. Protocol comparisons and security investigations should state their methods and limits clearly.

Earlier data analysis, modeling, machine learning, deep learning, and image-processing projects can join as they are prepared for public presentation. Current work on agent tools, memory, skills, systems, protocols, and security forms a visible thread. Cloud AI work can be added when there is hands-on evidence to show. New areas, including robotics, should fit naturally if the work supports the same applied-AI story.

## Visitor experience

The top bar has a home icon and links to Projects, Articles, and GitHub. The homepage opens with a wide, shallow illustrated banner directly beneath it, showing the full image, then states the AI focus, names the areas already explored, highlights selected work, and points to the articles. The topic list can grow as completed work expands; it does not imply that every project has a published page. Project and article pages should be easy to scan and lead readers to the underlying materials. Only ready work should appear as a project; planned work should not look completed.

## Areas and listing filters

Give each project and article an `areas` list in its front matter. An item can belong to several areas. Use these shared values for the current topics: `data-analysis`, `data-driven-system-modelling`, `machine-learning`, `deep-learning`, `image-processing`, and `generative-ai`. Add a new value when completed work establishes a new area; the homepage topic labels and future filters should use the same vocabulary.

When the Projects and Articles lists contain enough published items to need filtering, add an **All** view and area filters to both pages. Make the project listing data-driven at that point; it is currently hand-written. Each page filters its own items by membership in `areas`, and offers only areas represented in that list. The filters should remain easy to use on mobile and with a keyboard. Until then, the topic list on the homepage shows breadth without empty filter controls.

## Visual direction

**Digital atelier** is the visual idea: a thoughtful, futuristic workspace where engineering and imagination meet. Use near-black indigo and midnight purple, with restrained violet, lavender, and cyan accents. Keep typography clear, layouts spacious, and panels subtle. The shared `avatar/` artwork guides the illustration style. The characters can appear in imagery without being named in visitor-facing copy. The site should feel professional and flexible enough for future AI application areas.

Technical article diagrams follow [the figure style guide](FIGURE_STYLE.md), including arrow direction, color, spacing, and accessible SVG descriptions.

## Editorial rules

Write plainly and briefly. Separate implemented behavior, observed results, documented facts, and future plans. Link to reproducible code and primary sources when making technical claims. Explain AI assistance and artwork authorship accurately where relevant. Avoid inflated claims and filler text.

## Current state

The local site has one Agent Tool Use project page and two articles prepared in `_posts/`: an introduction to AI agents and a general explanation of agent tool use. The tool-use article uses the shipping experiment as a supplementary example. Both articles use static SVG diagrams, with Mermaid source retained under `docs/diagrams/`. Each article has two distinct AI-assisted Lumi poses: greeting and thinking in the first, reaching and cautious in the tool-use article. The opening cutout in each article shares a header row with the title; the second appears later in the article. Their reusable sources are in `avatar/assets/cutouts/lumi/`, with website copies in `assets/images/cutouts/lumi/`. The articles use site-root image paths so their diagrams resolve at the published URLs. Other portfolio strands remain to be prepared. This document describes the local source state, not a claim that the site has been published.
