# Warehouse Attendance to Telegram

> Illustrative example. Simplified representation of work delivered in a professional capacity. Not the production system and not published with client or employer endorsement.

![Workflow diagram](Workflow.png)


## Problem

Warehouse attendance was recorded on paper and collected at the end of a shift. Supervisors had no live view of who was on site, and hours were added up by hand, so mistakes surfaced days later when the totals were needed.

## Solution

A webhook receives an attendance punch with an employee code, a name and a type: check-in or check-out. A Code step keeps the open check-in per employee in workflow static data, which avoids standing up a database for a small team.

On check-in it records the time and flags the case where a previous check-in was never closed. On check-out it reads the stored check-in, works out the difference in hours and minutes, clears the entry, and flags the case where there is nothing to close. Times are pinned to the site's timezone rather than the server's.

Two Telegram nodes push the same formatted message to two separate chats, and a Respond to Webhook node acknowledges the caller so the sending device is not left waiting.

## Tech stack

- n8n: Webhook, Code, Telegram, Respond to Webhook
- Telegram Bot API
- JavaScript with Luxon date handling

## Architecture

```mermaid
flowchart LR
    A[Check-in terminal] -->|POST punch| B(Webhook)
    B --> C[Code<br/>read or write static state,<br/>compute duration,<br/>flag inconsistent punches]
    C --> D[Telegram<br/>chat 1]
    C --> E[Telegram<br/>chat 2]
    D --> F[Respond to Webhook]
    E --> F
```

## What I built

5 steps. The logic is small-state handling around an open check-in, duration calculation across a timezone boundary, and message formatting for two audiences. Nothing about the site, the staff or the shift pattern is shown here.
