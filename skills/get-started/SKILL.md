---
name: get-started
description: Start using Liitora from Claude. Use when someone wants to connect two business systems, automate moving orders, invoices or customers between them, or asks what Liitora is or how to begin with it.
---

# Get started with Liitora

Liitora runs automations (workflows) between business systems, such as a web shop, accounting and an ERP. Claude designs and tests a workflow through the Liitora tools; a person in the user's company approves it, and Liitora then runs it on its own.

## First time

1. The Liitora tools need a sign-in. If they ask for one, tell the user to sign in with their Liitora account when Claude opens the Liitora page (in Claude Code, through `/mcp`). They need a Liitora account: sign-up is at https://liitora.com.
2. Call `ping` to check the connection works.

## A new integration

Use the Liitora `design-integration` skill or prompt when it is available; it carries the full design conversation. In short:

- Say back what should move, from which system to which, and when.
- Settle who approves, who is told when a run fails, how records are matched, whether records are new or existing, what happens on cancellations, and which personal data moves.
- Show the design and build only after the user confirms it.

## A question or a failed run

No design is needed. Use `list_runs`, `get_run` and `get_incident` to answer, and cite the run.

## Learn more

- Connect Claude: https://liitora.com/docs/how-to/connect-claude-or-chatgpt/
- `search_docs` searches the Liitora guide.
