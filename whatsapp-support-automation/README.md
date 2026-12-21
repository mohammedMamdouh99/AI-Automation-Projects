# WhatsApp Support Automation

> Illustrative example. Simplified representation of work delivered in a professional capacity. Not the production system and not published with client or employer endorsement.

![Workflow diagram](Workflow.png)


## Problem

A logistics operation needed to tell receivers where their parcel was, and to let them change things themselves over WhatsApp: confirm delivery, move the date, cancel with a reason, complete an address, rate the courier. Doing that by hand does not scale, and several brands in the same group each ran their own number, their own message templates and their own backend.

## Solution

One workflow serves several brands and routes each webhook payload to the right brand by the phone number id it carries.

Inbound: verification webhooks answer the platform's challenge so a number can be registered. Per-brand system webhooks accept shipment events and send approved message templates. A shared message webhook receives everything the customer sends back, classifies it as text, quick reply, location or interactive form reply, and separates replies to a template from fresh messages. A routing switch then sends the item into the matching brand branch, so each brand keeps its own templates, wording and backend URL while sharing one canvas.

Outbound: template messages with parameters built from the shipment payload, interactive forms for structured input where a form is better than free text, a status callback to the backend after every customer decision, and a fallback reply for anything the flow does not accept.

## Tech stack

- n8n: Webhook, If, Switch, Set, Code, HTTP Request, Respond to Webhook, Execution Data, Sticky Note
- WhatsApp Cloud API (messages, templates, interactive messages)
- WhatsApp Flows for structured input
- REST/JSON over HTTP to the internal backend
- JavaScript in expressions for payload shaping

## Architecture

```mermaid
flowchart LR
    subgraph Inbound
      A[Platform verification] -->|hub.challenge| V[Verification webhook]
      S[Backend shipment events] --> W1[System webhook]
      U[Customer replies] --> W2[Message webhook]
    end
    W2 --> C[Classify message<br/>text / quick reply /<br/>location / form reply]
    C --> R{Route by<br/>phone number id}
    W1 --> R
    R --> B1[Brand branch A]
    R --> B2[Brand branch B]
    R --> B3[Brand branch C]
    B1 --> T[Send template<br/>or interactive form]
    B2 --> T
    B3 --> T
    T --> API[WhatsApp Cloud API]
    T --> CB[Status callback<br/>to backend]
```

## What I built

154 steps. The logic is payload classification, routing between tenants, template parameter assembly, form-reply parsing, and keeping the backend record in step with what the customer actually chose. Branches repeat per brand by design, which keeps each tenant readable and lets a brand be added or changed without touching the others.

## Demo

`demo-workflow.json` is a 12-node illustration of the same shape: verify the webhook, read the message, tag an intent, route it, compose a reply and send it back through the Cloud API.

It is built from scratch for demonstration. It uses dummy data and placeholder endpoints, and it is not taken from, and does not contain, any part of the production system.

To try it, import it into n8n, attach a WhatsApp Cloud API credential, and post a sample payload to the `demo-whatsapp` webhook path.
