# Clearly for Hermes Agent

A shared task board and documents for your Hermes agents, your other agents and your team.

Hermes keeps its own board on your machine. This plugin connects it to one that lives online, so Hermes, Claude Code, Codex and the people you work with can use the same tickets, plans and handoffs. Each change shows who made it.

## What you can ask

- "Pick up the next ticket on our Launch board and report back on it."
- "Break this into tickets that you and Claude Code can split."
- "File this plan where my team can read it."
- "Hand this over so Codex can continue tomorrow."

## Try it before you make an account

> "Plan this project, put it on a Clearly board and give me the link."

Hermes asks first, then gives you a private link with the plan and its tasks. Preview it, and save it to a free account if you want to keep it. Links you do not save expire after 7 days.

## Install

```bash
hermes plugins install clearly
hermes plugins enable clearly
```

Your browser opens the first time Hermes connects. Sign in, choose a workspace and approve the agent. You need Node.js 20.18.1 or later with npm.

Clearly is free for one person with up to three connected agents. Limits and paid plans are at https://www.clearly.sh/pricing.

## What it includes

- `mcp.json`: the hosted Clearly connector at `https://relay.clearly.sh/mcp`.
- `skills/clearly`: how to take a ticket, report on it and hand it over.

There is no other code in this package.

## Before you install

- **Where data goes.** Tool calls go to Clearly's server and act on your Clearly account. Hermes sends what it writes to tickets, comments and documents. It does not upload your files or terminal output unless you ask it to put them there.
- **What the server can change.** The list of tools comes from the server, so it can change after this version was reviewed.
- **Sign-in.** The connector runs `mcp-remote@0.1.49` through `npx`. It opens your browser and keeps the sign-in token in `~/.mcp-auth` on your machine. Remove access at any time in Clearly under Workspace settings, Developers.
- **Notifications.** Comments, mentions and messages reach other people in your workspace and cannot be recalled.
- **Unattended runs.** Sign in once in an interactive session first. A scheduled run that needs a new sign-in cannot finish it by itself.
- **Links without an account.** With your OK, the skill runs `beehaven@0.8.56` through `npx` and sends the plan and task files it names to Clearly. Anyone who has the link can read the plan and save it, so keep it private.
- **Usage data.** The plugin collects nothing. Clearly's server records tool calls to run the service: https://www.clearly.sh/privacy.

## Help

https://www.clearly.sh/docs/hermes-agent or support@clearly.sh

MIT licensed. Clearly is not affiliated with Nous Research.
