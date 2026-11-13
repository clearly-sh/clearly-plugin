---
name: print-production
description: >-
  Print-ready flyers, posters, leaflets and tri-folds, booklets, menus, postcards, business cards, books,
  stickers and signs on a Clearly canvas: physical print pages at 96 units per inch, layout grids in mm and pt,
  bleed, trim and safe areas, type for the reading distance, image resolution, CMYK risks, preflight with the
  layers to fix, and press PDF export with crop marks. Load it BEFORE building anything that will be printed.
  Triggers: "print-ready", "flyer", "poster", "brochure", "tri-fold", "business card", "menu", "booklet",
  "zine", "send to the printer", "with bleed", "crop marks", "A4", "letter size". Needs a terminal with the
  beehaven CLI; in a chat with only the Clearly connector, use the clearly_* tools (add op "artboard", update
  ops "grid" and "print", read view "preflight", clearly_canvas_export).
---

> **Canvas work goes through the CLI.** Every verb below is a `canvas-act` action:
> `beehaven call canvas-act '{"compositionId":"<id>","action":"canvas.add-artboard","args":{"preset":"a4","grid":{"margin":15,"columns":6,"gutter":5,"baseline":13}}}'`,
> or several at once with `{"compositionId":"<id>","batch":[{"action":…,"args":{…}}, …]}`. With only the Clearly
> connector: `clearly_canvas_add { ops:[{ op:"artboard", preset:"a4", grid:{…} }] }`, `clearly_canvas_update { ops:[{ op:"grid", id, … }, { op:"print", bleedMm:3, cropMarks:true }] }`,
> `clearly_canvas_read { view:"preflight", id }` and `clearly_canvas_export { ids:[page], format:"pdf" }`.
> Clearly runs no AI model for a connected agent (MCP2-57): no image generation, editing or upscaling here — place
> photos the person supplies. The in-app agent's `print-production` house skill (apps/cloudflare/src/agent/media-skills.ts)
> shares this text except for its AI image steps. Every format id, its trim, units and defaults: [formats.md](formats.md).

# print-production

Print production on the Clearly canvas: flyers, posters, leaflets and brochures, menus, postcards, business cards, books, stickers and signs that print at the right size and survive the press.

ONE SCALE
Print pages are physical: 96 canvas units per inch. 1 mm = 3.78 units and 1 pt = 1.333 units, so 10 pt type is fontSize 13.33 and a 0.5 pt rule is strokeWidth 0.67. DPI is output only: an A4 page is 793.7×1122.5 units whether it exports at 150 or 300 dpi. Never build a print page at "300 dpi pixels" or 2×.

1 SET UP THE PAGE (one call)
canvas.add-artboard { preset, orientation?, pages?, spread?, fold?, grid? } makes print pages; frame.create with a print preset makes the same page. Presets: "a4" 210×297 mm, "a5", "a3", "a2", "a1", "letter" 8.5×11 in (also "flyer"), "tabloid" 11×17 in, "poster-18x24" 18×24 in, "poster-24x36", "poster-50x70", "postcard" 6×4 in, "postcard-5x7", "business-card" 3.5×2 in, "business-card-eu" 85×55 mm, "dl" 99×210 mm, "trifold-letter", "trifold-a4", "bifold-a4", "greeting-card", "book-6x9", "book-5x8", "sticker3", "roll-up"; any size with wMm/hMm. It saves the format's bleed and safe area as the print settings when the canvas has none, and returns the page ids, fold panels, grid numbers and output pixels.
- Booklets: pages in multiples of 4; spread:true lays page 1 as a recto, then verso|recto pairs, and the inside margins mirror.
- Folded leaflets ("half", "roll", "z", "gate" folds) come as two pages, Outside and Inside, with a column band per panel and fold guides. Roll folds are unequal: the inside flap is 2 mm narrower. Letter roll fold: Outside [inside flap | back | cover], Inside [2 | 3 | 4].

2 GRID BEFORE CONTENT
canvas.layout-grid { id, margin, columns, gutter, baseline, side? } in mm, baseline in pt. It returns frame-relative columns [{x,w}], spans (the width of n columns) and baseline { first, step }; place on those numbers, never estimates. Starting points:
- A4/Letter flyer or menu: margins 12–15 mm, 6 or 12 columns, 4–5 mm gutter, baseline = body leading (13 pt for 10/13).
- Report or book page: inside 18–22 mm, outside 14–16, top 15, foot 20–24 (the foot is largest); 1–2 columns of 45–75 characters.
- Poster: margins 4–6% of the short side, 4–6 columns, and one element breaks the grid on purpose.
- Business card: 4–5 mm all round. Tri-fold: 6 mm inside each panel.

