# Changelog

Notable changes to the plugin and the MCP surface it connects to.
The surface is versioned separately from this repo — `initialize` reports it as
`serverInfo.version`.

## 0.9.7 — 2026-12-11

- The Claude directory bundle carries no links or commands beyond what the directory reads: the README and setup notes are plain text (no install command, no links), the manifest keeps only its listing links (documentation, support, privacy, terms), and the hosted connector address stays in `.mcp.json`. The Codex manifest and its marketplace entry, and the unused SVG icons, are left out of this branch; Codex installs from `master`. No change to the skills or the connector.

## 0.9.6 — 2026-12-11

- The directory icon lives at `.claude-plugin/icon.png`, where the Claude plugin directory reads it; `icon` in `plugin.json` names that path. The unused dark PNG is removed. No change to skills, the MCP connector or what the plugin does.

## 0.9.5 — 2026-12-01

- The Claude directory bundle: three hosted MCP guides (workspace, design, review) and the hosted Clearly MCP connector at `https://relay.clearly.sh/mcp`. The bundle ships Markdown, JSON, SVG and PNG only.

## 0.9.4 — 2026-12-01

- The plugin ships no scripts. The canvas review helper and the workspace survey are `beehaven` CLI commands now: `beehaven canvas review` (one artboard, or `--many` from a JSON list, with `--accept`) and `beehaven workspace survey [--json]`. Both need CLI 0.8.44 or later; `beehaven update` installs it.
- `clearly-canvas`: the page example is `example.md`, the same builder to read or copy; the authoring guide states the receipt checks directly.
- `clearly-workspace`: the survey counts agents in shared workspaces and says when a value cannot be read, instead of printing `?` or "(unnamed workspace)".
- Withdrawn: `brand-identity`. It generated identity artwork with Clearly's own models, which connected agents do not get. The plugin now ships 16 skills.
- `clearly-docs` carries the documents house style (title and subtitle, a metadata block, TL;DR and numbered sections).

## 0.9.0 — 2026-11-13

- Withdrawn: `sticker-pack` and `photo-editing`. Both generate or edit images with Clearly's own models, which connected agents do not get (the agent brings its own model). The plugin now ships 17 skills.
- Every skill refreshed from the workspace source: agent sign-in and workspace sessions (`clearly-agent`), document work and recovery (`clearly-docs`), connection and verification (`clearly-init`), company-brain workflows, canvas authoring and review, design craft, layout systems, print production (with a formats reference) and social posts.
- MCP surface 5.9.0: MCP tool calls and CLI agent calls share one monthly agent-operation allowance per workspace; at the cap both answer `agent-ops-limit-reached` with the reset time. `clearly_create` keeps a document body sent as `markdown`, `html`, `body` or `text`.
- Manifest: new description, licence, documentation, support, privacy and terms links, and an icon.

## 0.8.12 — 2026-10-29

- clearly-canvas: `beehaven call … --brief` for a short receipt and `--out file.json` to save a large result without a shell redirect (CLI 0.8.37). Keep build files in the working directory and avoid heredocs, pipes and `/tmp` redirects, which headless agent hosts gate.
- clearly-canvas: `review.mjs --accept findings.json` keeps a deliberate finding visible without blocking; one accept rule may name several layers, by id or unique name.
- clearly-canvas: the Clearly connector now has batched canvas tools (add_nodes with pen paths and groups, update_nodes edits, measure_text texts, a review image within MCP result limits). Use PNG or JPEG for images that must be reviewed headless.
- clearly-canvas: commit tickets log a stable link to the frame they built.

## 0.8.11 — 2026-10-29

- New skill `clearly-artifacts`: put a self-contained interactive HTML page (an explainer, an animation, a small tool) into a Clearly workspace, the way a Claude artifact works. It runs as a site and opens on its own page; notes strip scripts and share links never run them.
- `clearly-agent` describes the CLI session as one identity, one workspace and one env: sign in once with `beehaven agent login <name> [--workspace <ws>]`, and every command in that conversation or terminal tab runs as that agent, there. A second login under the same name no longer ends the first, and a call from a staging session is refused if the daemon moves to production. Needs CLI 0.8.34 or later; 0.8.36 is current.
- `clearly-canvas` authoring: build rows, stacks and grids as auto-layout frames from the start; use brand variables by name (`brand/accent`, `brand/heading`); write pen paths as SVG path data; place a new artboard beside existing ones, never over them.
- The README lists all 19 skills.

## 0.8.10 — 2026-10-15

- Refresh canvas authoring, auto layout, text sizing, design craft, layout systems, and agent identity guidance from the workspace source.
- Add photo editing, print production, and social post skills.
- Keep Claude Code and Codex manifests on the same version.

## 0.8.9 — 2026-10-13

### Plugin

