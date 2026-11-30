---
layout: article
title: What is an AI agent?
description: From classical autonomous agents to modern LLM-powered systems.
areas:
  - generative-ai
permalink: /articles/what-is-an-ai-agent.html
lumi_accent: /assets/images/cutouts/lumi/lumi-greeting.png
---

AI agents have become a popular topic with the rise of large language models (LLMs). However, the concept of an agent is much older than generative AI.

To understand modern AI agents, it helps to first understand what an agent is and how the concept has evolved over time.

## What is an agent?

An **agent** is an entity that perceives its environment and takes actions within it.

Consider a simple thermostat. It measures the room temperature and decides whether to turn the heating on or off. It continuously interacts with its environment to maintain a desired temperature.

The basic elements of an agent are:

- **Environment:** The world in which the agent operates.
- **Perception:** How the agent receives information about its environment.
- **Decision-making:** How the agent determines what action to take.
- **Action:** How the agent interacts with its environment.

![An agent receives information from its environment and acts on it.](/assets/images/articles/agent-environment.svg)

An agent can operate autonomously without requiring a human to decide every action. However, autonomy does not necessarily imply intelligence.

A thermostat can operate using a simple predefined rule. It does not need artificial intelligence.

The interesting question is: how does an agent decide what to do?

## From simple agents to intelligent agents

One of the conceptual foundations of autonomous systems is feedback. In 1948, [Norbert Wiener's work on cybernetics](https://mitpress.mit.edu/9780262537841/cybernetics-or-control-and-communication-in-the-animal-and-the-machine/) explored how machines and living organisms use feedback to regulate their behaviour.

As artificial intelligence developed, researchers explored ways to move beyond simple rule-based responses.

Instead of only reacting to predefined conditions, agents could reason about their environment, evaluate possible actions, plan ahead or learn from experience.

An **AI agent** selects actions toward a goal using methods such as planning, learned policies or language models.

Several approaches emerged:

| Approach | How the agent decides |
| --- | --- |
| Rule-based | Follows predefined conditions and rules. |
| Reactive | Responds directly to changes in its environment. |
| Deliberative | Uses reasoning and planning to select actions. |
| Learning-based | Improves its behaviour through experience. |
| Hybrid | Combines multiple decision-making approaches. |

These approaches are not mutually exclusive. An agent can, for example, use predefined rules while also learning from experience.

By the 1990s, intelligent agents had become an established research topic in artificial intelligence and computer science.

In their influential [1995 paper](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95/subsubsectionstar3_1_1_1.html), Wooldridge and Jennings described important properties associated with intelligent agents:

- **Autonomy:** Operating without constant human intervention.
- **Reactivity:** Responding to changes in the environment.
- **Proactiveness:** Taking initiative to achieve goals.
- **Social ability:** Interacting with other agents.

These properties remain relevant when discussing AI agents today.

## What if multiple agents work together?

An agent does not necessarily operate alone.

A **multi-agent system (MAS)** consists of multiple interacting agents operating within a shared system or environment.

Consider a manufacturing factory:

- Machine agents manage individual production machines.
- Transport agents manage the movement of materials.
- Scheduling agents coordinate production orders.

Each agent has its own responsibilities and decision-making capabilities. Through communication and coordination, they can work toward broader production objectives.

![Scheduling, machine, and transport agents communicate with one another.](/assets/images/articles/multi-agent.svg)

Agents in a multi-agent system may cooperate, negotiate or compete, depending on their objectives.

Multi-agent systems have been [studied for decades](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/jaamas98.pdf) in areas such as robotics, logistics, manufacturing and distributed computing.

The concept is also relevant to modern AI systems, where multiple LLM-based agents may collaborate on a complex task.

## What changed with large language models?

Traditional intelligent agents often rely on specialised reasoning algorithms, explicitly defined knowledge, planning mechanisms or learned policies.

Large language models introduced another way of implementing decision-making.

An LLM can interpret instructions expressed in natural language, consider contextual information and suggest actions without requiring every possible decision path to be explicitly programmed.

However, an LLM alone does not automatically constitute an agent.

To operate as an agent, it can be integrated into a software system that allows its decisions to lead to actions and provides feedback about their results.

An important milestone was the [2022 ReAct paper](https://arxiv.org/abs/2210.03629), which explored combining language-model reasoning with actions and observations.

The fundamental idea of an agent remained familiar. What changed was how the agent could interpret information and select its next action.

## The modern agent loop

At the centre of many LLM-based agents is a repeated cycle of deciding, acting and observing.

![Goal, decision, action, and observation repeat until the agent finishes.](/assets/images/articles/agent-loop.svg)

For example, consider an AI agent responsible for investigating a machine fault.

The agent might:

1. Read the reported fault.
2. Retrieve relevant machine data.
3. Consult technical documentation.
4. Identify possible causes.
5. Request additional information if necessary.
6. Recommend a solution.

The sequence does not necessarily need to be defined in advance. The agent can select its next step based on the information it receives.

The loop continues until the task is complete or a stopping condition is reached.

## Anatomy of a modern AI agent

A modern LLM-based agent typically consists of more than just a language model.

| Component | Purpose |
| --- | --- |
| **LLM** | Interprets information and helps select actions. |
| **Control loop** | Coordinates decisions, execution and feedback. |
| **Tools** | Provide access to external information and actions. |
| **Context** | Provides the information needed for the current decision. |
| **Memory** | Stores and retrieves useful information over time. |
| **Skills** | Provide reusable task-specific instructions and resources. |
| **Guardrails** | Define boundaries and help manage risks. |

Tools allow an agent to interact with its environment. Skills provide guidance on how to perform particular tasks. Memory allows useful information to be carried forward.

Not every agent needs all these components. The architecture depends on the task it is designed to perform.

The surrounding software also determines which actions are permitted, when human approval is required and when the execution should stop.

## What has changed, and what has stayed the same?

The fundamental concept of an agent has not changed significantly.

An agent still perceives its environment, selects actions and interacts with that environment.

What has evolved is the way agents make decisions, learn, communicate and access external capabilities.

Modern LLM-based agents bring together these established concepts with natural-language understanding, flexible action selection and access to software tools.

In other words, LLMs did not invent agents. They introduced a new way to build them.

---

*Next in this series: [How do agents use tools?](/articles/agent-tool-use/)*

![Lumi floating in a thoughtful pose.](/assets/images/cutouts/lumi/lumi-thinking.png)

### Sources and further reading

- [Norbert Wiener (1948) — Cybernetics](https://mitpress.mit.edu/9780262537841/cybernetics-or-control-and-communication-in-the-animal-and-the-machine/)
- [Wooldridge and Jennings (1995) — Intelligent Agents: Theory and Practice](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95/ker95-html.html)
- [Jennings et al. (1998) — A Roadmap of Agent Research and Development](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/jaamas98.pdf)
- [Yao et al. (2022) — ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Anthropic (2024) — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- [Anthropic — Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
