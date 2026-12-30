# Authoring contracts

Use `beehaven call canvas-catalog '{"query":"<action>"}'` for current arguments and
`headlessActions`. The CLI calls the deployed worker; changing local source does
not add a capability to that worker.

## Generate payloads, then submit

Use a local builder and pass JSON through `@file` or stdin. Do not interpolate copy,
SVG or code into shell strings. Here is a minimal native-node pattern; replace its
visual decisions with the brief's system:

For desktop, mobile and dark examples, read [example.md](example.md).
It demonstrates nested flow containers, Hug/Fill sizing and framed artwork; it writes a payload
without making remote calls. To run it, save its code block as a local `.mjs` file and run
`node <file> <composition-id>`.
Use its construction approach, not its fictional brand or aesthetic, for other briefs.

```js
import { writeFileSync } from 'node:fs';
const compositionId = process.argv[2];
const grid = { w: 1440, h: 900, margin: 88, gap: 24 };
const color = { paper: '#F3F0E8', ink: '#172824', accent: '#CB482F' };
const type = {
  display: { family: 'Inter', size: 88, fontWeight: 700, lineHeight: '105%', letterSpacing: -2 },
  body: { family: 'Inter', size: 24, fontWeight: 400, lineHeight: '140%' },
};
const batch = [];
const add = (action, args) => batch.push({ action, args });
add('frame.create', { name: '01-opening', x: 0, y: 0, w: grid.w, h: grid.h, fill: color.paper });
add('frame.create', { name: 'hero-copy', parentId: '01-opening', w: 740, h: 400, fill: 'transparent' });
const text = (name, copy, role) => add('canvas.create-node', {
  name, type: 'text', parentId: 'hero-copy', w: 740,
  text: copy, fill: color.ink, ...type[role],
});
text('opening-title', 'Ideas take shape here.', 'display');
text('opening-deck', 'An editable visual system for the next chapter.', 'body');
add('canvas.update-nodes', { ids: ['opening-title', 'opening-deck'], patch: { layoutSizingH: 'fill' } });
add('canvas.auto-layout', { id: 'hero-copy', direction: 'v', gap: 24, sizingH: 'fixed', sizingV: 'hug' });
add('canvas.auto-layout', { id: '01-opening', direction: 'v', gap: 64, padding: grid.margin, sizingH: 'fixed', sizingV: 'hug' });
// Continue with the brief's central visual, supporting evidence and footer.
writeFileSync('canvas-build.json', JSON.stringify({ compositionId, batch }));
```

```sh
beehaven call composition-create '{"title":"Project — concept","projectId":"<project-id>"}'
node build.mjs <returned-id>
beehaven call canvas-act @canvas-build.json --brief
```

`--brief` prints a short receipt instead of the full JSON:
- step counts by kind;
- layers added, changed and removed;
- every failed step with its error;
- rollbacks and skips;
- lint to fix and review verdicts.

The exit code stays the same. Use it for routine batches instead of piping the JSON through a
summariser of your own. Drop it when you need a step's full value.

Keep builders, payloads and results in your **working directory**:
- Write files with your file-writing tool, not shell heredocs or `>` redirects into `/tmp`.
- Run each `beehaven` command on its own rather than chained with `&&`, `;`, `| tee` or `| head`.
- Save a large result with `beehaven call <action> '…' --out scene.json` (add `--brief` for the
  receipt), not `> file`: the whole JSON goes to the file and only a line reaches the console.

Agent hosts that gate shell commands (Claude Code, Codex) refuse heredocs containing JSON and
compound pipelines outright.

Check `ok`, each `results[].ok`, `count`, `skipped` and `rolledBack`. A failed headless
batch may roll back its scene writes. Re-read the scene before deciding what to retry;
do not blindly resend only skipped operations. Mixed live/headless actions may have
different rollback behavior. Use deterministic layer names and returned IDs to avoid
duplicate content during retries.

Also check ignored/rejected fields, warnings, mutation outcome and actual changed IDs. A matched
node or `ok:true` receipt alone is not proof of an update. Treat any `ignoredFields` or
`rejectedFields` as a partial drop, and when you expected a change, treat an `outcome` that is not
`changed` or `partial`, or an empty `canvasChanges`, as an unexpected no-op. A deliberate replay may
be unchanged and should reuse its previous evidence instead of recreating nodes.
Keep executed payloads and returned-ID manifests separate from regenerated plans.

