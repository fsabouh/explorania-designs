# Explorania home page — four directions

**The round's question**

1. Explorania sells 21 Moroccan excursions at their real price and earns trust by never guessing — so what does a home page look like when the price, the photograph, or the true length of the trip is the thing that carries the page?
2. Four answers, one content brief, four macrostructures: a printed tariff, an evening plate, a poster bill, a measured table.
3. Each is dealt a different Hallmark material (Loom, Dusk, Overprint, Studio) and judged in a different genre (editorial held utilitarian, atmospheric, playful, editorial).
4. The four share one set of facts and no others — never a number, quote or logo the brief does not give.

Scope: the Explorania **home page** only (nav, hero, trust strip, where-to search, 7 category counts, 21 priced excursions with what each price covers, 3 booking steps, 4 destinations, Trustpilot mention, WhatsApp closing band, footer). This pass writes directions; no HTML is built yet.

---

## How the round was dealt

Themes were dealt live with the Hallmark script (`deal` reads the log to avoid repeats but writes nothing; `C:/Dev/Explorania/.hallmark/log.json` does not exist and was not created — only the script's own `.hallmark/salt` file is there).

| Position | Deal command (tail) | Three dealt | Picked |
| --- | --- | --- | --- |
| 1 · The Tariff | `deal --genre editorial --prompt "Morocco excursions site, 21 priced trips, price you see is what you pay, ledger of real prices"` · seed `morocco-excursions-priced-trips-3ad5·034fbbd3·2026-12-19·r0` | Dusk, **Loom**, Solstice | **Loom** (2/3) |
| 2 · The Evening Plate | same editorial deal (Dusk 1/3) — judged atmospheric on the page | Dusk, Loom, Solstice | **Dusk** (1/3) |
| 3 · The Price Poster | `deal --genre playful --prompt "Morocco excursions home page, desert, balloon over Marrakech, camels, 21 real priced trips, pay cash on the day"` · seed `morocco-excursions-home-desert-a46b·034fbbd3·2026-12-19·r0` | Squeeze, **Overprint**, Coral | **Overprint** (2/3) |
| 4 · The Measured Table | same deal, `--genre editorial` · same seed | Hedgerow, Coral, **Studio** | **Studio** (3/3) |

Left unused on purpose: **Solstice** (a second warm cream serif, collides with Loom on paper and mood), **Squeeze** (a second loud playful, collides with Overprint), **Coral** (dealt three times as the "pricing" theme; it fits a pricing-page SaaS habit, not a Moroccan operator), **Hedgerow** (a dark green serif; the dark slot is Dusk's), and the atmospheric run's **Darkroom / Wayfind** (a second dark direction, and a mono sheet that would flatten photo and price together).

**Why four themes and not four colours:** the four materials disagree on paper, ink, type, surface, control shape and motion.

| | Paper | Ink | Display | Surface | Motion |
| --- | --- | --- | --- | --- | --- |
| Loom | ecru #f4f0e6 | warm black #1d1713, one deep indigo #1d3172 | Libre Caslon Display | 1px rules, one 2px ink rule, square, flat, no shadow | none but state |
| Dusk | slate #0e1017 over a real dusk photograph | fibre white #f4f1ed, periwinkle #a0b0f4, apricot #f4ba87 | Wix Madefor Display 500 | smoked glass, bone wells, 18px radius | the photo drifts 6% / 48s |
| Overprint | newsprint #e6e3d9 | near-black #120f0c, teal #00a2b9 × orange #fb7500 → moss #024a00 | Anybody 900 wide caps | flat multiplied fills, 4px bars, grain 6% | none; hover pulls one pass through the other |
| Studio | proof white #f1f7f8 with a 24px dot grid | blue-black #030e1a, cadmium orange #e97219 | Hedvig Letters Serif 400 | crop marks, 1px orange guides, 3px radius, one paper shadow | guides draw in once |

---

## Carried by all four (the Floor, and the brief's real limits)

- **Tokens only.** Every colour and every font comes from a `:root` block (the theme tokens below, hex-stated). The CSS file opens with the Hallmark stamp, the critique line, then waivers; `sloplint --render` runs at build time.
- **No eyebrow, no tracked caps label.** Labels, captions, table heads, tags and nav links are the body or theme label face, one step smaller, sentence case, untracked. Overprint's uppercase is its *display* head (Anybody 900); its controls use the theme's own caps-for-controls licence (67).
- **No middle-dot meta runs, no arrows on links, no decorative dots.** The brief's strings are written with `·`; every direction re-separates them as ruled cells, separate lines or separate label cells. A dot, where used (Dusk), marks the selected row only.
- **Hero at 1280 × 800:** headline (≤ 7 words / 50 chars), one sentence (≤ 12 words), one primary action, all in the first screen. Container capped and centred (widths below); at 1920 the gutters grow. `overflow-x: clip` on `html` and `body`; `minmax(0, 1fr)` tracks; `overflow-wrap: break-word` on display heads; `:focus-visible` instant; one primary button style; `prefers-reduced-motion` fallbacks; content visible with scripting off (rows use `<details>`, the price plate switch is a real form/checkbox pattern — never a JS-only page).
- **Sections:** 8–9 per page, hero and footer included; about 80 words on a screen; heading groups more left-aligned than centred; no card inside a card; no emoji; no purple-to-blue gradient.
- **Facts allowed:** 21 excursions; 7 categories (Balloon 1, Paragliding 1, Desert 4, Day trips 5, Multi-day 7, Experiences 2, Private tours 1); departures Marrakech 19, Agadir 1, Fès 1; prices 110 → 8,590 MAD with the brief's ≈ EUR pairs; per-person unless "per group, up to 2 / up to 3"; "2+ people" on paragliding, palm grove quad and Imlil; pickup 04:00–05:00 or 06:00–07:00 (balloon), 15:00 (Agafay camel ride), 09:30 or 2 pm (medina tour); real lengths where given ("about 8 h", "about 10 h", "2 days / 1 night", "7 days / 6 nights", "flight 10 to 25 min"); "16 trips completed with Explorania since December 2026"; WhatsApp 9:00–22:00 Morocco time; +212 6 80 89 25 76; contact@explorania.com; ICE 003718634000030; "Prices are set in Moroccan dirhams (MAD). Other currencies are converted as a guide."
- **Photographs:** 17 real JPGs in `assets/photos/` for 21 trips. **Four trips have no photograph** — the Agadir to Marrakech guided medina tour, the 4-day Sahara tour, the 3-day Fès to Marrakech tour and the 5 days / 4 nights riad stay. Each direction says what its empty slot is; no stand-in photo is ever placed. `assets/trustpilot.png` is a supplied brand asset and is the only third-party mark; there is no logo wall, no invented quote, no invented rating.
- **Photo budget below the hero:** photographs take at most a third of the page and never two photograph-led sections in a row. Each direction names its one photo-led moment.

---

## Position 1 · The Tariff

**Big idea.** The home page is Explorania's price list, printed like a pattern book: twenty-one ruled rows, the dirham figures set in Caslon at display size, and nothing above the list but a sentence and one button.

**Hallmark theme / material.** **Loom** (dealt 2/3). Ecru stock, warm near-black ink, Libre Caslon Display for heads and prices over Hanken Grotesk, 1px rules with one 2px ink rule, deep indigo as a fill or a line and never a wash, square, flat, no shadow, no motion but state. It fits because Explorania's entire promise *is* a published price ("the price you see is what you pay"), and Loom's range is literally the pattern-book sheet — "the specification as ruled rows… the price row set largest" and "the price as a figure in Caslon at display size". Ecru and rules read as a printed tariff card, not a travel brochure.

**Macrostructure / shape.** **Index-First (13), as a tariff spine — "The Tariff".** Opening: a typographic masthead, no photograph, and the tariff's ink rule already crossing the page in the fold. Middle: the ledger itself, descending straight from the ink rule — 21 rows sorted by MAD ascending — then the booking steps as three ruled rows, then four destinations as a ruled four-column comparison with one square photograph each. Ending: one indigo band (the page's only band) carrying the closing prompt and the ecru WhatsApp button, then a ruled footer mast. Section order: Nav · Masthead · Trust strip (four ruled cells) · The tariff (filter line + 21 rows) · How booking works (3 ruled rows) · Destinations (4 columns, 4 squares) · Indigo closing band · Footer. Mood: the page has exactly one visual jump — from ecru paper to the indigo band — and it happens at the ask.

**Hero posture.** First screen is a **left-aligned typographic masthead**, no picture. Headline: **"Pay exactly what you see."** (Libre Caslon Display 400, 76px, line-height 1.0, tracking −0.01em, sentence case, roman). One sentence: **"Twenty-one Morocco trips, priced in dirhams, paid in cash on the day."** (Hanken Grotesk 400, 18px, `--color-muted`). Primary action: the indigo square **"See the 21 prices"** (jumps to the tariff rule) beside a text link **"WhatsApp us"** with a 2px bottom border. Fills 1280 × 800: nav (64px) over a 2px ink rule; the headline on columns 1–7 at y≈120; the sentence and the control pair under it at y≈300–360; the 2px ink rule at y≈440; below it the tariff head row, the where-to filter line (Where to? / Any date / 1 adult / Search, as square ruled fields), and rows 1–4 — the fold cuts through row 4 (Agafay sunset camel ride, dinner and show, 270 MAD). Columns 10–12 carry a ruled margin note of real facts, four lines: "21 excursions" · "Marrakech 19, Agadir 1, Fès 1" · "≈ EUR is a guide" · "Replies 9:00 to 22:00, Morocco time" (rules between lines, no middle dots).

**How the 21 priced excursions are presented.** **A ruled ledger, sorted by price, rows that open.**
- One head row: `place | category | trip | length | ≈ EUR | MAD` — Hanken Grotesk 500, muted, sentence case, untracked. A 2px ink rule above row 1 and under the head.
- 21 rows, ascending by dirham: 110 Ourika Valley, 130 Essaouira, 170 Ouzoud, 270 Agafay sunset camel ride, 300 Agafay quad + camel, 300 palm grove quad + camel, 320 Ouarzazate and Aït Ben Haddou, 440 Agadir to Marrakech, 440 palm grove horse ride, 600 paragliding, 650 balloon, 700 Agafay buggy, 770 2-day Zagora, 800 Marrakech private guided tour, 1,060 Marrakech to Fès, 1,080 Merzouga, 1,390 Imlil private, 1,620 Fès to Marrakech, 2,190 4-day Sahara, 5,910 riad 5 days, 8,590 7-day private tour.
- At rest a row is one line: title in Hanken Grotesk 500 at title size (`--text-title`), and to the right the dirham figure in **Libre Caslon Display at 40px** — the loudest column on the page — with the ≈ EUR in DM Mono tabular-nums, muted. "From" where the brief says "From"; "per group, up to 2 / up to 3" set in the label style under the figure, not as a middle-dot run.
- **Each row is a `<details>`.** Opened, it prints what the price covers as ruled sub-rows (transport, guide, meals, entrance — verbatim from the brief), the option prices (balloon: sunrise 750 MAD / ≈ €69, second flight 650 MAD / ≈ €60), the group note ("per group, up to 3") and the trip's square photograph at 96px, inset 1px ink at 8%. So all 21 "includes" lists live on the home page, one open at a time. The four trips with no photograph open with no square: the row's own ruled fact lines fill the space.
- The where-to filter line sits in the head: three square fields (Where to? / Any date / 1 adult) and an indigo square **Search**; typing a place keeps only matching rows.
- DM Mono is used only for the ≈ EUR figures that compare down the column; no totals are computed and no count is invented.

**Type voice.** Display: **Libre Caslon Display** 400 (h1, h2, and every price at 40px and above; tracking −0.01em, line-height 1.04, roman, never below 32px). Body and item titles: **Hanken Grotesk** 400 / 500 (16–18px, line-height 1.5). Figures that compare in a row: **DM Mono** 400 / 500 tabular-nums. Google Fonts: `Libre Caslon Display`, `Hanken Grotesk:wght@400;500`, `DM Mono:wght@400;500`.

```css
:root {
  --color-paper: #f4f0e6;      /* ecru stock */
  --color-paper-2: #ece4d5;    /* sand band / well */
  --color-ink: #1d1713;        /* warm near-black */
  --color-muted: #5e5650;      /* leads, labels, captions */
  --color-rule: #cec6b8;       /* 1px rule between rows */
  --color-accent: #1d3172;     /* deep indigo: button, one band, hover underline */
  --color-accent-2: #314a94;   /* indigo lightened on hover */
  --color-accent-ink: #f4f0e6; /* type on indigo */
}
```
Surfaces: square everywhere (radius 0), no shadow; depth is a paper step (`--color-paper-2` as a band, sand `#ece4d5` as a deeper well); 1px `--color-rule` between rows, one 2px `--color-ink` rule above the ledger and under the nav; indigo only as a 48px square button, one closing band, and hover underlines; no texture (the four photographs carry the fibre). Container 1180px, 12 columns, gap 24px.

**Signature element.** **The 110 MAD opening line.** The first ledger row — Ourika Valley, 110 MAD — prints its price in Libre Caslon Display at 64px on the ink rule, ≈ €10 in DM Mono beside it, so the cheapest excursion in Morocco is the first loud thing on the page. The eye lands on a real dirham figure before it lands on a photograph, and the same 40px figure repeats down the column to 8,590. Shown on the first screen, cut by the fold at row 4.

**Nav and footer.** Nav: one row over a 2px ink rule — wordmark "Explorania" in Caslon 22px at left; the real links (All excursions, Balloon, Paragliding, Desert, Day trips, Multi-day, Experiences, Private tours, Destinations) in Hanken Grotesk 500 14px, sentence case, untracked; right: "EN FR ES IT" and "EUR MAD GBP USD" as plain text link groups, then the indigo square "WhatsApp us". Below 1024px the links drop to wordmark, "All excursions", "Destinations" and the button. Footer: a mast — wordmark in Caslon 40px, the tagline, then three ruled columns (Excursions / Information / Talk to us) as plain link lists parted by hairlines, the Trustpilot mark at 96px in colour above the "Reviews on Trustpilot" link, then the ICE line, the MAD note, "© 2026 Explorania", Terms of booking, Privacy policy, Cookie policy on one ruled line. No footer cards.

**Photographs and slots.**
- Hero and masthead: **no photograph.**
- Opened ledger row: that trip's own square JPG at 96px (17 of 21 rows; the Agadir day trip, 4-day Sahara, Fès to Marrakech and 5-day riad rows open without one).
- Destinations row (the page's one photo-led moment, four squares at 200px): Atlas Mountains → `private-atlas-mountains-day-trip-2.jpg`; Agafay Desert → `agafay-desert-buggy.jpg`; Sahara Desert → `merzouga-desert-3-days-1.jpg`; Marrakech → `marrakech-medina-monuments-guided-tour-1.jpg`.
- Closing indigo band: no photograph.

**What it costs / trade-off.** No photograph on the first screen and none at rest in the ledger — the Agafay sunset and the balloon are withheld until the reader scrolls into Destinations, so the direction buys the honesty of the price with the emotional pull of the place. It also reads as a price list first and a travel site second; it depends on rigid row discipline (one title, one figure, one length) and on readers opening a row to see what the price covers. A visitor who wants to browse by photograph has nothing to browse here.

---

## Position 2 · The Evening Plate

**Big idea.** The home page opens at the hour these trips actually happen — a real Agafay sunset behind the headline, the trip finder in smoked glass — and below, on slate, the 21 trips arrive as photographs in bone wells, each with its dirham price.

**Hallmark theme / material.** **Dusk** (dealt 1/3, judged atmospheric on the page: the theme's genre metadata is modern-minimal, the material is an evening photograph and the theme wins on material). A real landscape at the turn of the light behind the hero, slate below it, smoked glass with a lit top edge, Wix Madefor Display at 500 over Wix Madefor Text, bone wells for light surfaces, one periwinkle signal (done, on, focused) and one apricot (open, waiting, owed). Dials stated: hour = the site's own Agafay sunset (Dusk's fog/shore/ridge dial swapped for the real photograph, which the brief and `assets/photos/` supply); signals = periwinkle-apricot; surface = glass. It fits because Explorania's best material is a photograph at sunset and its rhythm is an evening one: reserve during the day, confirm on WhatsApp, pay in cash at the end of it.

**Macrostructure / shape.** **Photographic (08), a plate then a slate field — "The Evening Plate".** Opening: one full-bleed photograph fills the entire first screen; the type sits on its palest sky. Middle: the page turns to slate and becomes a catalogue — a ruled tally, then the photographic field of 21 in bone wells under a ruled filter list, then the steps, then the destinations as a ruled list with no pictures. Ending: the second photograph (palm grove, same hour) closes the page behind the closing prompt and the WhatsApp pill; a slate footer follows. Section order: Nav (over the photograph, slate glass after it) · The hour (hero + glass finder pane) · Trust tally (four ruled cells) · The field (filter list + 21 trips in bone wells) · How booking works (3 ruled columns) · Destinations (4 ruled rows) · Reviews (Trustpilot, one ruled line) · Closing (second photograph behind the prompt) · Footer.

**Hero posture.** The first screen **is** the photograph: `agafay-sunset-camel-ride-dinner-show-7.jpg` full-bleed, the head in `--color-day-ink` #161a25 on the palest part of the sky over a radial `--color-fog` scrim, the foot of the picture fading into slate. Headline: **"Explore more. Pay exactly what you see."** (Wix Madefor Display 500, 60px, tracking −0.022em, line-height 1.05, sentence case — the site's real headline, kept). One sentence: **"Every price lists what it covers. Reserve free, pay on the day."** (Wix Madefor Text 400, 18px). Primary action: the periwinkle pill **"Find your trip"** inside the glass pane. Fills 1280 × 800: the nav as a slate-glass pill row across the top; the headline, sentence and a ghost pill "WhatsApp us" on columns 1–6; the **glass finder pane** on columns 8–12 (about 420px wide, 300px tall) holding the real search fields — Where to?, Any date, 1 adult — a periwinkle pill, and one real line at its foot: "Agafay sunset camel ride, dinner and show: 270 MAD per person"; the photograph drifting 6% over 48 seconds (still under `prefers-reduced-motion`).

**How the 21 priced excursions are presented.** **A photographic field of 21 in bone wells, filtered by a ruled list — photos first, price on the well.**
- Directly above the field: the seven categories as a ruled list with a periwinkle dot on the chosen item, never boxed segments — All excursions 21 · Balloon 1 · Paragliding 1 · Desert 4 · Day trips 5 · Multi-day 7 · Experiences 2 · Private tours 1 (counts in muted, no middle dots).
- The field: 3-up at ≥1024px, tracks `minmax(0, 1fr)`, each trip a bone well `#f3efea` at radius 18px holding one real photograph at 5:4 and, beneath it, the trip title (Wix Madefor Display 500, 18–20px, `--color-well-ink`), one muted line of length and place, and the price right-aligned in tabular figures — "300 MAD" at 34px Display 500 with "per person" and "≈ €28" in `--color-well-muted` at 0.6em, never raised.
- The well is a `<details>`: opened, it prints what the price covers as muted lines inside the well and closes with an apricot strip carrying the row's action ("Reserve for free"), the open item marked by the apricot dot. So all 21 includes lists are on the page, one open at a time.
- The four trips with no photograph take a bare slate well with no image: title, length, price and the muted line "No photograph for this trip yet."
- Order in the field: the brief's own order — Balloon, Paragliding, Desert, Day trips, Experiences, Private tours, Multi-day — so the Desert group runs Agafay quad (300 MAD), Agafay sunset camel ride (270 MAD), palm grove quad (300 MAD) and the Agafay buggy (700 MAD), and the field ends on the 8,590 MAD seven-day tour. The multi-day well is not enlarged: same well, bigger number.
- Photo budget: the field is the page's only photograph-led section below the hero; the tally, steps, destinations and reviews are slate and type, which keeps photographs to about a third of the page. (The closing band's photograph is behind a form, not a grid.)

**Type voice.** Display: **Wix Madefor Display** 500 (heads, 60px hero down to 18px card titles; tracking −0.022em; sentence case; figures at 34–44px with the ≈ EUR at 0.6em in muted). Body: **Wix Madefor Text** 400 / 500 at 17px, line-height 1.55. Labels, column heads, status: Wix Madefor Text 500 a step smaller, sentence case, muted — never mono, never tracked capitals. Google Fonts: `Wix Madefor Display:wght@400;500;600`, `Wix Madefor Text:wght@400;500;600`.

```css
:root {
  --color-paper: #0e1017;        /* slate: everything below the photograph */
  --color-paper-2: #151820;      /* a slate step for ruled bands */
  --color-ink: #f4f1ed;          /* fibre white */
  --color-ink-2: #caced4;        /* leads on slate */
  --color-muted: #999fa9;        /* labels, captions, ≈ EUR */
  --color-rule: #2a2e36;         /* 1px hairline on slate */
  --color-accent: #a0b0f4;       /* periwinkle: done, on, focused — the one pill */
  --color-accent-ink: #0f1223;   /* type on periwinkle */
  --color-accent-2: #f4ba87;     /* apricot: open, waiting, owed */
  --color-well: #f3efea;         /* bone well under every photograph */
  --color-well-ink: #151820;     /* type in the well */
  --color-well-muted: #565b64;   /* the muted line and ≈ EUR inside the well */
  --color-day-ink: #161a25;      /* type on the pale sky of the photograph */
  --color-fog: #f1eae3;          /* radial scrim behind the hero text only */
  --glass: #171a23;              /* smoked glass at 0.58, blur 22px, lit top edge */
  --glass-hi: inset 0 1px 0 rgb(255 255 255 / 0.10), inset 0 0 0 1px rgb(255 255 255 / 0.06);
}
```
Surfaces: the hour (full-bleed photograph, fog scrim radial behind text only, foot fading to slate); glass (the one pane, blur 22px, lit top edge, `--shadow-card`, rows split on white at 7%); bone wells at 5:4 holding one photograph and its caption; slate bands below. Radius 18px cards / 10px inner / 999px pills. Two signals, two jobs only: periwinkle is on, done, focused; apricot is open, owed, the open item. Neither is ever a large fill. Container 1200px, gap 24px.

**Signature element.** **The evening pane** — the trip finder in smoked glass on the dark side of the real Agafay sunset, its lit top edge catching the light, the periwinkle pill inside it and one real price line at its foot. The visitor remembers the sunset and the pane sitting on it; the photograph is the place, the pane is the offer. Shown on the first screen, and it drifts 6% over 48 seconds.

**Nav and footer.** Nav: over the photograph, a slate-glass pill row — wordmark "Explorania" at left, the real links in Wix Madefor Text 500 14px sentence case untracked, then "EN FR ES IT" / "EUR MAD GBP USD" as muted text and a ghost pill "WhatsApp us" (the periwinkle pill is reserved for the pane and the closing). Once the nav leaves the photograph it turns to slate with a 1px `--color-rule` under it. Footer: slate, no glass — wordmark and tagline left; three plain columns (Excursions / Information / Talk to us) in `--color-muted`; the Trustpilot mark at 96px on the slate with "Reviews on Trustpilot" as a link; then the ICE line, "© 2026 Explorania", Terms of booking, Privacy policy, Cookie policy, and "Prices are set in Moroccan dirhams (MAD). Other currencies are converted as a guide."

**Photographs and slots.**
- Hero (the whole first screen): `agafay-sunset-camel-ride-dinner-show-7.jpg`.
- The field: the 17 real JPGs mapped to their own trips (balloon, paragliding, the four Agafay/palm grove desert trips, Ourika, Essaouira, Aït Ben Haddou, Ouzoud, palm grove horse ride, Marrakech medina tour, Imlil, Zagora, Merzouga, Marrakech to Fès, 7-day south); four bare wells for the Agadir day trip, the 4-day Sahara, Fès to Marrakech and the 5-day riad.
- Closing band (the second photograph, behind the closing prompt): `palmeraie-sunset-camel-ride-1.jpg`, head in `--color-day-ink` over a fog scrim.

**What it costs / trade-off.** A dark slate ground for a family day-trip site is moodier than the market expects (the competitors are white and light-blue), and the field of 21 wells on slate is the heaviest page of the four — long, image-heavy, and dependent on the photographs being as good as the Agafay sunset. It also softens the plainness of the offer: a price sitting on a card in a grid compares less sharply than a price in a column. The periwinkle is a neutral blue-violet accent, never a gradient, but it is the coolest note in the round and it is stated in the stamp so it is not mistaken for an accident.

---

## Position 3 · The Price Poster

**Big idea.** The home page is a two-colour poster on newsprint, printed like a bill on a wall: the price is the figure, every category is its own bill, and one plate switch in the nav reprints all 21 figures.

**Hallmark theme / material.** **Overprint** (dealt 2/3, genre playful). Grey newsprint stock, near-black ink, wide heavy Anybody 900 capitals over Archivo, flat square fills, a teal pass and an orange pass multiplied so where they cross the stock prints deep moss, photographs pulled through one pass, 4px ink bars, zero radius, no shadow, no tween. It fits because Explorania's voice is the plainest shout there is — "the price you see is what you pay" — and a bill on a wall is the plainest way to say a price; the site's real four-currency list (EUR/MAD/GBP/USD) is a printer's idea: change the plate and the figures reprint. The play is in the scale, the two inks and the switch; the copy stays literal, no quirk.

**Macrostructure / shape.** **Marquee Hero (03), then a bill wall — "The Price Poster".** Opening: a full-width poster — a shouted headline over three poster figures standing on their pass fields. Middle: seven category bills, each a ruled listing under a 4px bar, in the order the visitor's day gets longer; the search as a square outlined strip; the three booking steps as three numbered bills filled in alternating passes. Ending: a band of ink — the black field with stock type, the closing prompt, the WhatsApp cell and the one real counter — then a newsprint footer with the wordmark at mast size. Section order: Nav (with the plate switch) · The poster (hero + three figures) · Trust ticker (four cells under the 4px bar) · Search strip · The bill wall (7 category bills, 21 trips) · How booking works (3 numbered bills) · Destinations (4 columns on a paper-2 band) · Reviews + band of ink · Footer.

**Hero posture.** A poster, not a scene. Headline: **"YOU PAY WHAT YOU SEE."** (Anybody 900, stretch 140%, uppercase, line-height 1.0, tracking −0.01em, ~104px, ink on newsprint, three lines: / YOU PAY / WHAT YOU / SEE.). One sentence: **"Twenty-one Morocco trips. Reserve free, confirm on WhatsApp, pay cash."** (Archivo 400, 18px, ink-2). Primary action: a pass-1 teal cell **"SEE ALL 21 TRIPS"** in Archivo Narrow 600 caps untracked; secondary: a 2px inset ink outline cell **"WHATSAPP US"**. Fills 1280 × 800: the 4px ink bar and nav (56px) with the plate switch MAD / EUR at the right; the headline on columns 1–9; the sentence and the two control cells under it; then the three figures at ~120px standing on their fields, the fold cutting their feet: **"110 MAD"** on the teal pass spanning columns 1–5, **"21 TRIPS"** on the orange pass spanning columns 5–8 — column 5 is the crossing, it prints moss #024a00 and holds no letter — and **"0 BOOKING FEES"** (the brief's "No booking fees, pay on the day", restated as a figure) as ink type on bare stock, columns 9–12.

**How the 21 priced excursions are presented.** **A bill wall: seven category bills, each a ruled listing.**
- Every category is its own bill: header in Anybody 900 wide uppercase at 44px on a pass field, alternating teal / orange / bare stock (a count in a small square beside it: "DESERT 4"), then a 4px ink bar, then its rows.
- A row is a 5-cell grid under a 1px `--color-rule`: 96px grey photograph passed through one pass at the left (or an empty ink-outlined square for the four trips with no photograph) · the trip title in Anybody 900 wide uppercase at 24px, 2–3 lines · "what the price covers" in Archivo 400 14px muted, always visible (this is the one direction where the includes are printed on the page, not behind a disclosure — it is a bill, a bill lists what is in the price) · length and place in Archivo Narrow 600 · then the price in wide Anybody 900 at 38px, tabular figures, right-aligned over a 40px square pass-1 **RESERVE** cell.
- Order: Balloon 1 · Paragliding 1 · Desert 4 · Day trips 5 · Multi-day 7 · Experiences 2 · Private tours 1 (the nav's order). Seven bills, 21 rows; the Multi-day bill is the tall one (770 → 8,590 MAD). Group-priced rows print "up to 3" / "up to 2" in the length cell; "2+ people" rows print that in the length cell too.
- Photo budget: row plates are capped at 96px and appear on the 17 rows that have a photograph; the page's one photograph-led moment is the closing band, so pictures stay inside a third of the page.
- How booking works: three bills under a 4px bar, each flooded in one pass (teal, orange, teal) with ink type and no letters on the moss, the numerals 1 2 3 in wide Anybody at 96px, the step names in Archivo Narrow 600 caps untracked and the brief's sentences in Archivo 400 — Reserve for free / We confirm on WhatsApp / Pay on the day.
- Destinations and reviews: four columns on the `--color-paper-2` band, the name in Anybody 900 caps at 28px, the count in a square cell ("5 excursions"), the brief's copy in Archivo 400 15px; the Trustpilot mark sits on the same band, greyscaled and multiplied to ink so the page stays two inks, beside the link "Reviews on Trustpilot".

**Type voice.** Display: **Anybody** 900, stretch 140% (figures 150%), uppercase, line-height 1.0–1.02, tracking −0.01em. Body: **Archivo** 400 / 600, 16–17px, line-height 1.5. Label face: **Archivo Narrow** 600, sentence case untracked for table heads and lengths; caps untracked only on the control pair, under the uppercase display (the theme's licence, 67). No mono. Google Fonts: `Anybody:wdth,wght@100..150,900`, `Archivo:wght@400;600`, `Archivo+Narrow:wght@600`.

```css
:root {
  --color-paper: #e6e3d9;      /* grey newsprint stock */
  --color-paper-2: #dad6c9;    /* a second stock for the destinations band */
  --color-ink: #120f0c;        /* near-black */
  --color-muted: #514c46;      /* covers lines, lengths, captions */
  --color-rule: #bdb7a9;       /* 1px rule between rows */
  --color-accent: #00a2b9;     /* pass 1: teal — primary, open, RESERVE */
  --color-accent-2: #fb7500;   /* pass 2: orange — the second field, hover pull */
  --color-mix: #024a00;        /* moss: what the two passes print where they cross, never a fill */
  --color-accent-ink: #120f0c; /* type on a pass field is ink */
}
```
Surfaces: two passes only — everything coloured is pass 1 or pass 2, a flat fill at `mix-blend-mode: multiply`; type never sits on the moss; 4px ink bar across the top of the nav, a list, a bill or the ticker; 1px `--color-rule` between rows; radius 0, no shadow, no gradient but a photograph's scrim; grain (feTurbulence, `--texture-opacity: 0.06`) on a band, a pass field or a photograph, never under running text; photographs greyscaled (contrast 1.3) and multiplied onto one pass field so the lights print teal or orange and the shadows ink. Container 1260px, gap 24px.

**Signature element.** **The plate switch.** MAD / EUR squares in the nav, drawn as two print plates (2px inset ink outline, the active one flooded teal). Press it and every figure on the page is reprinted in place from the brief's own pairs — 110 MAD ↔ ≈ €10, 300 MAD ↔ ≈ €28, 8,590 MAD ↔ ≈ €795 — including the 110 in the poster. GBP and USD stay listed as the site's real currencies but no figure is printed for them until a real conversion is wired: the brief gives MAD and ≈ EUR, and no rate is invented. Shown on the first screen because the switch sits in the nav directly above the poster figures it reprints.

**Nav and footer.** Nav: one row under a 4px ink bar — wordmark "Explorania" in Anybody 900 uppercase at 20px; the real links in Archivo Narrow 600, sentence case, untracked; "EN FR ES IT" as plain links; the **MAD / EUR plate switch**; a 2px inset ink **"WhatsApp us"** cell. Footer: newsprint with a 4px bar above — the wordmark as a mast in Anybody 900 uppercase at 56px; three columns of links in Archivo Narrow 600 sentence case; the ICE line in Archivo 400 13px; the Trustpilot line; "Prices are set in Moroccan dirhams (MAD). Other currencies are converted as a guide."; "© 2026 Explorania" and the three policies on one ruled line.

**Photographs and slots.**
- Hero: no photograph; three poster figures take that space.
- Bill wall rows: the trip's own 96px plate, greyscaled and multiplied onto the bill's pass field (17 rows; empty outlined squares for the Agadir day trip, the 4-day Sahara, Fès to Marrakech and the 5-day riad).
- Closing band (the page's one photograph-led moment): `hot-air-balloon-flight-berber-breakfast-3.jpg`, greyscaled, multiplied onto a pass-2 orange field across the right half of the ink band, the closing copy in stock type on the left.
- Destinations and steps: no photographs.

**What it costs / trade-off.** The poster shouts: trip titles at 24px in wide capitals run two to three lines for the long ones ("Agafay desert quad, camel ride, dinner and fire show from Marrakech"), and seven bills with every includes line printed is the wordiest page of the four — the bill wall is long and loud from top to bottom with no quiet section to rest in. It trades the quiet confidence of a printed tariff (Loom) for energy, and it gives Destinations and Reviews one band each. If the typesetter is careless the page is a wall of ink; the discipline is that one bill is one field, one bar, one column of prices.

---

## Position 4 · The Measured Table

**Big idea.** The home page is a proof sheet that measures every trip at its true length: one ruled scale of hours and days, each of the 21 set on it as an orange dimension line with its dirham price at the line's end — and where the brief gives no hour, the line stays open rather than guess.

**Hallmark theme / material.** **Studio** (dealt 3/3, genre editorial, restrained). Cool proof-white paper with a 24px ink dot grid and a fine grain on the hero, nav and footer only, blue-black ink, Hedvig Letters Serif for heads, figures and the wordmark over a clean Geist body, crop marks on every printed piece, and one cadmium orange that fills the action and draws the construction — metric guides, clear-space boxes, dimension lines. It fits because Explorania's argument is that you know exactly what you are buying, and the trips carry real, checkable dimensions: a flight of 10 to 25 minutes, a ride of about 6 hours, 3 days / 2 nights, a group of up to 2. Studio is the material of a thing shown with its measurements on it, and its do-nots are the brief's tone: never a dimension that is not the real one.

**Macrostructure / shape.** **Map / Diagram (19), as a dimensioned index — "The Measured Table".** Opening: a left-aligned headline on the dot-grid proof ground with its real orange metric guides, beside a crop-marked ruler sheet that already carries three real trips. Middle: the index itself — the trust items as a ruled set, then the 24-hour ruler and the 7-day ruler carrying all 21 as measured rows that open into crop-marked cases; then the steps as three crop-marked sheets, the four destinations as four specimen sheets, the Trustpilot line. Ending: one ink band (the theme's one ink band, never an orange field) carrying the closing prompt, the filled orange control, the replies line and the one real counter; then a proof-ground footer. Section order: Nav (on the proof ground) · Hero (headline + metric guides + ruler sheet) · Trust set (4 ruled rows) · The measured index (filter row + 14 within-a-day rows + 7 days-and-nights rows) · How booking works (3 crop-marked sheets) · Destinations (4 specimen sheets) · Reviews (one ruled row) · Ink closing band · Footer.

**Hero posture.** A proof sheet, no photograph. Headline: **"The trip, its hours, its price."** (Hedvig Letters Serif 400, one weight, 84px, tracking −0.022em, line-height 0.98, sentence case). One sentence: **"Twenty-one excursions, each drawn at its real length."** (Geist 400, 18px, `--color-ink-2`). Primary action: the filled cadmium-orange control **"See the 21 trips"** (1px ink border, 2px radius, a second rule inset 2px, crop marks at the corners that open on hover) and a link "WhatsApp us" that takes an orange underline on hover. Fills 1280 × 800: the dot grid and grain masking out before the trust set; the headline on columns 1–7 at y≈130 with 1px orange guides at its real ascender, cap height, x-height, baseline and descender, readouts in Geist 500 muted in the left margin; the sentence and the two controls at y≈360; columns 8–12 hold the **ruler sheet** — a crop-marked sheet with `--shadow-sheet`, the hours segment 1 h → 12 h in Geist 500 tabular readouts, and three real bars already drawn: tandem paragliding "flight 10 to 25 min", palm grove quad "2 h of quad plus 20 min camel", Agafay sunset camel ride "about 6 h", plus the days segment's first bar, Merzouga "3 days / 2 nights"; the fold cuts the sheet's lower edge.

**How the 21 priced excursions are presented.** **A measured index: two rulers, every trip a dimension line at its true length, priced at its end.**
- Head of the index: the where-to search as a measurement row — Where to? / Any date / 1 adult / Search, 3px radius, 1px `--color-muted` borders, crop marks appearing on focus — then a ruled set of four trust rows (1px ink opening the set, 1px `--color-rule` between rows): "No booking fees, pay on the day" / "Free cancellation up to 24h before" / "Hand-picked local experts" / "Fast replies on WhatsApp".
- **Ruler A — within a day, 14 trips.** A horizontal hours scale, 1 h → 12 h with a ruled break mark before the "full day" column, readouts in Geist 500 tabular, and the 24-hour pickup clock as a small ruled strip at its head. Each trip is one row: the title in Hedvig at 22px (tracking −0.005em), a **1px cadmium-orange dimension line** drawn from the scale's origin to the trip's real length with its readout in Geist 500 muted under it ("10 to 25 min flight", "about 2 hours, 1 hour in the saddle", "about 4 hours, 9:30 am or 2 pm", "about 6 hours, 15:00 start", "about 7 to 9 h", "about 8 h", "about 10 h"), and the dirham price at the line's end in Hedvig 400 at 32px with the ≈ EUR in Geist 500 muted.
  - Order by length: tandem paragliding (flight 10 to 25 min, 600 MAD, 2+ people) · Agafay quad, camel ride, dinner and show (1 h of quad + 20 min camel, 300 MAD) · Agafay buggy (1 h of buggy + 20 min camel, 700 MAD) · palm grove quad (2 h of quad + 20 min camel, 300 MAD, 2+ people) · palm grove horse ride (about 2 hours, 440 MAD) · Marrakech private guided tour (about 4 hours, 800 MAD per group, up to 3) · Agafay sunset camel ride (about 6 hours, 270 MAD) · Imlil and the Atlas privately (about 7 to 9 h, 1,390 MAD per group, up to 2) · Ourika Valley (about 8 h, 110 MAD) · Essaouira (about 10 h, 130 MAD) · Ouzoud Waterfalls (about 10 h, 170 MAD).
  - **The two honest exceptions (rows 12 and 13):** the Ouarzazate and Aït Ben Haddou day trip (320 MAD) and the Agadir to Marrakech day trip (440 MAD) say only "Full day" in the brief, so their lines are drawn **dashed and open-ended** in the full-day column with the readout "full day" — no hour is guessed. **The 14th row, the hot air balloon, leads Ruler A:** the brief says only "Morning" for its length, so it carries no length line. It is pinned to the small 24-hour pickup clock at the ruler's head — one orange tick at 04:00 to 05:00 (sunrise flight) and one at 06:00 to 07:00 (second flight), the brief's real pickup windows — with the readout "morning, pickup from your hotel" and the price. Both real options print beneath: sunrise 750 MAD / ≈ €69, second flight 650 MAD / ≈ €60. So Ruler A holds 14 rows: 11 measured, 2 dashed, 1 pinned by its pickup.
- **Ruler B — days and nights, 7 trips.** A 1 → 7 day scale, readouts in Geist 500; bars at their true span: 2-day Zagora (770 MAD) · 3-day Merzouga (1,080 MAD) · 3-day Marrakech to Fès (1,060 MAD) · 3-day Fès to Marrakech (1,620 MAD) · 4-day Sahara (2,190 MAD) · 5 days / 4 nights riad (5,910 MAD) · 7-day private tour of southern Morocco (8,590 MAD per group, up to 2). The 1px orange line is the bar; the price stands at its right end in Hedvig, so the longest trip carries the biggest figure and the eye reads the scale before it reads a single word.
- **Each row is a `<details>` ("an index that opens").** Opened, the row becomes a crop-marked case: the trip's real photograph held at a stated 4:3 ratio with its ratio redline and readout beside it, the "what the price covers" list in Geist 400 `--color-ink-2`, the "not included" note where the brief has one, the group note. All 21 includes lists are on the home page, one open at a time. The four trips with no photograph open with the case's text block alone and a readout "no photograph supplied" — never a stand-in.
- Photo budget: photographs appear only inside opened cases, so the page carries one photograph at a time below the hero; no photo-led section at all.

**Type voice.** Display: **Hedvig Letters Serif** 400, its one weight (h1, h2, h3, the wordmark, every price; tracking −0.022em, −0.005em at item size; line-height 0.98–1.04; sentence case; `font-optical-sizing: auto`; never in running text). Body: **Geist** 400 / 500, line-height 1.55. Labels, captions and guide readouts: Geist 500 a step smaller, `--color-muted`, tabular figures for any measurement. No mono. **Sofia Sans Extra Condensed** is loaded only if a specimen sheet ever shows an alternative system; the page itself does not use it. Google Fonts: `Hedvig+Letters+Serif:opsz@12..24`, `Geist:wght@400;500`, `Sofia+Sans+Extra+Condensed:wght@500` (optional).

```css
:root {
  --color-paper: #f1f7f8;        /* cool proof white */
  --color-paper-2: #e5edef;      /* sheet bands */
  --color-ink: #030e1a;          /* blue-black */
  --color-ink-2: #2f3943;        /* running text, includes lists */
  --color-muted: #58626a;        /* labels, readouts, ≈ EUR */
  --color-rule: #c4cccf;         /* 1px rule between rows */
  --color-accent: #e97219;       /* cadmium orange: the one fill, and every construction line */
  --color-accent-ink: #030e1a;   /* type on orange */
  --color-dot: rgb(3 14 26 / 0.20);   /* the 24px dot grid, hero, nav, footer only */
  --color-mark: rgb(3 14 26 / 0.72);  /* crop marks */
  --shadow-sheet: 1px 2px 0 rgb(3 14 26 / 0.07), 10px 18px 36px -14px rgb(3 14 26 / 0.32);
}
```
Surfaces: the proof ground is a generated 24px dot grid under a feTurbulence grain, on the hero, nav and footer, masked to fade before the trust set — never behind the index or running text; crop marks (eight 1px ticks on `::before`) on every printed piece — sheets, cases, controls, a focused field; orange draws construction only (1px guides at the font's real metric lines, ratio redlines, clear-space boxes, the dimension lines) and fills the one action; 1px `--color-rule` between rows, 1px `--color-ink` opening a set; radius 3px; `--shadow-sheet` for paper sheets only, lit from the top left. Container 1160px, gap 24px.

**Signature element.** **The ruler.** The page's own measuring device — a crop-marked sheet of hours and days on which each of the 21 trips is drawn at its true length in a 1px cadmium-orange line, its real readout in Geist under it and its dirham price at the end of the line. It starts in the hero with three real bars, runs through the index as the rows themselves, and carries the open dashed "full day" line as the proof that the design refuses to guess. Shown on the first screen.

**Nav and footer.** Nav: on the proof ground, a 1px `--color-rule` under it — wordmark "Explorania" in Hedvig 24px with the clear-space box and crop marks opening on hover; the real links in Geist 500 14px sentence case untracked; "EN FR ES IT" and "EUR MAD GBP USD" as Geist 500 muted text; one filled orange control "WhatsApp us". Footer: the proof ground with the dot grid masked out, the wordmark in Hedvig at 40px with its clear-space box and readouts, three columns in Geist 500 (Excursions / Information / Talk to us), the Trustpilot mark at 96px with "Reviews on Trustpilot" as a link, the ICE line, "16 trips completed with Explorania since December 2026" as a readout, the MAD note, "© 2026 Explorania" and the three policies; crop marks at the footer's corners.

**Photographs and slots.**
- Hero: **no photograph** (the ground is a generated proof, never a picture).
- Opened cases: that trip's own JPG at 4:3 with crop marks and its ratio redline (17 of 21 cases; the Agadir day trip, 4-day Sahara, Fès to Marrakech and 5-day riad cases carry the text block alone).
- Destinations specimen sheets: no photographs; steps and closing band: no photographs.

**What it costs / trade-off.** Nothing photographic above the fold and nothing photographic at rest — the sunset, the dunes and the balloon only appear when a row opens, so the page asks the visitor to read a scale before it shows them Morocco. The measurement device is also the hardest of the four to keep honest in the build: every line's length has to come from the brief's own hour or day figure, the two "full day" rows and the balloon must stay visibly open, and the guides around the headline must be the font's real metrics measured at runtime rather than decorative lines. It is the quietest page of the four and the one that will be admired more than it is impulsively clicked.

---

## The four, compared

| | 1 · The Tariff (Loom) | 2 · The Evening Plate (Dusk) | 3 · The Price Poster (Overprint) | 4 · The Measured Table (Studio) |
| --- | --- | --- | --- | --- |
| **Structure** | Index-First as a tariff spine: masthead → four ruled trust cells → 21 ruled rows sorted by MAD → 3 ruled step rows → 4 destination columns (4 squares) → one indigo band → ruled footer | Photographic: full-bleed sunset hero with glass finder → ruled tally → filter list + 21 photographic wells → 3 ruled step columns → 4 ruled destination rows → Trustpilot line → second photograph behind the close → slate footer | Marquee Hero → 4px bar + nav with plate switch → poster figures → ticker → search strip → 7 category bills (21 rows, includes printed) → 3 numbered bills → 4 destination columns → ink band + closing photo → mast footer | Map/Diagram: proof-ground hero + ruler sheet → 4 ruled trust rows → search row → 24-hour ruler (14 rows) + 7-day ruler (7 rows), rows opening into crop-marked cases → 3 sheets → 4 specimen sheets → Trustpilot row → ink band → proof footer |
| **Hero** | Left-aligned Caslon headline on ecru, no picture; the ledger's ink rule and rows 1–4 already in the fold; primary "See the 21 prices" | A real Agafay sunset fills the screen; headline dark on the palest sky; the finder in smoked glass on the dark side; primary periwinkle pill "Find your trip" | A poster: "YOU PAY WHAT YOU SEE." in 104px wide caps, sentence, two cells, three poster figures on teal / orange / moss-crossing fields; primary teal cell "SEE ALL 21 TRIPS" | Proof-white dot grid, Hedvig headline with real orange metric guides, crop-marked ruler sheet with three real bars; primary orange "See the 21 trips" |
| **Excursion presentation** | A 21-row ledger, price ascending 110 → 8,590 MAD, MAD in Caslon 40px, ≈ EUR in DM Mono, rows open to show what the price covers | A 3-up photographic field of bone wells, filtered by a ruled list of 7 categories with counts; price at the foot of each well; the open well prints the includes | Seven category bills of ruled listings under 4px bars; trip title in wide caps, includes printed in the row, price in wide tabular figures, a teal RESERVE cell per row; the plate switch reprints every figure | Two rulers (hours, then days): each trip a 1px orange dimension line at its true length, readout in Geist, price in Hedvig at the line's end; dashed open lines where the brief says only "full day"; rows open into 4:3 crop-marked cases |
| **Material** | Loom — ecru stock, warm black, Caslon over Hanken, 1px rules, one indigo, square, flat, still | Dusk — a real dusk photograph, slate, smoked glass, Wix Madefor at 500, periwinkle + apricot, bone wells, 18px | Overprint — newsprint, two multiplied passes (teal × orange → moss), Anybody 900 wide caps, 4px bars, grain, zero radius | Studio — proof white with a dot grid and grain, Hedvig Letters Serif over Geist, crop marks, orange construction guides, 3px |
| **Tone / genre** | editorial, held utilitarian: the weaver's plainness applied to a price list — nothing sold hard | atmospheric: the place at its best hour, the offer calm in glass | playful (loud but literal): the bill on the wall, shouted, no quirk | editorial, restrained: spare and exact, a little literary, measured |

## Non-overlap — what each changes versus the others

- **1 · The Tariff** changes the *page type*: no photograph on the first screen and none at rest, the price itself is the hero object (110 MAD in Caslon on the ink rule), the 21 sorted by dirham rather than by category, square flat ecru with one indigo band and no motion. It is the only direction where a visitor can compare all 21 prices in one uninterrupted column.
- **2 · The Evening Plate** changes the *ground and the cast*: the only dark page, the only one whose first screen is a real photograph filling the viewport, the only one with a glass pane and a search widget in the hero, the only one that presents trips as photographs in wells, and the only one that leaves a card empty for a missing picture. Its field reads as captions on wells, where the other three read as rows or bills.
- **3 · The Price Poster** changes the *voice and the control*: two inks multiplied on newsprint, uppercase wide display, one bill per category, includes printed in the row (the other three keep them behind an open row), and the one interactive device of the round — the MAD / EUR plate switch that reprints every figure on the page. It is the only direction that treats the site's multi-currency list as a design feature.
- **4 · The Measured Table** changes the *axis*: not price, not category, not photograph — the length of the trip. It is the only one that organises all 21 by a real duration scale, the only one that draws them as dimension lines with orange construction guides and crop marks, the only one whose hero is a proof sheet carrying a measuring device, and the only one that prints an open dashed line where the brief gives no hour. Its includes open into crop-marked photographic cases rather than rows or wells.

Shared and deliberately identical: the 21 titles, the 21 MAD prices and ≈ EUR pairs, the 7 category counts, the 3 departure counts, the 3 booking steps, the 4 destinations' copy, the closing prompt, the Trustpilot mention, the WhatsApp / phone / email / hours, the ICE line, the MAD note, the four photo-less trips and the refusal to use a stand-in picture.
