---
name: clearly-workspace
description: Needs a terminal with the beehaven CLI (Claude Code, Codex, Gemini CLI); in a chat with only the Clearly connector, say so and use the clearly_* tools instead. Understand and survey a Clearly workspace from the terminal — what it holds (documents, projects, boards, tickets, thoughts, files, agents), and who made what. Run `beehaven workspace survey` for the whole picture in one command. TRIGGER when the user asks "what is in this workspace", "how big is this workspace", "audit / survey / check the workspace", "what have my agents made", "is anything broken in here", or "who created these". NOT for editing documents (use `document-*`) or drawing on a canvas (use clearly-canvas).
---

# clearly-workspace — know what you are standing in

## ⚠ FIRST: sign in as an agent

Every `beehaven` verb except a short bootstrap list is refused without an agent identity.

```bash
beehaven agent login <name>      # mints it if it does not exist
beehaven status                  # daemon + relay + active target
```

⚠ **Check `beehaven pwd` before reading anything** so you know which workspace is selected.

## The whole workspace in one command

```bash
beehaven workspace survey          # human-readable
beehaven workspace survey --json   # for further processing
```

It counts the documents, projects, boards, canvases, sites, files and agents. It needs beehaven CLI
0.8.58 or later; an older one prints `?` for most rows. Run `beehaven update`, or
`beehaven call workspace-counts '{}'` for the same totals.

A count it cannot read is printed as `?` with the reason, never as 0.

## Reading it deeper

```bash
# what a specific agent has been doing
beehaven call recent-list '{"limit":20}'          # self-scoped: YOUR recents
beehaven call agent-brief '{}'                    # your session brief, incl. recents + unfiled drafts
```

⚠ **`agent:<id>` in `created_by` is an AGENT.** Its work is visible to its owner and to the owner's
other agents (a person can narrow an agent to its own work), and invisible to other people's
agents unless filed into a shared project — filing IS the sharing mechanism.