## Node shape and coordinates

Choose ownership before coordinates: page → section → row/stack/grid → content. Put
the container's background, border and radius on its frame. Auto layout owns positions
in content flow; use Hug for content height and Fill for flexible width. Keep deliberate
overlays and illustrations inside artwork frames. A native editable layer alone does
not establish a usable document structure. Frames also make scoped perception cheaper:
read the outline and the section you are editing instead of a full scene dump.

Fields are flat: `{name,type,x,y,w,h,text,size,family,fontWeight,fill,...}`.
Use `text` for copy, `size` for type size, numeric `fontWeight`, and `w`/`h` for bounds.
Create normalizes hex colours; raw stored scenes use RGBA arrays in 0..1.

- `frame.create` and `canvas.create-node` with `parentId` take coordinates **relative
  to that parent**. Create the frame first. Names can resolve earlier nodes in a batch.
  A frame nested in a frame (a dark band inside an artboard) needs a worker from
  2026-10-02 or later; on an older one, create it at world coordinates and attach it with
  `canvas.update-nodes {ids:[id], patch:{parentId}}` (membership only, position kept).
  To move a node INTO a frame and place it in one patch, pass `parentId` with frame-relative x/y.
- Component templates (`component-create`) are different: every node's x/y is relative
  to the component ROOT, even under an inner frame.
- Persisted nodes and perception bounds use **world coordinates**. Raw scene replacement
  through `composition-patch`/MCP must use world coordinates, even with `parentId`.
- `canvas.update-nodes` geometry is world geometry — EXCEPT when the same patch also sets
  `parentId`: then x/y are relative to that frame, exactly like `canvas.create-node`. A
  membership-only patch (`parentId` without x/y) keeps the node's world position. For group
  moves/resizes use the catalog's frame/arrangement/scale actions; do not assume a patch
  reflows children.
- Build backgrounds before foregrounds. Use `canvas.order` to change stacking.

For create/update geometry, `coordinateSpace:"world"` or `"parent"` makes the intent explicit.
Default behavior remains compatible with the rules above. Receipts include normalized world
bounds and parent offsets where available. Template coordinates remain relative to their root.
An SVG's bytes may be stored in `svgRef` once it exceeds the inline limit; this is valid artwork,
not a missing node. Replacing `svg` clears and rebuilds its reference automatically. Never patch
`svgRef` manually or guess its storage URL. Image `fit` is explicitly `contain` or `cover`.
- Name nodes uniquely; use returned IDs where names collide. Parent content to its
  frame so movement, selection, clipping and reviews can treat it as one artifact.
- Give an intended stroke both `stroke` and `strokeWidth`. Zero explicitly removes it.

## Typography

Line height defaults to **Auto**, from the font itself. Use `lineHeight:"140%"` for a
percentage of font size or `lineHeight:"24px"` for fixed leading. Numeric values in old
scenes remain multipliers (`1.4` = `140%`); new designs should carry explicit units.
Changing font size scales % leading and leaves px leading fixed. Paragraph spacing is
`paragraphSpacing` in px after a hard newline, never a soft wrap. In a fixed-height
box, `vAlign:"middle"` centers the line boxes; `"bottom"` anchors their bottom. Do not
compensate with spaces, empty lines or hand-tuned y offsets.

For prose, set `w` and omit `h` to enable auto-height. Omit both axes only for short
single-line labels whose width should hug content. A fixed box sets that axis explicitly;
it does not guarantee text will clip safely. Headless auto-height is an estimate from
stored text and font metrics, not browser layout. Reserve enough room for measured lines,
then inspect the rendered result in the editor.

```json
{"compositionId":"<id>","action":"canvas.measure-text","args":{
  "text":"Ideas take shape here.","family":"Inter","size":88,"fontWeight":700,
  "letterSpacing":-2,"lineHeight":"105%","maxWidth":740}}
```

Use measured `height`/`lineCount` to place the next block. Measure the exact copy, font,
weight, tracking and width you will render. Inspect final line breaks visually. Changing
the headline width or copy is often better than shrinking every role to fit.