3 TYPE FOR THE DISTANCE
Body 9–11 pt (fontSize 12–14.7) at 125–145% leading; captions 7–8 pt; legal small print 6 pt minimum; nothing under 4 pt. A headline needs about 32 pt per metre of reading distance (an A3 poster read at 2 m: 64–120 pt; a roll-up's key line read at 5 m: 160 pt+). Reversed type (light on dark): 8 pt minimum and a heavier weight. Small black text in pure #000000 so it prints from black ink alone. Measure with canvas.measure-text before placing; put text tops where the baselines land on the baseline grid.

4 BLEED, TRIM, SAFE
The trim is the page edge. Anything that touches it (backgrounds, photos, colour bands) runs past it by the bleed: 3 mm = 11.34 units, 2 mm on stickers. Print pages are unclipped so bleed art shows. Keep text and logos inside the safe area (usually 5 mm, 3 mm on cards) or the grid margins. No thin borders near the trim: cutting drifts by about 1 mm.

5 IMAGES AND COLOUR
A photo prints sharp with at least 300 source pixels per printed inch (150 for posters seen from 2 m or more); preflight reads stored source sizes. When a photo is small or soft, ask the person for a larger source image before export. Canvas colour is RGB and the printer converts to CMYK: very vivid blues, greens, violets and oranges print duller, so choose a slightly deeper colour or warn. Large black areas: ask for the printer's rich black (often C60 M40 Y40 K100); small text stays pure black. Ask for the printer's spec, spot colours and paper; they override these defaults.

6 CHECK AND DELIVER
- canvas.review the page and open its image; fix overflow, collisions and contrast.
- canvas.preflight { id }: fix every warning on the ids it names (bleed-short, safe-area, hairline, reversed-small-text, tiny-text, low-res, vivid-rgb), then run it again until the verdict is "pass" or each remaining warning is a choice you state.
- canvas.set-print { dpi, bleedMm, safeMm, cropMarks:true } when the printer asks for marks.
- canvas.export { format:"pdf", ids:[page] }: a press PDF with trim and bleed boxes, crop marks and art at the DPI (the receipt states the DPI achieved). format:"svg" is vector with outlined text; "png" is trim plus bleed at the DPI.
- In your reply state the trim size, bleed, safe area, marks, DPI, paper if known and any colour risk.

## Folds and panels

| fold | panels (flat → folded) | panel widths | outside order | inside order |
|---|---|---|---|---|
| half (bi-fold) | 2 | equal | back · front | 2 · 3 |
| roll (tri-fold) | 3 | outer two equal, the inside flap 2 mm narrower | inside flap · back · cover | 2 · 3 · 4 |
| z (concertina) | 3 | equal | 1 · 2 · 3 | 4 · 5 · 6 |
| gate | 3 | flaps 1 mm narrower than a quarter each, centre half | flap · back · flap | flap · centre spread · flap |

- `canvas.add-artboard { preset:"trifold-letter" }` (or `fold:"roll"` on any size) returns `fold.panelsMm`, `fold.foldsMm` and
  a grid with one column band per panel. Never put type across a fold; keep 6 mm clear either side of it.
- Design the cover panel first, then the inside spread as one composition across panels 2–4.
- Heavier stock (over about 170 gsm) needs scoring before folding: say so in the handoff.

## Booklets and imposition

- Saddle-stitched booklets are a multiple of 4 pages: 8, 12, 16, 20, 24. Design reader spreads with
  `pages:N, spread:true`; the printer imposes printer spreads. Do not impose yourself unless asked.
- Inside margins grow with page count on saddle stitch (creep): add 1–2 mm to the inside margin at 24+ pages.
- Perfect-bound books lose 3–6 mm into the spine on the inside: inside margin 18–22 mm minimum.
- Page 1 is a right-hand page (recto). Odd pages are rectos; running heads and folios go on the outside edges.

## Paper and finishing (say what you assume)

- Uncoated paper absorbs ink: colours print softer and darker, fine type spreads. Coated (gloss, silk, matt) keeps
  detail. Ask, or state the assumption.
- Weights: flyers 130–170 gsm, posters 150–200 gsm, postcards and covers 300–350 gsm, business cards 350–450 gsm.
- Spot UV, foil, emboss and die-cuts need a separate vector layer per effect in pure 100% K or a named spot
  swatch: build it as its own named group and say the printer needs it as a separate plate.
- White ink, varnish and spot colours cannot be represented in an RGB export; describe them in the handoff.

## Printer handoff checklist

1. Trim size, orientation, page count and fold.
2. Bleed (3 mm unless the printer says otherwise) and whether crop marks are on.
3. Output DPI the export achieved (the receipt states it) and that colour is RGB for the printer's conversion.
4. Paper, finish and any spot colours or special effects.
5. The preflight verdict, and any warning you kept on purpose with its reason.
6. The PDF and the composition link.