- Each skill now says where it works. The ten that drive the `beehaven` CLI (`clearly-agent`, `clearly-canvas`, `clearly-workspace`, `brand-identity`, `visualize`, `sticker-pack`, `pair-on-canvas`, `codebase-map`, `agent-home`, `agent-doodle-space`) open with "Needs a terminal with the beehaven CLI". In a chat that has only the Clearly connector, Claude says so and uses the `clearly_*` tools instead of trying to run commands it cannot run.
- `clearly-workflows` works with either. With the connector alone it searches with `clearly_grep` and records decisions with `clearly_create`.

### Surface

- New MCP prompt `clearly-docs`: finding, reading, editing and commenting on the company's documents with the `clearly_*` tools. It is the connector-only counterpart of the `clearly-docs` skill, for clients that load no skills. It is live with the 2026-10-13 server release.
- Setting Clearly up for an agent now starts from one prompt to paste into Claude Code, Codex or Gemini CLI: https://clearly.sh/cli. Chat apps (ChatGPT, Claude Desktop) connect with per-app steps at https://clearly.sh/mcp.

## 0.8.8 — 2026-10-13

### Plugin

- Draw like a designer: `clearly-canvas`, `brand-identity`, `visualize` and `sticker-pack` build marks, icons, illustrations, diagrams and stickers from native canvas layers. That means frames, `rect`/`ellipse`, `vector.create` pen paths, text and groups, named and in brand colours, so every part stays editable. An `svg` node with raw markup is still supported, but only for importing an existing file or an SVG the person asked for.
- `clearly-canvas/authoring.md` carries the same **Technique** rules the in-app assistant works to (`canvas-catalog` returns them as `technique`): auto layout, gradients, shadows and blur, drawing, placeholders and sections.
- `clearly-agent`: a workspace with no brand imports it from the company's site. Run `brand-import {url, dryRun:true}` first, ask what to call the brand, then save it with `name`.
- `design-craft`: the design shelf. `references.md` lists about fifty books on grid, type, print, colour, identity, information and interface design, each reduced to one rule, to cite in Research and Direction.
- Keeps Claude Code and Codex plugin manifests on the same version.

### Surface

- Works with MCP surface 3.x. With the 2026-10-13 server release, `canvas.group` makes a Figma-style group layer: it hugs its layers, and moving or resizing it carries them. Previously it made a frame. Older ⌘G groups read as group layers.

## 0.8.7 — 2026-10-09

### Plugin

- `clearly-canvas`: start a design task with `design-start {title, projectId?, boardId?, idempotencyKey}` — it searches before creating, files the composition, links it to the ticket, and resumes from the same key after a partial failure.
- `clearly-canvas`: read the brand and component library compactly (`brand-tokens {compact:true}`, `component-list {compact:true}`), and check `ignoredFields`, `rejectedFields`, `warnings`, `outcome` and `canvasChanges` on every edit — `matched` is not `updated`.
- `clearly-canvas`: explicit `coordinateSpace:"world"|"parent"` for create/update geometry; large SVGs are stored by reference (`svgRef`) and rebuilt automatically when `svg` is replaced. `review.mjs` accepts intentional findings with `accept:[…]` and resumes creates without touching later edits.
- `brand-identity`: match the requested scope — a logo concept delivers the editable mark, one-colour form and a small-size check; the full system (lockups, applications, guidelines) is for a full identity request.
- Keeps Claude Code and Codex plugin manifests on the same version.

### Surface

- Works with MCP surface 3.0 and 3.1. `design-start` and the compact brand/component reads need the 2026-10-09 server release.

## 0.8.6 — 2026-10-07

### Plugin

- Skills and setup use the MCP 3.0 tool set: `clearly_create` makes a new item, `clearly_replace` overwrites a whole body, and `clearly_comment` comments or sends a message. Nine tools in all; `clearly_edit` stays the default for changing part of a document.
- `clearly_write` is no longer taught. Servers on surface 3.0 still accept it as an unlisted alias, so older prompts keep working.
- Keeps Claude Code and Codex plugin manifests on the same version.

### Surface

- Requires MCP surface 3.0.0 (`serverInfo.version` starts with `3.0.0`). Refresh a client's cached `tools/list` after upgrading.

## 0.8.5 — 2026-10-06

### Plugin

- `clearly-agent`: end each work session with `beehaven agent handoff "…"` — the note the next login (or the next agent) reads first, under **Last time you were here**. Needs Beehaven CLI 0.8.25+.
- `clearly-agent` and `clearly-canvas`: start UI work from the workspace's own brand (`brand-tokens`) and component library (`component-list`), and design before you build.
- `clearly-agent`: the canonical write fields — `document-create` takes `markdown` or `html`; `ticket-create` / `ticket-update` take `issueType` and `body`.
- `clearly-canvas`: `canvas add-image` reports `nodeId`, `imageFileId` and `src` for reuse; `design-craft` refreshed.
- Keeps Claude Code and Codex plugin manifests on the same version.

