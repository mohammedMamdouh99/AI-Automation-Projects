# AI Support Reply Suggestions

> Illustrative example. Simplified representation of work delivered in a professional capacity. Not the production system and not published with client or employer endorsement.

![Workflow diagram](Workflow.png)


## Problem

Support agents answering shipment enquiries wrote every reply from scratch, so replies were slow and the tone drifted between agents. Drafts sometimes contradicted what the tracking system actually said, which meant each one had to be checked by hand before it went out.

## Solution

A webhook receives a conversation and the requesting agent's context. The thread is trimmed to the most recent messages and flattened into one labelled transcript, and the flow stops early when the last message is the agent's own, so the model never answers itself.

The transcript goes to an LLM agent with a system prompt that fixes the persona, the tone rules and the escalation rules, and that limits the model to facts returned by its tools. Three HTTP tool nodes expose lookup endpoints, each authenticated with the caller's own token taken from the incoming payload rather than stored in the workflow.

The model's JSON answer is parsed and returned to the caller as two variants, one warm and one formal.

## Tech stack

- n8n: Webhook, Code, LangChain AI Agent, HTTP Request tool, Respond to Webhook
- OpenAI chat model through the n8n LangChain integration
- REST/JSON over HTTP for the lookup endpoints
- JavaScript for the two Code steps

## Architecture

```mermaid
flowchart LR
    A[Support platform] -->|POST thread + agent token| B(Webhook)
    B --> C[Code<br/>trim thread, label speakers,<br/>stop when the agent spoke last]
    C --> D[AI Agent<br/>system prompt + tools]
    D -->|tool call| E[Shipment lookup]
    D -->|tool call| F[Branch lookup]
    D -->|tool call| G[Mission lookup]
    E --> D
    F --> D
    G --> D
    D --> H[Code<br/>strip fences, parse JSON,<br/>split into two variants]
    H --> I[Respond to Webhook]
```

## What I built

10 steps. The logic is message normalisation, prompt and tool design, and output parsing: turning a raw thread into a clean transcript, keeping the model inside the facts its tools actually returned, and returning structured output instead of prose. Tone and escalation behaviour live in the system prompt rather than in code.
