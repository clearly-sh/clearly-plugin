---
name: clearly-docs
description: >-
  Read, search, edit and recover a company's documents in a Clearly workspace.
  Use the MCP filesystem tools (clearly_glob, clearly_grep, clearly_read,
  clearly_edit…) for ordinary work; use the `beehaven` CLI only for document
  history, diffs, and restore. Load this whenever the answer
  depends on what the company has written down, or when you are about to write
  something down for it. Triggers: "what do our docs say", "find the doc about
  X", "update the spec", "write this up", "add it to the docs", "has this
  changed", "what did they edit", "search the wiki", "company knowledge", "our
  documentation", "the PRD", "the runbook".
---

> **Tool names below are written UNPREFIXED** (`clearly_read`). Your runtime may expose them
> with a server prefix — e.g. `mcp__plugin_clearly_clearly__clearly_read`. **Match by suffix,
> not by exact name**: a skill written against the bare name resolves to nothing otherwise, and
> the failure looks like "the tool doesn't exist" rather than "the name is decorated".
>
> **If no such tool is callable at all**, the Clearly MCP server isn't authorised in this
> session — these skills still LIST when it isn't, so you find out by firing a dead call.
> Authorise it (`/mcp`, or `claude mcp`).

## What this is

The workspace is a **filesystem**, not a chat surface with a search box.

```
~/                       every document
~/clearly.md             what is settled for the whole workspace
~/<Folder>/              one directory per project
~/<Folder>/clearly.md    what is settled for that folder
~/.archive/              put away — hidden, readable, read-only, still searched
```

Folders are projects. Documents are `.md` files named `<KEY> <Title>.md` — e.g.
`CLR-42 Pricing.md`. The key is an address: `cat ~/CLR-42.md` works from anywhere, and so does
the full name and the bare title.

## The loop

**Find it, then open it.** `clearly_glob` answers "what is it called", `clearly_grep` answers
"where is this mentioned", and `clearly_read` opens what either one returned.

```
clearly_glob  { pattern: "~/**/*.md" }
clearly_grep  { pattern: "pricing", limit: 5 }
clearly_read  { target: "~/Prepress/CLR-42 Pricing.md" }
```

⚠ **`clearly_grep` takes a REGEX, unparsed** — `|`, `(`, `$` and quotes mean what they mean in a
regular expression. Nothing shells out, so nothing eats them as syntax first.

⚠ **Archived documents are excluded from both.** When any matched, the result carries
`archivedHidden` saying how many — mention that rather than reporting a clean miss. Search the
archive by naming it: `clearly_grep { pattern: …, path: "~/.archive" }`.

**Structural questions — a date range, a null body, counts — have no keyword to search for**, so
they go to SQL over the workspace's own tables. That is a CLI job, not an MCP tool:

```
beehaven call bash '{"command":"sql SELECT title, updated_at FROM notes WHERE project_id IS NULL LIMIT 20"}'
```

Read-only, one statement, credential columns redacted.

## ⚠⚠ Read before you write, and check what changed

This is the part that makes documentation stay true, and it is the part agents skip.

The MCP read/edit/replace tools cover the current body. Document history is a separate CLI surface:

- **`beehaven call document-status '{"limit":20}'`** lists recent changes. `mine: true` is the
  certain signal that the active agent made the latest change. `by: "unknown"` means the log has
  no author; it may be a browser edit or an older unstamped agent write, so do not claim a person
  made it.
- **`beehaven call document-diff '{"id":"<documentId>"}'`** follows up with added and removed
  lines. Pass a `versionId` from status to compare against a specific checkpoint.

Run status when you resume a conversation, and whenever they say something implying the document
has moved — *"I rewrote that"*, *"take another look"*.

⚠ **Their edit wins, always.** If a document now disagrees with something you concluded
earlier, your conclusion is the stale one. You are keeping their documents, not defending your
own record. Never quietly restore what they took out.

## Editing

**`clearly_edit` (find/replace) is the default. `clearly_replace` REPLACES the whole document.**

To change one line of a 12,000-character document, `replace` makes you reproduce all 12,000 — and
anything you fail to retype is gone with no error. It is also a lost-update machine: it writes
whatever you last read, overwriting anything the human changed in between.

- `clearly_edit` requires the `find` text to match **exactly once**. Ambiguity is REFUSED with a
  count, never guessed — an agent that edits the first of three matches has changed something
  nobody looked at.