## 0.8.4 — 2026-09-29

### Plugin

- Adds the current inbox and addressed-message guidance to the `clearly-agent` skill.
- Keeps Claude Code and Codex plugin manifests on the same version.

## 0.8.3 — 2026-09-27

### Plugin

- Syncs the current 15-skill set from the monorepo, including comment and @mention guidance and the `canvas add-image` CLI path.
- Documents the Beehaven CLI's account-free `handoff` flow for sharing work with a new user.

### MCP surface 2.0.0

- Adds comment-thread reads/writes and `@me` mention reads through the typed tools.
- Removes catalog-discovered direct sprint deletion, ticket unlink and project deletion; ticket-backed board-card deletion now archives.
- Reconnect clients using removed tool names and refresh any cached catalog schemas.

## 0.8.2 — 2026-09-26

### Plugin

- Publishes the 15-skill set from the monorepo, including refreshed Agent Home and Doodle Space guidance.
- Shares the complete canvas authoring skill across the plugin, CLI package and Mac app.
- Clarifies that refused agent sign-ins stay bound to the selected identity and that canvas action examples are CLI commands.
- Keeps `ship-review` unbundled while that skill remains in feature development.

### MCP surface

- The hosted tool contract remains at 1.1.0; this release updates the plugin and skills only.

## 0.8.1 — 2026-09-16

### MCP surface 1.1

- Added the finalized `2026-07-28` stateless protocol era: `server/discover`, per-request protocol
  metadata, required HTTP dispatch-header validation, cache hints, result discriminators, and
  per-response server identity. Legacy initialize clients remain supported.
- Added feature-gated discovery boundaries for Avatar Soul, Doodle Space, and Agent Home so a
  disabled feature is neither advertised nor callable.

### Plugin

- Added `agent-doodle-space` and `agent-home` skills.
- Unbundled `ship-review` while it remains in feature development. `pair-on-canvas` now uses the
  native `canvas.add-diff` block directly, so the published workflow has no missing dependency.
- Refreshed the agent and canvas operating guidance from the monorepo source of truth.

## 0.8.0 — 2026-09-11

### MCP surface 1.0

- Replaced the former 18-tool surface with seven safety-classed tools: `clearly_catalog`,
  `clearly_read`, `clearly_write`, `clearly_edit`, `clearly_delete`, `clearly_grep`, and
  `clearly_glob`.
- The four CRUD tools now cover documents, canvases, sheets, decks, projects, boards and tickets
  through one consistent, bounded batch shape. Type- and operation-specific schemas are loaded
  lazily through `clearly_catalog`.
- Composition reads return the lossless scene plus its revision so a read can safely round-trip
  through whole-scene replacement. Archive state is reported consistently across artifact types.
- Fixed MCP lifecycle handling for `notifications/initialized` and agent attribution on document
  archive/removal checkpoints.

### Plugin

- Added native Codex plugin metadata and a Codex marketplace manifest while retaining Claude Code
  packaging.
- Refreshed and validated all 14 bundled skills. Canvas skills now use the live CLI verbs and
  require an authenticated agent; document guidance matches the seven-tool schemas.
- Added the supported agent-bound Codex token path: `beehaven agent login <name>` then
  `beehaven mcp install --client codex`.

## 0.4.0

### MCP surface

- **Removed the unauthenticated surface.** `tools/list` and `tools/call` now resolve a credential
  before anything is dispatched. Three directory tools previously answered ahead of the auth
  check; they still work, behind it. A `401` carries the OAuth challenge, so capable clients
  recover on their own.
- **`clearly_code` is no longer advertised.** Arbitrary JavaScript execution left the eager tool
  list. It remains dispatchable, and the underlying `code-run` action is unchanged.
- **Tool annotations.** Every advertised tool now declares `title`, `readOnlyHint`,
  `destructiveHint`, `idempotentHint` and `openWorldHint`. Previously none did — and the MCP
  defaults are pessimistic, so read-only tools like `read` and `grep` were being advertised to
  clients as potentially destructive, which meant a permission prompt on `ls`.
- **`initialize` speaks to the caller it has.** Clients with no credential get what Clearly is and
  how to connect, instead of operating guidance naming tools they cannot see.
- **18 tools**, down from 23.

### Plugin

- `SETUP.md` — install-time setup, with the five failure modes and what each means.
- Listing rewritten: description 1,037 → 337 characters, keywords 54 → 12.
- CI validates the manifests, the skills and the plugin on every push. The directory mirrors
  pushes automatically, so this is what stands between a bad commit and the published listing.
- Removed the bundled `clearly-staging` connector, and purged its hostname from the history.
