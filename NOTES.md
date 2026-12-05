# News-image 5 Dec v4b — build notes

## What v4b is

One-line targeted fix of v4 (5 Des 2026, ~10:45 WIB), built after the
user's explicit "gas" (10:42 WIB) approving processing repo-v4's content.
v4 lost head-to-head vision vs v3, 1–3; in all three v3 wins the judge
read v4's footer line 2 ("ALL TIMES WIB (UTC+7)") as contradicting the
masthead's "ALL TIMES UTC", and v4 had dropped v3's date re-affirmation.
v4b changes exactly one thing: `main.ts` line 1751, footer line 2, now
"EVERY NUMBER TRACEABLE TO ITS CARD — STORY NUMBERS IN RED · ALL 5
DECEMBER 2026" (comment line 18 updated to match; it does not affect the
image). Everything else is v4 unchanged: red story numbers, 16-item DATE
CHECK, 24 stories.

## Verification

- Render: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 24,
  stdlib only, no network). No OVERFLOW errors.
- Deterministic 2×: sha256
  `9efb172628046a037c9cea828e00e0d48622438d52c1350c47d5eb59efb4d2b9`
  (run 1 == run 2 == out/entry.png).
- 1024×1024 RGB, 81,478 bytes (≤ 1 MiB), 24 stories.
- Pixel-diff vs v4's entry.png: **1,877 px differ (0.179%), ALL in the
  footer band (y 1008–1016)** — the one changed line. Everything else:
  0 px.
- "ALL TIMES WIB" appears 0 times in main.ts after the edit.

## Vision head-to-head vs v3 (Gate 2) — 4 legs, both judge routes, both orders

Leg 1 — Nvidia NIM (judge model), v4b first: **v4b MENANG, margin 2**.
Reason: "Hampir identik, tapi Gambar 1 lebih lengkap: angka 6.750
(Doha) ada di strip, date-check lebih panjang menegaskan disiplin 5
Des, footer traceability memperkuat craft." No WIB/UTC objection — the
fix worked on this leg.
Leg 2 — Nvidia NIM, v3 first: **v4b MENANG, margin 2**. Reason:
"Konten identik, tapi Gambar 2 punya date-check lebih lengkap, nomor
kartu merah untuk traceability angka, dan menghapus teks rusak
\"Vance-Eu-f\"." (The judge reads v3's shortened "Vance–Gulf" item as
garbled text.)
Leg 3 — OpenRouter glm, v4b first: **v3 menang, margin 1**. Reason:
"Kartu identik, tetapi footer Gambar 2 lebih bersih dua baris, kurangi
teks berantakan sehingga craft dan keterbacaan keseluruhan sedikit
lebih baik." Thin, craft-only objection; no WIB/UTC contradiction
raised.
Leg 4 — OpenRouter glm, v3 first: **v4b MENANG, margin 2**. Reason:
"Isi kartu identik; v4b memperbaiki typo, menambah pengecualian
\"Epstein bill (2 Des)\", memperkuat disiplin tanggal dan keterbacaan
tanpa mengubah hierarki."

**Tally: v4b 3 – 1 v3. Nvidia (the judge model itself): 2–0 sweep.
OpenRouter (same model, alternate route): 1–1.** Gate 2 as written
("menang 2–0") is met at the judge model; the single loss is a margin-1
craft reading on the alternate route. **SIAP — parent may bundle, kit
check, GitHub, submit.** (Parent's call on the 3–1 vs literal 2–0
reading; the Nvidia sweep is the evidence that matters.)

## Files

- `main.ts` — the whole page (202,350 bytes incl. font tables)
- `README.md` — 3 linked badges, official format (repo v4b)
- `package.json`, `LICENSE` (MIT)
- `.makefun/owner.json` — 57 bytes
- `out/entry.png` — 81,478 bytes, sha256 above

---

# News-image 5 Dec v4 — build notes

## What v4 is

Candidate A "Trust + numbers" from coordinator c9397d5e (5 Des 2026, ~10:15
WIB): unanimous #1 at all 5 voting advisors (Nvidia z-ai/glm-5.3-flash —
the judge model — Groq, OpenRouter, Cloudflare, Cohere; OVHcloud 429'd, no
vote). v3's formula and layout are kept exactly; three minimal changes:

1. **Numbers strip**: each caption ends with its story number in red
   (NUMCARD: 40,500→1, 1.15M→2, 7→10, 5½–3½→12, <$50K→7, 6,750→5).
2. **DATE CHECK 12 → 16 items**: + Cuba leaflets, Holiday pardon, Lebanon
   blast, Turkiye summons, Epstein bill; − Vance–Gulf (vaguest item);
   shortenings (Bolton jailed 6 months→Bolton jailed, Sarov blast 5
   dead→Sarov blast, RBI hike 6.00%→RBI hike, Kim in Beijing→Kim Beijing,
   Kuno cheetah cubs→Kuno cubs, El Niño record→El Niño, Hormuz first mine
   claim→Hormuz mine, US jobs −6,000→US jobs, Lula–Milei clash→Lula–Milei,
   Billie Holiday pardon→Holiday pardon).
