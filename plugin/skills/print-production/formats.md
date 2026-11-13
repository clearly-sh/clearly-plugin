# Print formats

Generated from `lib/canvas/printFormats.ts` — do not edit by hand. Every id works as `canvas.add-artboard { preset }` and as a `frame.create` print preset. Units are canvas units at 96 per inch; bleed and safe are the defaults saved when a canvas has no print settings. A printer's own specification always governs.

## Paper

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `a6` | A6 | 105×148 mm | 396.9×559.4 | 3 / 4 | — | Pocket flyer or postcard; body 8–9 pt. |
| `a5` | A5 | 148×210 mm | 559.4×793.7 | 3 / 5 | — | Flyer, booklet or notebook page; body 9–10 pt. Also: `a5-flyer`. |
| `a4` | A4 | 210×297 mm | 793.7×1122.5 | 3 / 5 | — | Letterhead, report, menu or flyer; body 9–11 pt, read at 40 cm. Also: `a4-flyer`, `menu`, `report`, `letterhead`. |
| `letter` | Letter | 8.5×11 in | 816×1056 | 3 / 5 | — | US flyer, letterhead or report; body 9–11 pt. Also: `flyer`, `us-letter`, `poster-letter`. |
| `legal` | Legal | 8.5×14 in | 816×1344 | 3 / 5 | — | Menus and long forms. |
| `half-letter` | Half Letter | 5.5×8.5 in | 528×816 | 3 / 5 | — | Booklet, zine or program page; body 9–10 pt. Also: `statement`, `book-5.5x8.5`, `zine`. |

## Leaflet

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `dl` | DL leaflet | 99×210 mm | 374.2×793.7 | 3 / 5 | — | Rack card or compliment slip; one column of copy. Also: `rack-card`, `dl-flyer`. |
| `trifold-letter` | Tri-fold Letter | 11×8.5 in | 1056×816 | 3 / 5 | roll | Roll fold to 3.7×8.5 in: inside flap 2 mm narrower; panel 1 is the cover. Also: `brochure`, `trifold`. |
| `trifold-a4` | Tri-fold A4 | 297×210 mm | 1122.5×793.7 | 3 / 5 | roll | Roll fold to DL (~99×210 mm): inside flap 2 mm narrower. |
| `zfold-a4` | Z-fold A4 | 297×210 mm | 1122.5×793.7 | 3 / 5 | z | Concertina fold into three equal DL panels. |
| `bifold-a4` | Bi-fold A4 | 297×210 mm | 1122.5×793.7 | 3 / 5 | half | Folds once to A5: back cover left, front cover right. Also: `folded-a5`. |
| `bifold-letter` | Bi-fold Letter | 11×8.5 in | 1056×816 | 3 / 5 | half | Folds once to 5.5×8.5 in. |
| `gatefold-letter` | Gate-fold Letter | 11×8.5 in | 1056×816 | 3 / 5 | gate | Two flaps meet at the centre; the flaps are 1 mm narrower than a quarter. |

## Poster

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `a3` | A3 | 297×420 mm | 1122.5×1587.4 | 3 / 5 | — | Small poster or spread; headline read at 1–2 m. Also: `a3-poster`. |
| `a2` | A2 | 420×594 mm | 1587.4×2245 | 3 / 10 | — | Poster read at 2–3 m; headline 72 pt or more. |
| `a1` | A1 | 594×841 mm | 2245×3178.6 | 3 / 10 | — | Poster or A-board read at 3–5 m. Also: `a-board`, `a-frame`. |
| `a0` | A0 | 841×1189 mm | 3178.6×4493.9 | 3 / 15 | — | Large poster or conference board; read at 5 m or more. Also: `conference-poster`. |
| `b4` | B4 | 250×353 mm | 944.9×1334.2 | 3 / 5 | — | Poster or large booklet. |
| `tabloid` | Tabloid 11×17 | 11×17 in | 1056×1632 | 3 / 5 | — | Small poster or newsletter spread. Also: `ledger`, `poster-11x17`, `11x17`. |
| `poster-18x24` | Poster 18×24 in | 18×24 in | 1728×2304 | 3 / 10 | — | Event poster read at 2–4 m. |
| `poster-24x36` | Poster 24×36 in | 24×36 in | 2304×3456 | 3 / 12 | — | Large poster read at 3–6 m. |
| `poster-27x40` | One-sheet 27×40 in | 27×40 in | 2592×3840 | 3 / 12 | — | Film one-sheet; billing block at the foot. Also: `one-sheet`, `movie-poster`. |
| `poster-50x70` | Poster 50×70 cm | 500×700 mm | 1889.8×2645.7 | 3 / 10 | — | European poster read at 3–5 m. |
| `poster-70x100` | Poster 70×100 cm | 700×1000 mm | 2645.7×3779.5 | 3 / 12 | — | Large European poster. |