`font` reports the requested family/weight and resolved file. `exact:false` means a
fallback or an estimate; it is not a proof of browser fit. Bundled faces include Inter
400/700, JetBrains Mono 400, Geist Mono 400, Montserrat 500 and Google Sans Flex's default
face. Other weights/families need live verification. Custom font appearance can differ
from the headless preview. The renderer's supported fonts are not a design-style mandate.

## Layout, reuse and graphics

Discover `canvas.arrange`, frame auto-layout, constraints, `canvas.scale`, components
and tokens when relevant. Constraints reflow children on frame resize; they do not turn
a static canvas into a responsive website. Design explicit mobile artboards when the
deliverable requires them, with content order and hierarchy reconsidered for the width.

## Technique

- CONTAINERS: page sections, cards, sidebars and toolbars are named frames that own their content and background fill. Use live auto-layout for content rows, stacks and grids, with explicit Hug/Fill/Fixed sizing; position overlays and artwork deliberately within their owning frames. A rectangle behind sibling text is not a container. Verify the frame tree, resize a representative container and lengthen its copy on a duplicate before completion; record reflow checks separately from pixel review.
- FIGMA WORKFLOW: work on the canvas the same way a coding agent works on a code project, with Figma semantics. Read before editing (canvas-perceive outline/frame/find like tree/read/grep; brand-tokens and component-list as project config and libraries); compose artboards as modules from named editable frames, text, shapes and component instances; use auto-layout, constraints, styles and variables; apply targeted canvas.update-nodes patches instead of rewriting untouched layers; create deliberate desktop/mobile and light/dark states; then compile once with canvas.review when done and fix any errors in one pass. Discover the current canvas-catalog before assuming a familiar Figma operation is unavailable. Its headlessActions identify what runs without an open editor; live-only actions need an editor. Report an unsupported capability accurately rather than inventing an operation or claiming universal feature parity.

- TYPOGRAPHY: lineHeight defaults to "auto", using the resolved font metrics. Author percentages as "140%" and absolute leading as "24px"; legacy numeric 1.4 still means 140%. Percentage leading follows font size; px leading stays fixed until the Scale tool scales the artwork. paragraphSpacing is px between hard-newline paragraphs, never soft wraps. For Auto width omit w/h; for Auto height set w and omit h; for a fixed box set w/h. Explicit layoutSizingH/V "fixed" or "fill" overrides legacy autoWidth/autoHeight. align is left|center|right|justify; vAlign is top|middle|bottom and applies to fixed-height boxes. Measure exact copy/font/weight/width using canvas.measure-text, then inspect the pixels; do not center text with spaces or arbitrary y offsets.

The same rules the in-app assistant works to (canvas-catalog returns them as `technique`).

