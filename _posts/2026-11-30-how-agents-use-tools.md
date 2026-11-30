---
layout: article
title: How agents use tools
description: Understanding agent capabilities, function calling, tool execution and the Model Context Protocol (MCP).
areas:
  - generative-ai
permalink: /articles/agent-tool-use/
lumi_accent: /assets/images/cutouts/lumi/lumi-reaching.png
---

In [the previous article](/articles/what-is-an-ai-agent.html), we explored how agents perceive their environment, make decisions and take actions.

Whether an agent is a physical robot or a software-based system, it needs mechanisms to interact with its environment.

A robot may use software functions to read sensor data or control motors. A software agent may use functions to query databases, perform calculations or interact with external services.

The underlying concept is the same: **an agent has a set of available capabilities and a decision-making mechanism that determines when and how to use them.**

In modern LLM-based agents, these capabilities are commonly exposed as **tools**.

What makes tool use in LLM-based agents interesting is not necessarily the functions themselves, but how a language model can understand, select and combine them to accomplish a goal.

## What is a tool?

A tool is an executable capability made available to an agent through a defined interface.

Consider a mobile robot with the following functions:

```python
get_distance()
get_position()
move_forward(speed)
turn(angle)
stop()
```

These functions provide software interfaces to the robot's physical capabilities. Behind them may be sensors, actuators, device drivers and control algorithms.

Similarly, a software-based agent might have access to functions such as:

```python
search_documents(query)
calculate_weight(dimensions)
get_shipping_rates(weight)
create_shipment(details)
```

Although these two agents operate in different environments, the underlying concept is similar. Both have access to executable operations that allow them to obtain information or perform actions.

A tool does not need to contain artificial intelligence. It can be an ordinary Python function, an API integration or an interface to a physical device.

## What changes with LLMs?

Consider a simple rule-based robot that avoids obstacles.

Its decision-making logic might look like this:

```python
while True:
    distance = get_distance()

    if distance < 0.5:
        stop()
        turn(90)
    else:
        move_forward(0.2)
```

The developer explicitly defines the conditions under which each function is called.

More advanced classical agents can also select actions dynamically using planning algorithms, optimisation or reinforcement learning.

An LLM introduces another approach to decision-making. Instead of explicitly programming every decision path, we can describe the available capabilities to the model and allow it to select an appropriate operation based on the goal and current observations.

![Conventional and LLM-based decision mechanisms can select the same available functions and use environmental feedback.](/assets/images/articles/tool-decision-paths.svg)

| Aspect | Classical agent | LLM-based agent |
| --- | --- |
| Decision-making | Rules, planning algorithms or learned policies | Language-model-assisted decisions |
| Goal representation | Programmed objectives, states or rewards | Can include natural-language instructions |
| Capability selection | Based on the implemented decision mechanism | Based on context and tool descriptions |
| Execution | Software functions and systems | Software functions and systems |
| Feedback | Observations and execution results | Observations and execution results |

The executable capabilities can remain the same. What changes is the mechanism used to understand the task and select actions.

This does not mean that LLMs should replace conventional control algorithms. For example, a robot could use an LLM for high-level task planning while relying on deterministic controllers for real-time motion and safety-critical operations.

## Why give an LLM tools?

A standalone language model primarily works with knowledge acquired during training and information provided in its current context.

It does not inherently have access to live databases, external software or physical devices.

Tools extend these capabilities in three main ways.

| Capability | Purpose | Examples |
| --- | --- | --- |
| **Retrieve** | Obtain information from the environment. | Search the web, read documents, query sensors. |
| **Compute** | Perform operations using specialised software. | Calculations, simulations, Python execution. |
| **Act** | Interact with or change the environment. | Send emails, update databases, control devices. |

These categories can overlap. For example, a database tool might support both retrieving and updating information.

In terms of classical agent architecture, tools provide interfaces for perception, computation and action.

## How does an LLM know about its tools?

In conventional programming, the developer knows which functions are available and writes code to call them.

An LLM, however, needs information about the capabilities available to it.

A tool integration typically involves the following elements:

| Element | Purpose |
| --- | --- |
| **Name** | Identifies the tool. |
| **Description** | Explains what the tool does and when it should be used. |
| **Input schema** | Defines the expected arguments and their types. |
| **Implementation** | Performs the actual operation. |
| **Result** | Provides the outcome of the operation. |

Consider a simple Python function that calculates the volumetric weight of a parcel.

```python
def calculate_volumetric_weight(length, width, height):
    return length * width * height / 5000
```

The dimensions are measured in centimetres, and the result is expressed in kilograms. The divisor of 5000 represents an example shipping convention.

