# Liitora plugin for Claude

Ask Claude to connect your business systems. Claude builds and tests the workflow in [Liitora](https://liitora.com), you or a colleague approve it, and Liitora runs it on its own. Orders, invoices and customers move between your web shop, accounting, ERP and any other system with an HTTPS API, without anyone copying them by hand.

This plugin adds the Liitora MCP server (`https://mcp.liitora.com/mcp`) and a short skill that helps Claude start. Claude never sees your passwords or API keys, and it can't approve a workflow.

## Getting started

Add the Liitora plugin from the Claude directory. The first time Claude uses a Liitora tool, it asks you to sign in with your Liitora account. You need a Liitora account: sign up at [liitora.com](https://liitora.com).

In Claude.ai you can also add Liitora as a connector: see [Connect Claude or ChatGPT](https://liitora.com/docs/how-to/connect-claude-or-chatgpt/).

## What's inside

- The Liitora MCP server, so Claude can build, test and look into workflows in your Liitora company.
- A short skill that tells Claude how to start with Liitora.

## What the Liitora tools can do

The plugin connects Claude to the Liitora MCP server. Claude works as you, in your own Liitora company, and every change it makes is in the company's audit log. Besides reading your workflows, runs, connections and the Liitora guide, the tools can do the following.

**Create and change**
- Create and change workflow drafts, steps, tests, your company's own actions, connections to other systems, addresses where other systems send data to Liitora, company variables, email and PDF templates, and lookup tables.
- Ask a person to enter a password or API key in Liitora. Claude never sees the value.
- Ask a person to take a workflow from the Liitora library into use.

**Send data to other systems**
- Run a workflow as a test, and test a connection. These calls reach the system the connection points to.
- Retry a failed run from a step, or replay items that were set aside. These run the approved workflow again, so it can send data to your business systems again, for example create an invoice or send an email.
- Activate a workflow, but only when an admin in your company has allowed Claude to do that. By default a person approves and activates every workflow, and Claude can't approve one.

**Delete or stop**
- Remove a step from a workflow draft.
- Delete a company variable, a template or a lookup table.
- Replace a variable or a template with a new value.
- Reset the saved state of a sync, so the next run compares against nothing and treats every record as new.
- Cancel a run that is in progress, or pause an active workflow.
- Switch a connection to another certificate.

**What the tools can't do**
- They can't make payments, read passwords or API keys, approve a workflow, or change who has access to your Liitora company.

## Support and privacy

- Help: [Liitora guide](https://liitora.com/docs/) and support@liitora.com
- Privacy policy: https://liitora.com/docs/trust/privacy-policy/

## Licence

The files in this repository are under the [MIT licence](LICENSE). The Liitora name and logo are trademarks of Lehmus Consulting Oy and are not covered by the licence.
