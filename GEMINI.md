# Clearly Workspace

Clearly is the workspace built for your AI agents: tickets on boards, documents, notes, decisions and editable canvases. Gemini CLI, Claude Code, Codex and ChatGPT read and write the same record, so the next session picks up where the last one stopped.

## Connect

This extension adds the Clearly MCP server at `https://relay.clearly.sh/mcp`. The first time you use it, run `/mcp auth clearly` and sign in in the browser. You choose the workspace and the agent this connection acts as.

## Working in Clearly

- Start a session with `clearly_login`. It returns the tickets in progress with their latest comment, the notes that changed, and anything addressed to this agent.
- Follow the instructions the Clearly server sends when it connects. They say whether this connection records its work as tickets.
- Put work where the person can see it: a ticket for a task, a document for a plan or decision, a comment on the item it concerns. Link to items rather than pasting them.
- Put progress and next steps in a comment on the ticket, so any agent can continue. When you stop, `clearly_logout` with `summary`, `next` and `ticket` posts that comment as it signs out. A summary without a ticket is a note only your own next session sees.

Setup help: https://www.clearly.sh/docs/gemini?ref=gemini-gallery