## Card

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `business-card` | Business card 3.5×2 in | 3.5×2 in | 336×192 | 3 / 3 | — | US card; name 9–11 pt, details 7–8 pt, 3 mm safe. Also: `business-cards`, `card`, `business-card-us`. |
| `business-card-eu` | Business card 85×55 mm | 85×55 mm | 321.3×207.9 | 3 / 3 | — | European card; details 7–8 pt. |
| `business-card-jp` | Business card 91×55 mm | 91×55 mm | 343.9×207.9 | 3 / 3 | — | Japanese meishi. |
| `postcard` | Postcard 6×4 in | 6×4 in | 576×384 | 3 / 4 | — | Landscape postcard; leave the back address half clear. Also: `postcard-6x4`, `4x6`. |
| `postcard-5x7` | Postcard 7×5 in | 7×5 in | 672×480 | 3 / 4 | — | Invitation or large postcard. Also: `invitation`, `5x7`. |
| `postcard-a6` | Postcard A6 | 148×105 mm | 559.4×396.9 | 3 / 4 | — | European landscape postcard. |
| `greeting-card` | Greeting card 5×7 folded | 10×7 in | 960×672 | 3 / 4 | half | Flat sheet folding to 5×7 in portrait: back panel left, front right. |
| `bookmark` | Bookmark 2×6 in | 2×6 in | 192×576 | 3 / 3 | — | One column; 6–8 pt details. |
| `ticket` | Ticket 5.5×2 in | 5.5×2 in | 528×192 | 3 / 3 | — | Event ticket; stub on the right. |

## Book

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `b5` | B5 | 176×250 mm | 665.2×944.9 | 3 / 5 | — | Journal, workbook or magazine. |
| `book-5x8` | Book 5×8 in | 5×8 in | 480×768 | 3 / 5 | — | Trade paperback; inner margin largest for the binding. |
| `book-6x9` | Book 6×9 in | 6×9 in | 576×864 | 3 / 5 | — | Trade paperback or report; body 10–11.5 pt. |
| `book-b-format` | B-format 129×198 mm | 129×198 mm | 487.6×748.3 | 3 / 5 | — | UK paperback. |
| `book-royal` | Royal 156×234 mm | 156×234 mm | 589.6×884.4 | 3 / 5 | — | Hardback or monograph. |

## Sticker

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `sticker2` | Sticker 2 in | 2×2 in | 192×192 | 2 / 3 | — | Die-cut sticker; 2 mm bleed past the cut. |
| `sticker3` | Sticker 3 in | 3×3 in | 288×288 | 2 / 3 | — | Die-cut sticker; 2 mm bleed past the cut. |
| `sticker4` | Sticker 4 in | 4×4 in | 384×384 | 2 / 3 | — | Die-cut sticker or label. |
| `square1080` | Square 1080 at 300 dpi | 3.6×3.6 in | 345.6×345.6 | 0 / 3 | — | A 1080-px square exported at 300 dpi. |

## Signage

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `roll-up` | Roll-up banner 85×200 cm | 850×2000 mm | 3212.6×7559.1 | 5 / 25 | — | Bottom 150 mm hides in the stand; keep copy above 1 m. Also: `banner`, `pull-up`. |
| `yard-sign` | Yard sign 24×18 in | 24×18 in | 2304×1728 | 3 / 15 | — | Read from a moving car: five words, huge type. |

## Envelope

| id | name | trim | units (w×h) | bleed / safe mm | fold | note |
|---|---|---|---|---|---|---|
| `envelope-dl` | Envelope DL | 220×110 mm | 831.5×415.7 | 0 / 10 | — | Address window conventions vary: ask the printer. |
| `envelope-c5` | Envelope C5 | 229×162 mm | 865.5×612.3 | 0 / 10 | — | Holds A5 or folded A4. |
| `envelope-10` | Envelope #10 | 9.5×4.126 in | 912×396.1 | 0 / 10 | — | US business envelope. |