- AUTO-LAYOUT: build every row, stack, card and grid AS an auto-layout frame from the start: frame.create (or canvas.create-node type "frame") { name, parentId, autoLayout: { direction: "h" | "v" | "grid", gap, padding, align, justify, hug } }, then create its children with parentId and NO x/y; they flow in creation order, live. canvas.auto-layout { id, … } changes settings; { id } alone converts a hand-positioned frame in place (nothing moves), and review reports any stack left positioned by hand. hug:false keeps the frame size; justify "space-between" | "space-around" | "space-evenly" are the Auto gaps; align:"baseline" lines up text in a row. Grids take columns, rows, columnGap, rowGap, columnSizes / rowSizes ("fill", "2fr", "hug", px). wrap:true flows into new rows (give Fill cards a minW). A given w stays fixed; a given h or preset height is a minimum; layoutSizingH/V override. Child settings go on the child (at creation or canvas.update-nodes): layoutSizingH/V "fill" | "hug" | "fixed", minW / maxW / minH / maxH, gridColumn / gridRow / gridColumnSpan, layoutPositioning:"absolute".
- VARIABLES: use the brand by name, not by value: in canvas.create-node and frame.create write fill: "brand/accent", stroke: "brand/line", radius: "brand/radius", autoLayout: { gap: "brand/spacing", padding: "brand/spacing" }, and on text textStyle: "brand/heading" (or "brand/body"), which sets family, weight, size, line height and letter spacing together from the brand's type role. Each binds, so the layer follows the canvas brand and a switch of brand; "var/<name>" reaches a workspace variable (text: "var/product/name", visible: "var/flags/promo"). A dark version of a frame is variableModes: { brand: "dark" } on it, not new colours. canvas.variable binds existing layers (op "bind", "apply-style", "set-mode"); op "list" shows every variable and style. A typed value detaches.
- GRADIENTS: gradient { kind, angle, stops: [{ offset, color }] } replaces the solid fill. angle is the direction the colour travels: 0 = left to right, 90 = top to bottom, 45 = top-left to bottom-right (not CSS degrees). Use two or three stops from the brand palette, and keep text off a busy gradient or check its contrast in canvas.review.
- SHADOWS AND BLUR: effects on any node. A soft card shadow is { type: "drop-shadow", x: 0, y: 4, blur: 16, spread: 0, color: "#0000001F" }; frosted glass is { type: "background-blur", blur: 16 }. Never fake a shadow with an extra rectangle.
- DRAWING: when asked to draw something (a picture, character, animal, scene, icon, logo, illustration, line art), write the whole drawing yourself as raw SVG and place it as one svg node: canvas.create-node { type: "svg", name, parentId, w, h, svg } with <svg viewBox="0 0 W H"> matching w and h. Work back to front inside the markup: ground, big silhouettes in flat brand colours, then features, then details and highlights; few anchors, smooth cubic curves, one stroke weight for line art, explicit filled <path> shapes (not stroke hacks) for solid logos and marks preserving true openings and negative space, and a <g id="fox/ear-left"> per part. Where a part overlaps another in line art, fill the front part with the ground colour so the lines behind it do not show through. Normal copy is canvas text, never <text>; iconic or multi-color logo wordmarks belong as vector <path> letterforms. Finish the complete drawing first; use canvas.review only to compile the drawing once you are done with your work, then fix what is wrong with canvas.update-nodes { ids, patch: { svg } } and re-compile once to verify the patched pixels. Never use an SVG generation pipeline. Photographic or painterly imagery is a placed raster. Shapes that belong to a layout or diagram stay native layers: canvas.create-node rect and ellipse; curves are vector.create { name, parentId, d, fill or stroke, strokeWidth }, with d as SVG path data (M, C, Z) or points: [{ x, y, hIn?, hOut? }] (hIn/hOut are absolute control points). It also takes shape: petal|circle|polygon|star|arc|spiral with cx, cy and sizes; strokeCap/strokeJoin apply. Reshape in place with canvas.update-nodes { ids, patch: { points | d | shape } }: its origin stays fixed by default; explicit coordinateSpace:"parent"|"world" positions the supplied geometry. Draw a repeated part once: canvas.repeat { id, count, around | cx, cy }; canvas.rotate { ids, angle, cx, cy }; canvas.boolean { ids, op: "union" | "subtract" | "intersect" | "exclude" } (exact, editable operands). Group with canvas.group { ids, name } and set overlap with canvas.order { ids, op }.
- COMPUTED GEOMETRY: shapes from math (radial petals, spirals, grids) are computed and drawn in ONE call: canvas-act { compositionId, script } runs JavaScript with geo.petal/circle/arc/star/polygon/spiral/smooth/rotate/radial/grid/bounds (degrees, 0 = 3 o'clock, clockwise) and a read-only scene list, then applies the { action, args } steps it returns. Never copy numbers from one tool result into another call. A new top-level artboard goes beside or below what scene already holds (or leave out both x and y), never at 0,0 over an existing one.
- SHEETS: several concepts or variants go on canvas.sheet { name, title, subtitle, cards or count, cols, cardW, cardH }: a live wrap grid of card frames that own their captions, so rows never overlap. Draw into a card with parentId = its id.
- MEASURE: answer spacing, overlap and alignment questions with canvas.measure { frame } or { ids } and quote its numbers, never from memory or a preview.
- REFERENCES: canvas.link {id:<exact frame/item id>} returns a stable URL and Markdown for tickets, documents, comments and inbox refs. Use the returned link instead of a screenshot or a guessed canvas URL. It preserves the parent canvas permissions; rename/move retains the layer id.
- PLACEHOLDERS: until real imagery exists, draw a native placeholder at the final size in a muted brand tone, never a flat accent block: a rect with the slot radius plus a simple motif (an ellipse sun, a vector.create mountain), grouped with canvas.group and named "<section> image placeholder", with any label in its own text node.
- SECTIONS: one frame per page section, named exactly as its ticket says, inside the page artboard. Build a section in one canvas-act batch that carries ticket: { id: "<its key>", status: "done", resolution: "<what changed>" }. The ticket moves once the batch lands; result.ticket says whether it did. Then start the next section. Use canvas.review only to compile the artboard once you are done with your work, and inspect the returned pixels before making a visual claim.

Use `arrow.create {from,to,routing,label}` for connected diagrams, so arrows remain bound
when nodes move. Draw layout shapes natively (shapes, vector.create pen paths); a drawing someone asks for is raw SVG in one svg node. Keep labels as
native text so they remain editable and measurable.

Use `canvas.place {kind,id,x,y,w,h,name,parentId?}` to put a workspace object (document,
deck, sheet, board, ticket, project, site or file) on the canvas as a live card. With
`parentId`, `x/y` are relative to that frame, like `canvas.create-node`. See
[project-plans.md](project-plans.md).
Use `canvas.list-sources`/`canvas.place-source` for an existing library asset. A native
image node accepts an absolute `http(s)` `src`, never a local path or raw base64.
Inspect the actual asset before placing it. Prefer provided, reusable or purpose-made
imagery to random URL placeholders. Name temporary assets in your reply.

### Local images from the CLI

`beehaven canvas add-image` uploads a PNG, JPEG, WebP, GIF or AVIF from disk through
`get-upload-url` → binary PUT → `file-uploaded {composition:true}`, then appends an
image node with `canvas-add-image`. The binary does not cross the relay WebSocket.
This matters above about 900 KB: sending multi-megabyte base64 through
`canvas-upload-image` can exceed the relay message limit. The asset is filed under
the composition rather than added as a loose item in Recents.

```sh
beehaven canvas add-image ./photo.png --composition <id> \
  --x 120 --y 160 --width 600 --height 400 --json
```

The command reports `nodeId`, `imageFileId` and `src` (the stored URL — reuse it, e.g. as a
brand logo). Coordinates are world coordinates; omit both `--x`/`--y` to use canvas
auto-placement, and omit both size flags to use the image's native dimensions (read from
the file header for PNG, JPEG, GIF and WebP). A negative coordinate works as `--x -3000`
on CLI 0.8.24+; older CLIs need `--x=-3000`. Check `beehaven canvas` help on the installed CLI:
older versions do not have this command. On one of those, use the documented
`get-upload-url` → binary PUT → `file-uploaded` sequence, then
`canvas-act {action:"canvas.create-node",args:{type:"image",src:<absolute URL>,x,y,w,h}}`.
The upload intent's `publicUrl` may be `/f/...`; prefix the active relay's HTTPS
origin before storing it as `src`. `beehaven teleport --composition` stores a file
but does not place an image node. `canvas-upload-image` remains useful for small
inline images, followed by `canvas.create-node` or `canvas-add-image` using its `url`.
The CLI command caps a file at 100 MiB, and the workspace plan may impose a smaller
single-file or remaining-storage limit. Uploading and rendering are separate checks:
the headless renderer has image-count and memory budgets, so inspect a review PNG
after adding large images instead of treating upload success as visual proof.
In the editor, paste/drop also uses presigned binary PUT. Saved canvas images are
registered under the composition without adding loose cards to Recents. If a large
upload fails, retry the upload; it must not be inlined into the scene JSON.

