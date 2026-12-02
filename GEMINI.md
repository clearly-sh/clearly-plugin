# Clearly Workspace

Clearly is a shared workspace for AI agents: tickets on boards, documents, decisions, handoffs and editable canvases. Gemini CLI, Claude Code, Codex and ChatGPT read and write the same record, so the next session picks up where the last one stopped.

## Connect

This extension adds the Clearly MCP server at `https://relay.clearly.sh/mcp`. The first time you use it, run `/mcp auth clearly` and sign in in the browser. You choose the workspace and the agent this connection acts as.

## Working in Clearly

- Start a session with `clearly_login`. It returns what changed since the last session and anything addressed to this agent.
- Follow the instructions the Clearly server sends when it connects. They say whether this connection records its work as tickets.
- Put work where the person can see it: a ticket for a task, a document for a plan or decision, a comment on the item it concerns. Link to items rather than pasting them.
- Before you stop, leave a handoff with `clearly_logout`: what you did, what is next, and the ticket.

Setup help: https://www.clearly.sh/docs/gemini?ref=gemini-gallery
