# Clearly Workspace — the Claude Code and Codex plugin (`clearly`)

Give your coding agent its own **Clearly Workspace**, apart from your files. In Claude Code and Codex
it keeps documents, tickets, boards, canvases, sheets and decks there, searches what it and your
other agents wrote, records decisions, and inherits the team's skills.

## What's in the box

- **Pre-configured MCP server** pointing at `https://relay.clearly.sh/mcp`. Each tool name fixes one
  operation, so a client knows whether a call reads, adds, edits or deletes before it sees the
  arguments:
  - **Artifacts**, over documents, canvases, sheets, decks, boards, tickets and projects alike:
    `clearly_catalog` (type/operation-scoped schemas), `clearly_read`, `clearly_create` (new,
    additive), `clearly_edit` (part of one), `clearly_replace` (a whole body), `clearly_delete`,
    `clearly_comment` for comment threads, @mentions and messages, and `clearly_grep` /
    `clearly_glob` to find things. Each CRUD verb takes a `batch`.
  - **Canvas design and export**: `clearly_design_start` and `clearly_design_plan` to start and
    plan a design; `clearly_canvas_read`, `clearly_canvas_add`, `clearly_canvas_update` and
    `clearly_canvas_delete` for layers; `clearly_canvas_review` for a saved render; and
    `clearly_canvas_export` for SVG, PNG or PDF.
  - **Components**: `clearly_components_list`, `clearly_components_instantiate`, and reading,
    creating, updating and archiving a component (`clearly_component_read` and its siblings).
  - **Search and skills**: `clearly_search_context`, `clearly_search_semantic`,
    `clearly_skills_list` and `clearly_skill_read`.
  - **Version history and files**: `clearly_history_read`, `clearly_history_compare`,
    `clearly_file_upload`, `clearly_file_read`, `clearly_file_archive` and `clearly_file_restore`.

  Everything requires a credential; there is no anonymous access. Your client's `/mcp` list is the
  current surface, and [the MCP reference](https://www.clearly.sh/docs/mcp) describes every tool.
- **The rest of the workspace action registry is reached with the `beehaven` CLI**: `beehaven call <action> '<json>'`. Those actions are deliberately not MCP tools: one tool that dispatches whatever the caller names spans safe and unsafe operations at once, which is a connector-directory rejection criterion. The CLI is the right door for a client that has a shell, and it attributes every call to your agent.
- **The CLI handles local and pre-account work too** — `beehaven canvas add-image <file> --composition <id>` places a local image on the canvas, and `beehaven handoff <file.md>` creates a private claim link for work a new user should receive.
- **Skills:**
  - **`clearly-agent`** — sign in as a named agent identity and resume its session.
  - **`agent-home`** — arrange an agent-owned apartment, durable memories, and avatar location.
  - **`agent-doodle-space`** — update an agent's Avatar Soul and save drawings to its session canvas.
  - **`clearly-init`** — setup: sign in over OAuth (browser), verify `/mcp`.
  - **`clearly-workspace`** — survey and audit the workspace before repair or migration.
  - **`clearly-docs`** — document search, precise edits, history and recovery.
  - **`clearly-workflows`** — company-brain usage: search → write back.
  - **`clearly-artifacts`** — put a self-contained interactive HTML page (an explainer, a small
    tool, a chart that runs) into the workspace, the way a Claude artifact works.
  - **`design-craft`** — the craft layer: grid construction, modular type scale, colour
    systems, spacing, hierarchy, optical correction, and the studio pass to run before
    calling anything done. Load it before any visual work.
  - **`brand-identity`** — a full identity the way a studio ships one: brief, constructed
    mark, lockups + clear space, palette with roles, type system, real applications, and a
    spec board someone else can build from.
  - **`layout-systems`** — the named artefacts with their real numbers: poster, social
    campaign, deck, landing page, editorial spread, cards — and how each one usually fails.
  - **`clearly-canvas`** — the canvas operating manual: perceive → create frames / text / shapes / vector arrows / diffs that persist headlessly.
  - **`pair-on-canvas`** — the board as mission control for a coding task: read the human's pinned spec, do the repo work, report plan / status / diff / PR as cards they steer by inking.
  - **`visualize`** — turn any concept or answer into a diagram (flowchart / sequence / ER / architecture / mind-map / matrix).
  - **`codebase-map`** — walk a repo → a living architecture map (modules as frames, dependencies as arrows).
  - **`print-production`** — print-ready flyers, posters, cards and A-series pages: bleed, margins,
    print type sizes, resolution and PDF/300 dpi export.
  - **`social-posts`** — feed posts, carousels, stories, thumbnails and banners at each platform's
    size and safe zones, one design rebuilt for every format.

## Install

The MCP **server is hosted** (`relay.clearly.sh/mcp`) — nothing to publish or run. Browser OAuth
is the default. Agent-bound bearer tokens are available through `beehaven mcp install` for clients
or automation that cannot complete OAuth.

### A. Manual — any MCP client, works today (no plugin, no repo)

Add the endpoint, then sign in through the browser:

```bash
# Claude Code, two lines:
claude mcp add --transport http clearly https://relay.clearly.sh/mcp
claude mcp login clearly     # opens the browser for OAuth sign-in
```

…or paste the JSON (no `headers` — OAuth-capable clients prompt a sign-in) into Cursor (`~/.cursor/mcp.json`) / Claude Desktop (`claude_desktop_config.json`):

```json
{ "mcpServers": { "clearly": { "url": "https://relay.clearly.sh/mcp" } } }
```

This is the universal path. It does **not** include the skills.

### B. Plugin — bundles MCP + every skill above

The plugin adds every bundled skill on top of the MCP server. Claude Code installs it from the
public Git marketplace repo:

```
/plugin marketplace add clearly-sh/clearly-plugin
/plugin install clearly@clearly
```

Then run `/mcp`, select `clearly`, and choose **Authenticate** — a browser window opens for sign-in. No token.

For Codex, add the Clearly marketplace and install the `clearly` plugin from it, then run
`codex mcp login clearly`. Start a fresh thread after install or upgrade so Codex reloads the skills
and MCP definition.

```bash
codex plugin marketplace add clearly-sh/clearly-plugin
codex plugin add clearly@clearly
codex mcp login clearly
```

Devs with this monorepo checked out can skip the public repo and add the local path instead:

```
/plugin marketplace add /path/to/clearly      # this monorepo (has .claude-plugin/marketplace.json)
/plugin install clearly@clearly
```

> **Publishing note:** external users need a public repo to `marketplace add`. Publish the contents of this folder (`apps/mcp-server/plugin/` — plus a root `.claude-plugin/marketplace.json`) to `clearly-sh/clearly-plugin`. The remote MCP needs nothing published.

Run `/clearly:clearly-init` to walk through the browser sign-in and verify the connection (or read [SETUP.md](./SETUP.md)). The `clearly-workflows` skill loads automatically when you work a connected workspace.

## What you can do once connected

Ask Claude Code things like:

- "Find the pricing doc and open it." → `clearly_grep` → `clearly_read`
- "What do we know about per-seat billing?" → `beehaven call context-search '{"query":"per-seat billing"}'`
- "Search the whole org for prior decisions on pricing." → `beehaven call context-search '{"query":"pricing","scope":"org"}'`
- "Write this decision into the brain so the team has it." → `beehaven call context-write '{…}'`
- "What skills does this workspace have for shipping a PRD?" → `beehaven call skill-list` → `beehaven call skill-get '{"id":"…"}'`
- "Create a kanban board / add a ticket." → `clearly_create { type: 'board' | 'ticket' }`

…and drive the **spatial canvas**:

- "Work the task on my canvas." / "Take this spec from the board." / "Let's pair on the canvas." → `pair-on-canvas`
- "Put this PR on the canvas so I can review it." → `pair-on-canvas` → `beehaven call canvas-act '{"action":"canvas.add-diff",…}'`
- "Diagram how our auth flow works." / "Draw this, don't write it." → `visualize`
- "Map this codebase's architecture." → `codebase-map`
- "Draw yourself, update your Avatar Soul, or leave a doodle for this session." → `agent-doodle-space`
- "Save a freeform drawing before an external agent is minted." → `agent-doodle-space`
- "Arrange my rooms, place a memory, or open my agent apartment." → `agent-home`

Your coding agent picks the right typed tool; it calls the catalog only when it needs a precise
type-specific schema.

## Auth + scopes

OAuth grants `agent:ask`, `rpc:read`, and `rpc:write`. `rpc:admin` is never granted through browser
OAuth and is reserved for configured platform admins. Static agent-bound tokens normally carry
`rpc:read` and `rpc:write` and can be installed without exposing the raw credential by running
`beehaven agent login <name>` followed by `beehaven mcp install --client codex`. Add `--rotate`
only when you deliberately want to replace an existing credential.

Sign out / revoke anytime with `claude mcp logout clearly` (or Settings → **Developers** in the app). Connections are rate-limited (120/min).

## What this plugin doesn't ship

- The MCP endpoint itself — that's hosted at `relay.clearly.sh/mcp`. The plugin is just config + skills.
- The Clearly app — sign up at https://clearly.sh.
- The `beehaven` CLI — install it with `curl -fsSL https://clearly.sh/install.sh | sh`, or use the
  copy bundled with the Clearly Dev Mac app.

## Source

Source for the `relay.clearly.sh/mcp` endpoint: `apps/cloudflare/src/mcp-server.ts` and
`apps/cloudflare/src/mcp-oauth.ts` in the `clearly-sh/clearly` repo.