For a composed artboard, nest the image with `canvas.update-nodes` using the returned
`nodeId` and `patch:{parentId:<frame id>,name:"descriptive layer name"}`. The
membership-only patch keeps its world position. Review the artboard after this:
reviewing a frame excludes overlapping top-level images that are not its children.
Image nodes are square-edged by default. If you set `radius` for a rounded crop,
omit a square backing tile behind it or give that tile the same radius; otherwise
the backing shows through as dark wedges at the corners.

### Images from MCP

A connector-only agent places an image already reachable by an absolute URL (or a
`data:` URI) as an `image` node in `clearly_canvas_add`:
`{id,type:"image",name,src,x,y,w,h,fit:"contain",parentId?}`. Use PNG or JPEG: the headless
review cannot draw WebP yet and does not say so (CAN2-188), so a WebP image looks blank in the
review PNG while the editor shows it. `clearly_canvas_update`
changes an existing image's `src`, `fit` or geometry. For a local file in a shell, use the
CLI upload path first.

Current headless rendering can resolve images, including workspace media. A blank image
can indicate fetch, decoding or budget failure; check its source and inspect a live view.
Do not treat a stored `src` as proof that the intended crop rendered.

For an interactive HTML prototype, use `canvas-add-artifact` with self-contained HTML.
Choose it when interactions are the deliverable; use native nodes for editable visual
design. Verify the returned artifact in a browser at realistic viewport sizes.

