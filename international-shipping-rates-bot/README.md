# International Shipping Rates Bot

> Illustrative example. Simplified representation of work delivered in a professional capacity. Not the production system and not published with client or employer endorsement.

![Workflow diagram](Workflow.png)


## Problem

Quotes for international shipping were read by hand out of a spreadsheet with one tab per carrier and a separate country-to-zone map. Quotes were slow, and picking the wrong row or misreading a country name sent customers a price they then held the company to.

## Solution

A Telegram bot answers quote requests. On each message it reads the live price sheet in a single batch call, pairs that data with the incoming message, and resolves the destination country.

Country names arrive in Arabic or English, often misspelled, so a Code step folds letter variants, matches against an alias map, and falls back to edit-distance matching. With the country resolved, the step reads the zone for each carrier, applies that carrier's weight rules, compares the results and composes one answer that names the cheapest option, or says plainly when a carrier does not serve the destination.

The composed message is posted back through the Telegram API. If the sheet cannot be read, the bot answers from a cached snapshot instead of failing silently.

## Tech stack

- n8n: Telegram Trigger, HTTP Request, Merge, Code
- Telegram Bot API
- Google Sheets API v4 (batch read)
- JavaScript for the matching and pricing logic

## Architecture

```mermaid
flowchart LR
    A[Telegram user] -->|quote request| B(Telegram Trigger)
    B --> C[HTTP Request<br/>read live price sheet]
    C --> D[Merge<br/>sheet data + message]
    D --> E[Code<br/>normalise country name,<br/>match alias or edit distance,<br/>resolve zone and weight rule,<br/>compare carriers, compose reply]
    E --> F[HTTP Request<br/>send message]
    F --> A
```

## What I built

5 steps. The logic is input normalisation and matching, sheet parsing, comparison and message composition. Country names in Arabic and English both resolve, including typos, and the answer is a single readable message rather than a table. No rate cards, margins or carrier agreements are shown here.