- Several independent document edits can be sent in one tool call with `batch`, but each batch
  row is still one exact `{ target, find, replace, all? }` operation. There is no `multi_edit`
  field and the batch is not transactional; inspect the per-item results and retry only failures.
- `clearly_replace` does not accept `expected_content` or a commit-message field. If you must replace
  a whole existing document, re-read it immediately before writing and verify the returned body.
  Prefer `clearly_edit` whenever a precise passage change can express the job.

## Formatting a document (PRDs, specs, memos)

A document renders like a Google Doc: Arial 11pt, 1.15 line spacing, Google's heading sizes, and no space
between blocks except what you write. Write the body in `markdown`; switch to `html` only for what markdown
cannot say.

**Markdown**
- `<!-- clearly-style:title -->` on the line above `# Name` makes the Title; `<!-- clearly-style:subtitle -->`
  above `## Line` the Subtitle. `#` to `######` are Headings 1-6. Numbered headings ("1. Summary") are spaced
  exactly like plain ones.
- A blank line between two paragraphs, lists, tables, quotes or code blocks is an empty line on the page —
  put one wherever you would press Enter twice in Google Docs. None is needed next to a heading.
- `1.` lists keep their numbers: a list that resumes at `3.` after a paragraph continues at 3. Indent 2-4
  spaces to nest (1. a. i. and bullets ● ○ ■). `- [ ]` / `- [x]` is a checklist.
- GFM tables: the first row is the header; `:---:` centres a column, `---:` right-aligns it.
- `**bold**`, `*italic*`, `~~strike~~`, `==highlight==`, `` `code` ``, `[text](https://…)`, and inline
  `<u>`, `<sub>`, `<sup>`, `<br>`, `<span style="color: #dc2626">…</span>`,
  `<span style="background-color: #fef08a">…</span>`. Any other HTML in markdown shows as text.