This is an ordinary Python function. To make it available to an LLM, the application can provide a tool definition describing its purpose and expected inputs.

A simplified tool definition might look like this:

```json
{
  "name": "calculate_volumetric_weight",
  "description": "Calculate parcel volumetric weight in kg using dimensions in cm.",
  "parameters": {
    "type": "object",
    "properties": {
      "length": {"type": "number"},
      "width": {"type": "number"},
      "height": {"type": "number"}
    },
    "required": ["length", "width", "height"]
  }
}
```

The model does not necessarily receive the actual Python implementation. It receives a description of the capability and how to request its use.

This separation allows developers to change the underlying implementation without necessarily changing how the model interacts with the tool.

## Function calling: From decision to execution

Suppose a user asks:

*What is the volumetric weight of a parcel measuring 40 × 30 × 20 cm?*

The application sends the request to the model along with the available tool definitions.

The model identifies a relevant tool and generates a structured request:

```json
{
  "name": "calculate_volumetric_weight",
  "arguments": {
    "length": 40,
    "width": 30,
    "height": 20
  }
}
```

This mechanism is commonly referred to as **function calling** or **tool calling**.

Despite its name, function calling does not mean that the model itself executes the Python function.

For this client-executed tool, the application receives the request, validates the arguments and executes the corresponding function.

The result is then returned to the model.

```json
{
  "volumetric_weight": 4.8,
  "unit": "kg"
}
```

Using this result, the model can generate a response to the user.

![The application receives a tool call request from the LLM, validates and executes it, then returns the result.](/assets/images/articles/function-calling-sequence.svg)

The model is responsible for proposing the operation, while the application or hosting platform is responsible for controlling its execution.

The exact format of tool definitions and requests varies between model providers.

## Tools within the agent loop

A single tool call does not necessarily make an application an agent.

Agents become more flexible when they can select and combine multiple tools based on the progress of a task.