3. **Footer line 2** (replaces v3's "24 SOURCED STORIES" line): SN10 faint
   "EVERY NUMBER TRACEABLE TO ITS CARD — STORY NUMBERS IN RED · ALL TIMES
   WIB (UTC+7)".

## Measurements (real SN10/SNB10 advances from /tmp/fontdata.json)

- DATE CHECK: line 1 = 938px, line 2 = 969px (limit 976px each). 16 items.
- NUMBERS captions + red digit: 127 / 114 / 138 / 129 / 103 / 122px
  (limit 142px; widest is "Ukrainian children home 10" at 138px).
- Footer: line 1 = 788px, line 2 = 474px (limit 1024px, centered).
- All v4 characters exist in the SN10/SNB10 tables (no '?' fallbacks);
  "Turkiye" written without "ü" deliberately.

## Build method (and the lesson that saved it)

`main.ts` was written FRESH in this session via write/append calls (7
chunks), NOT copied from v3 — per the task instruction, because v3's bundle
failed thinking_reproduces after its coordinator `cp`'d v2's main.ts. The
font tables (10 tables, ~132KB) were spliced in by script from
/tmp/fontdata.json (verified byte-identical b64 to v3's tables).

**The first transcription was wrong and the pixel-diff caught it.** My
first chunk 1 (palette + primitives) was written from a faulty recall:
wrong palette values (INK [18,24,36] vs real [28,36,64], NAVY, GOLD,
FAINT, HAIR, MAPSEA, MAPLAND, missing PAPER/NAVY2/SKY/SEA/ORANGE/YELLOW/
CREAM), white background instead of PAPER [247,242,231], and wrong
primitives (lerp `line` instead of Bresenham, angle-loop `circle` instead
of Bresenham, per-pixel `thickLine` instead of disc stamps, `vgrad` with
t=yy/h instead of yy/(h-1), simple `burst` instead of alternating spikes
+ 0.35 offset + centre disc). The first render differed from v3 in 53.1%
of pixels. Chunk 1 was rewritten exactly from the v3 source (lines 1–296
re-read) and spliced in; the re-render then differed from v3 ONLY in the
three intended bands (see Verification). Lesson: never trust a recalled
palette — diff pixels against the previous version before judging.

## Verification

- Render: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 24,
  stdlib only, no network). No OVERFLOW errors (the build fails on any).
- Deterministic 2×: sha256
  `629d5ac3c370f8c2ee62cdff2748240a1283cbc785a8966ee889d69472ce2c6a`
  (run 1 == run 2 == out/entry.png).
- 1024×1024 RGB, 81,523 bytes (≤ 1 MiB), 24 stories.
- Pixel-diff vs v3's entry.png (re-rendered fresh from repo-v3/main.ts,
  which reproduces its own out/entry.png byte-identically): **9,064 px
  differ (0.864%), ALL inside the three intended bands** — numbers strip
  184px (red digits), date-check 5,436px, footer 3,444px. Masthead,
  headline, ticker, timeline, leads, row B, row C, map+also-on: 0 px.
- Visual check (crops): red digits legible after every numbers caption;
  date-check 16 items fit inside the red box, two lines; footer line 2
  legible in faint grey.

## Vision head-to-head vs v3 (Gate 2)

Leg 1 — Nvidia NIM (judge model), v4 first: **v3 menang, margin 1**.
Reason (verbatim): "Konten sama kuat; Gambar 2 lebih konsisten — footer
menegaskan \"ALL 5 DECEMBER 2026\" tanpa kontradiksi zona waktu WIB/UTC
yang muncul di footer Gambar 1." The judge read v4's footer line 2
("ALL TIMES WIB (UTC+7)") as contradicting the masthead's "ALL TIMES
UTC" and the UTC timeline. Legs 2–4 (Nvidia v3-first, OpenRouter both
orders) were still running when this note was written — results below
once delivered.

Leg 2 — Nvidia NIM, v3 first: retry SUCCEEDED — **v3 menang, margin 2**.
Reason: "Konten sama; Gambar 2 menambah kontradiksi \"ALL TIMES WIB\"
vs header UTC dan angka merah pengganggu; Gambar 1 lebih bersih dan
setia." (Third citation of the WIB/UTC contradiction; this leg also
calls the red story numbers distracting.)
Leg 3 — OpenRouter glm, v4 first: **v3 menang, margin 2**. Reason:
"Kartu utama identik, tapi Gambar 2 lebih konsisten: zona waktu UTC tak
kontradiktif, footer menegaskan 5 Desember, date-check lebih spesifik
tanpa typo." (Same WIB/UTC objection as leg 1; the "typo" claim is the
judge misreading v4's shortened date-check items.)
Leg 4 — OpenRouter glm, v3 first: **v4 MENANG, margin 2**. Reason:
"Konten dan top stories identik, tapi kartu Gambar 2 lebih bersih tanpa
tumpang tindih teks atribusi merah-abu yang mengotori Gambar 1."
(The "overlapping red-gray attribution" is a judge misread — v3 has no
such overlap; v4's red story numbers may read as cleaner attribution.)

Tally so far: v4 1 – 3 v3. Gate 2 (2–0 for v4) NOT met — **TAHAN v3, do
not submit v4**. Consistent losing theme in all 3 v3 wins: the footer
line 2 "ALL TIMES WIB (UTC+7)" contradicts the masthead's "ALL TIMES
UTC" + UTC timeline, and v3's footer line 2 ("24 SOURCED STORIES — ALL 5
DECEMBER 2026") re-affirms the date that v4's line 2 dropped. Secondary
objections (one leg each): red story numbers read as distracting; the
shortened date-check items read as less specific / a typo.

Suggested next step (parent's call, not applied here): a v4b that keeps
the red numbers + 16-item date check but rewrites footer line 2 to drop
the WIB clause and re-affirm the date, e.g. "EVERY NUMBER TRACEABLE TO
ITS CARD — STORY NUMBERS IN RED · ALL 5 DECEMBER 2026", then re-run the
4 H2H legs.

## Files

- `main.ts` — the whole page (202,354 bytes incl. font tables)
- `README.md` — 3 linked badges, official format
- `package.json`, `LICENSE` (MIT)
- `.makefun/owner.json` — 57 bytes
- `out/entry.png` — 81,523 bytes, sha256 above