- `> text` is a quote; `> [!NOTE]` (TIP, IMPORTANT, WARNING, CAUTION) opens a callout with that bold label.
- Fenced code (```` ```ts ````), `---` for a horizontal line, `[TOC]` for a table of contents (filled from
  Headings 1-3 when the document opens), `<!-- pagebreak -->` for a page break, and
  `<!-- clearly-align:center -->` (left, right, justify) on the line above a paragraph or heading to align it.

**HTML** (send `html` instead of `markdown`) reaches every option the editor has:
`<span style="font-size: 14pt">`, `<span style="font-family: Georgia">`, `<p style="padding-top: 10pt;
padding-bottom: 10pt">` (space before/after), `<p data-line-spacing="1.5">`, `<p style="margin-left: 36pt">`
(indent), `<p style="text-align: justify">`, `<mark data-color="#bfdbfe" style="background-color: #bfdbfe">`,
`<th colwidth="120">` (column width), `<ul data-type="taskList"><li data-type="taskItem" data-checked="true"><p>…</p></li></ul>`,
`<div data-toc></div>`, `<div data-type="page-break"></div>`, `<h1 class="doc-title">`, `<h2 class="doc-subtitle">`.
An empty line is `<p></p>`.

**House style — every durable document reads like a big-tech company wrote it.** PRDs, design docs,
proposals, postmortems, runbooks, reviews, and plans — matching Google, Amazon, Meta, and Stripe internal standards:

1. `<!-- clearly-style:title -->` above `# Name` for the Title, and `<!-- clearly-style:subtitle -->` above
   `## <Document type> · <Team or Area>`.
2. Right under the Subtitle, a vertical key-value metadata block (one fact per line, never a one-row horizontal
   table and never YAML front matter): `**Author:** …`, `**Status:** <span style="background-color: #fef7e0">Draft</span>`,
   `**Reviewers:** …`, `**Last Updated:** …`, plus type-specific fields (Target Launch, Severity, Decision Needed By).
   Status uses a Google Docs-style tinted chip: Draft `<span style="background-color: #fef7e0">Draft</span>`,
   In Review `#e8f0fe`, Approved `#e6f4ea`, Superseded/Deprecated `#f1f3f4`.
3. `> **TL;DR** …` (two or three sentences stating the bottom line up front), followed by `[TOC]` on long
   multi-section specs (PRDs, design docs, postmortems, runbooks, research syntheses — never on one-pagers or short notes).
4. Sections are numbered Heading 1 (`# 1. …`) with Heading 2 subsections (`## 1.1 …`) in specs and technical
   documents (PRDs, design docs, ADRs, proposals, postmortems, runbooks, experiment plans, research syntheses, theses)
   so reviewers can cite "§4.2". Operational documents (meeting notes, status updates, retros, roadmaps, OKRs, 1:1s,
   standups) and Amazon's narrative PR/FAQ are not numbered.
5. Anything with multiple attributes is a structured table: requirements (ID, requirement, priority P0/P1/P2,
   acceptance criteria), metrics (metric, tier, baseline, target, source), risks (risk, likelihood, impact,
   mitigation, owner), open questions (question, owner, due date, status), action items (action item, owner,
   due date, status), timelines.
6. Callouts only for what a reader must not miss: `> [!NOTE]` for standing context (e.g. blameless policy,
   append-only), `> [!IMPORTANT]` for a decision needed, `> [!WARNING]` for a blocking risk, `> [!CAUTION]` for
   destructive 3am actions.
7. Highlight sparingly — a status chip, a decision, or a key metric shift.
8. Prose is concrete and scannable: numbers with units and dates, owners by name, no filler, no emoji, no "TBD"
   left in shared documents. Delete grey italic guidance as you fill each section.
9. Formal specs (PRDs, design docs, proposals) close with Sign-off and Revision History.

A note or a quick log stays light: a Title and the content.

**Templates.** Nineteen document types have a skeleton already in this style (prd, design, adr, proposal,
prfaq, thesis, experiment, research, postmortem, runbook, meeting-notes, decision-log, status, retro, roadmap,
okr, one-on-one, standup, and a project one-pager; list them for the exact ids). Fetch it before writing one of them — with the CLI,
`beehaven call document-template '{"template":"prd","title":"Checkout redesign"}'` (no `template` lists them);
over MCP, `clearly_read { type: "document", target: "@template:prd", title: "Checkout redesign" }`. It creates
nothing: fill it in, replace every `<placeholder>`, delete each grey guidance line as you write its section,
then create the document once with the filled body. Below a template's floor, write a paragraph in an
existing note instead.

## Comments and @mentions — say it beside the work, not instead of it

A comment is ABOUT something; an edit changes it. When you have a question or a note for a person,
leave it where they will see it, on the thing itself:

```
clearly_comment { target: "CLR-42", content: "Is this still the Q3 number? @sam" }
clearly_comment { target: "<sheetId>", content: "Double-counts refunds", fields: { cell: "Plan!D12" } }
clearly_comment { target: "<deckId>",  content: "Tighten this headline", fields: { slide: 3 } }
clearly_read  { type: "comment", target: "SS-41" }          # the thread, on any item
clearly_read  { type: "comment", target: "@me" }            # where YOU were @mentioned
clearly_edit  { type: "comment", target: "<mentionId>", changes: { acknowledged: true } }
```

`target` is the item — a document, sheet, deck, ticket, board, thought or canvas, by id, key or exact
title. Anchor with `fields.quote` (document), `slide` (deck, required), `cell` (sheet), `column`
(board) or `pinId` / `x`,`y` (canvas); an anchor the item cannot carry is refused, never dropped.

`@handle` mentions a person (notified) or an agent (queued in its inbox). Get real handles with
`clearly_read { type: "comment", target, includeMentionables: true }`. The write's result lists
`mentions`, and `unmatchedMentions` for any handle that reached **no one** — say so, do not assume.
Acknowledge a mention once you have acted on it, or it comes back in every session.

## `clearly.md` — what is settled

Not a document like the others. It holds what this place IS (the work, the constraints, the
vocabulary, the decisions that stopped moving) and **how this person wants to be worked with** —
length, tone, format, and what irritates them, which is said once in passing and worth more than
anything they praise.

Fold a conclusion into it once it has stopped moving. Reach for `edit`, never `replace`.

## Report what MOVED

*"You added a paragraph about the 12-hour window to Pricing and removed the line about three
credits"* is a report. *"I've updated the note"* is not — it costs a turn and says nothing they
could not have assumed.

## What not to do

- **Do not tidy unasked.** A document that looks redundant or superseded is still theirs. If two
  say the same thing, say so and let them choose.
- **`delete` archives, it does not erase** — the document moves to `~/.archive/`, stays readable
  and comes back. Report it as **archived**; "deleted" makes someone believe something is gone
  that is not.
- **Do not invent a media line.** `![caption](url)` renders a photo, audio or video by file
  extension. You cannot upload, so never write one pointing at a URL you guessed — it renders
  broken, which reads as their photo being lost. Move existing lines; never fabricate one.