The [ReAct paper](https://arxiv.org/abs/2210.03629) explored an approach that combines language-model reasoning with actions and observations.

Tools provide a mechanism for performing those actions. Their results become observations that can influence the agent's next decision.

![An agent validates and executes a needed tool, observes its result, and continues its decision loop.](/assets/images/articles/tool-execution-loop.svg)

Consider a shipping assistant that needs to find a suitable delivery option.

The agent might first calculate the parcel's billable weight, retrieve available shipping rates, compare delivery times and recommend an option.

If the shipping-rate tool fails, the agent might retry within an allowed limit or report the failure. If essential information is missing, it might ask the user for clarification.

The sequence of operations can be determined dynamically rather than being fully defined in advance.

The surrounding application manages the execution loop and determines when it must stop.

## Where do tools come from?

A tool is an abstraction over an executable capability. Its underlying implementation can take several forms.

### Local functions

The simplest approach is to expose functions implemented directly within the agent application.

For example, a Python function can calculate parcel weight, process data or read a local file.

![An agent application calls a local Python function and receives its result.](/assets/images/articles/local-tool.svg)

Local tools are useful when the required functionality already exists within the application or can be implemented without external services.

### External APIs

A tool can also act as a wrapper around an external API.

For example, a shipping-rate tool might communicate with a delivery company's API to retrieve current prices.

![An agent application calls a tool function that communicates with an external API.](/assets/images/articles/api-tool.svg)

The model does not need to know the API's endpoint, authentication mechanism or internal implementation.

These details are handled by the tool implementation.

### Platform-provided tools

Some AI platforms provide built-in capabilities such as web search, file search and code execution.

Depending on the tool, execution may be managed by the platform rather than the developer's application.

This can reduce the amount of infrastructure required to develop an agent.

### Model Context Protocol (MCP)

As the number of tools and AI applications grows, integrating each external capability separately can become difficult to maintain.

The **[Model Context Protocol (MCP)](https://www.anthropic.com/news/model-context-protocol)**, introduced by Anthropic in 2024, provides an open protocol for connecting AI applications with external capabilities and contextual information.

An [MCP server can expose tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) through a standardised interface. An MCP client within an AI application can connect to the server, discover available tools and request their execution.

![An agent application uses an MCP client and server to access shipping tools.](/assets/images/articles/mcp-tool-access.svg)

The tools exposed by an MCP server may themselves be ordinary functions, API wrappers or interfaces to other systems.

The advantage is that the same MCP server can be reused by different compatible AI applications without requiring a completely new integration for each application.

MCP also supports other capabilities, including resources and prompts, but here we focus on tools.

## How do these technologies fit together?

Function calling, APIs and MCP are sometimes discussed as though they are competing technologies. However, they address different parts of the architecture.

| Technology | Responsibility |
| --- | --- |
| **Function calling** | Allows a model to request a named operation with structured arguments. |
| **API** | Provides an interface for communication between software systems. |
| **MCP** | Standardises how AI applications discover and access external capabilities. |
| **Agent framework** | Helps manage model calls, tools, execution loops and other agent components. |

An agent can use all of these technologies together.

For example, a model can use function calling to request shipping rates. The agent application can forward that request through an MCP client to an MCP server. The server can then execute a function that communicates with a shipping provider's API.

![Function calling, MCP, a tool implementation, and an external API form distinct layers.](/assets/images/articles/tool-technology-stack.svg)

Each layer has a different responsibility.

Not every agent requires all these layers. A local function may be entirely sufficient for a simple application.

## A practical example: A shipping assistant

To explore these concepts, I developed an experimental Python project called [Agent Tool Use](https://github.com/piyumipat/agent-tool-use).

The project implements a fictional shipping assistant that combines local functions with tools exposed through an MCP server.

The assistant has access to three main capabilities:

| Tool | Implementation | Purpose |
| --- | --- | --- |
| Calculate billable weight | Local Python function | Calculate the weight used for shipping charges. |
| Retrieve shipping options | MCP tool | Retrieve fictional shipping rates and delivery times. |
| Create shipment | MCP tool | Create a fictional shipment when authorised. |

Consider the following request:

*Find a shipping option for a parcel measuring 40 × 30 × 20 cm and weighing 3 kg. It should arrive within three days and cost no more than €12.*

The agent needs to:

1. Identify the parcel dimensions and shipping requirements.
2. Calculate the billable weight using the local tool.
3. Retrieve shipping options through the MCP server.
4. Evaluate the available options against the user's requirements.
5. Recommend a suitable option.

If the user wants to proceed with a booking, the agent can request the execution of the shipment creation tool.

However, creating a shipment requires client-side approval and server-side write permission.

![The shipping agent can calculate weight locally or access rates and booking through an MCP server.](/assets/images/articles/shipping-agent-tools.svg)

The project demonstrates how different types of tools can be combined within a single agent architecture.

It also explores the separation between selecting an action, approving that action and executing it.

## Tool execution and safety

Giving an agent additional tools increases its capabilities, but it also increases the potential consequences of incorrect decisions.

A calculation tool, for example, has different risks from a tool that can modify a database or control a physical device.

Several potential problems need to be considered.

| Risk | Example | Possible control |
| --- | --- | --- |
| Invalid arguments | Negative parcel dimensions. | Validate inputs before execution. |
| Excessive permissions | Booking access for a recommendation-only task. | Grant only necessary permissions. |
| Prompt injection | Retrieved content attempts to instruct the agent to execute an unrelated action. | Treat tool results as untrusted data and enforce action boundaries. |
| Duplicate execution | Retrying a booking request creates two shipments. | Use duplicate-request protection and controlled retries. |
| Unintended actions | The agent requests a booking the user did not approve. | Require approval for the exact proposed action. |
| Uncontrolled execution | The agent repeatedly calls an unsuccessful tool. | Enforce execution limits and stopping conditions. |

![Lumi pausing to check an action.](/assets/images/cutouts/lumi/lumi-cautious.png)

The model should not be treated as the authority that determines whether an operation is permitted.

Authorization, input validation and safety checks should be implemented in the application and the systems responsible for executing the actions.

For consequential operations, human approval may also be necessary.

These controls do not eliminate every possible failure, but they help establish clear boundaries within which an agent can operate.

## Key takeaway

Tools are executable capabilities that allow agents to obtain information, perform computations and interact with their environment.

The underlying functions are often conventional software. What LLMs introduce is another mechanism for interpreting goals, selecting capabilities and combining them into sequences of actions.

In a modern LLM-based agent:

- The **model** helps decide what needs to be done.
- The **tools** provide the capabilities to do it.
- The **application** controls whether and how those capabilities are executed.
- The **environment** provides feedback that informs subsequent decisions.

The fundamental agent–environment interaction remains the same. What continues to evolve is how agents make decisions and how their capabilities are integrated.

---

*Next in this series: Context and memory — how agents retain and use information.*

### Sources and further reading

- [UC Berkeley — Agents and environments](https://inst.eecs.berkeley.edu/~cs188/textbook/search/agents.html)
- [Yao et al. (2022) — ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [OpenAI — Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- [Anthropic — Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Anthropic — Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
- [Model Context Protocol — Tools specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [OWASP — Excessive agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)
- [OWASP — Prompt injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/)
- [Agent Tool Use — Experimental Python project](https://github.com/piyumipat/agent-tool-use)