## Review and scoped perception

```sh
beehaven call canvas-act '{"compositionId":"<id>","action":"canvas.review","args":{"ids":["<frame-id>"]}}' --brief
beehaven call canvas-perceive '{"compositionId":"<id>","includePixels":true,"fitNodeIds":["<frame-id>"],"pixelScale":1}' > perceive.json
```

Use `beehaven canvas review` to save the PNG to disk and keep base64 out of the conversation.
It does not edit the composition. Read `previewError`, audit findings, font fallbacks and
`typography.omitted`; missing checks are not passes. Review each artboard individually.
For a long page, also request `canvas-perceive` with a `region:{x,y,w,h}` detail crop.
The preview has a pixel-size cap; increasing `pixelScale` cannot bypass it.

`fitNodeIds`/`region` plus pixels uses an agent-owned persisted view (`live:false` is
expected). Bare perception can return the user's live view. Use `format:"json"` for a
full inventory: text format limits the list, and text previews are truncated. Perception
is not a lossless scene serializer. Use `composition-detail {id,includeScene:true}` when
you need the full scene and its revision.

## Whole-scene writes and MCP

CLI and MCP can both create or replace a whole scene. For a scripted large build,
`composition-patch {id,expectedCanvasNodesRev,patch:{canvasNodes:[...]}}` is available.
Read the authoritative scene first, preserve unrelated nodes and fields, and pass its
revision. On a conflict, re-read and merge your intended changes. Never rebuild a scene
from the abbreviated perceive report or remove a revision check just to force a write.

MCP's artifact tools are split by operation:

- `clearly_catalog {type:"composition"}` exposes the current schemas.
- `clearly_read` returns nodes and `canvasNodesRev`.
- `clearly_create {type:"composition"}` makes a composition; `clearly_replace` replaces its full
  node array — pass `expectedRev` from the read.
- `clearly_edit` patches existing nodes with `changes:{ids,patch}`.

The connector also has six native canvas tools for agents without a shell, one per safety
class, each call one batch and one revision:

- `clearly_canvas_add` builds a section per call: `nodes` (up to 300 frames, shapes, text,
  images, pen paths and groups of its own new layers), then `ops` that add derived layers
  (`connect`, `duplicate`, `repeat`, `place`, `import`, `import-svg`, `sheet`).
- `clearly_canvas_update` changes existing layers: `edits:[{ids,patch}]`, then `ops` in order
  (`patch`, `group`, `wrap`, `auto-layout`, `arrange`, `order`, `flip`, `rotate`, `scale`,
  `boolean`, `variable`, `link` / `unlink` / `set-start`, and the vertex edits).
- `clearly_canvas_delete` deletes layers or variables, with `expectedRev`.
- `clearly_canvas_read` reads layers, or one `view`: `inspect`, `measure`, `text`, `fonts`,
  `vectors`, `prototype`, `variables`, `live`, `table`.
- `clearly_canvas_review` returns the saved artboard as an MCP image to inspect.
- `clearly_canvas_export` writes an SVG, PNG or PDF file.

The ops map to the CLI's `canvas-act` actions one for one. In a shell, use the CLI; a
`canvas-act` batch can also mix reads with writes. Do not claim the design was visually
checked from scene JSON alone.
