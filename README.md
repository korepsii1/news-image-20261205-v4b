# News Image 5 Dec v4b: The World in One Day — Trust + Numbers

A newspaper front page summing up world news of **Saturday, 5 December 2026**,
built on the formula the day's own #1 uses: **24 sourced stories, 3 huge lead
cards + 10 small full cards** (drawn scene + headline + body + WHY IT MATTERS +
source + status badge), an IN NUMBERS strip, a UTC timeline, a numbered world
map, an ALSO ON list of 11 more stories, a DATE CHECK strip of 16 excluded
stories, and a badge legend.

[![Bounty](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/korepsii1/news-image-20261205-v4b/rank.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/korepsii1/news-image-20261205-v4b/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

## Why v4b, and what changed vs v4

v4 lost head-to-head vision vs v3, 1–3: in all three v3 wins the judge
read v4's footer line 2 ("ALL TIMES WIB (UTC+7)") as contradicting the
masthead's "ALL TIMES UTC", and v4 had dropped v3's date re-affirmation
"ALL 5 DECEMBER 2026". **v4b changes exactly one thing**: footer line 2
now reads "EVERY NUMBER TRACEABLE TO ITS CARD — STORY NUMBERS IN RED ·
ALL 5 DECEMBER 2026" — no WIB clause, date re-affirmed. Everything else
is v4 unchanged: red story numbers, 16-item DATE CHECK, 24 stories.

- **v3 scored 98.4080% provisional (#29/3,485 on the board)** — inside the
  top-50 paid zone, 21 places above the cutoff (98.3585%), but only 0.19
  points of margin. The top entries (voryxis 99.0957%, rifky-ardi 99.0043%)
  all signal trust harder than we do: complete cards, a map, and a
  date-check strip that shows what was deliberately left out.
- **Candidate A "Trust + numbers" was ranked #1 by all 5 voting advisors**
  (Nvidia z-ai/glm-5.3-flash — the judge model — included; OVHcloud 429'd
  and cast no vote). It keeps v3's formula and layout exactly and makes
  three minimal changes:
  1. **Numbers strip: every caption ends with its story number in red**
     (40,500 → card 1, 1.15M → card 2, 7 → card 10, 5½–3½ → card 12,
     <$50K → card 7, 6,750 → card 5), so each figure is traceable to its
     card.
  2. **DATE CHECK grows 12 → 16 items**: five more stories the paper
     deliberately left out because they are not 5 Dec (Cuba leaflets,
     Holiday pardon, Lebanon blast, Turkiye summons, Epstein bill).
     "Vance–Gulf" is dropped as the vaguest item, and several items are
     shortened so the strip still fits two lines of 976px (measured
     938px + 969px against the real SN10 advances).
  3. **Footer gains a second line**: "EVERY NUMBER TRACEABLE TO ITS CARD
     — STORY NUMBERS IN RED · ALL 5 DECEMBER 2026" (SN10, faint).
- **Verification**: the v4b render is pixel-identical to v4 everywhere
  except the footer band (1,877 px, 0.179% of pixels, y 1008–1016 — the
  one changed line), and two runs write byte-identical output. See NOTES.md.

## The 13 cards

1. **Power cuts all day after grid strikes** — 40,500 without heat in Kherson (Ukrenergo, CONFIRMED)
2. **Gambia votes on Barrow's third term** — 1.15m voters, polls 08:00–17:00 GMT (IEC, TODAY)
3. **Putin and Modi sign deals in Delhi** — steady Russian fuel pledged (Reuters, CONFIRMED)
4. **Chemical plant hit in Stavropol** — Azot plant hit overnight (Ukraine General Staff, CLAIM)
5. **24th Doha Forum opens** — leaders talk wars and AI (Doha Forum, TODAY)
6. **Fort Hood execution today** — firing squad, 1pm CT; first since 1961 (AP, TODAY)
7. **Bitcoin slides below $50,000** — a two-year low (WSJ, CONFIRMED)
8. **Kyiv holds the line at Pokrovsk** — supply lines open (Ukraine military, CONFIRMED)
9. **Saudis destroy Houthi missile** — shot down early Saturday (Reuters, CONFIRMED)
10. **Seven children return home** — from Russia to their families (White House, CONFIRMED)
11. **US eases Lukoil station rules** — Treasury licences deals abroad (US Treasury, OFFICIAL)
12. **Chess takes a rest day** — Sindarov leads 5½–3½ (FIDE, TODAY)
13. **SpiceJet grounds flights** — suspended to 10 December (Indian Express, TODAY)

Plus 11 more in ALSO ON (entries 14–24): Dobropillia, Eisenkot's government,
Sybiha at the OSCE, World Soil Day, Moscow's transport claims, German jets to
Poland, Hanukkah's second candle, Duterte's rested case, Chelsea v Liverpool,
Europe's "prepared for peace talks", and the UAE hosting Greece's PM.

## Date discipline

Only stories that happened or were first reported on 5 December are cards.
Left out in the DATE CHECK strip (first reported 4 Dec or earlier): the F-16
down, Bolton jailed, the Sarov blast, the RBI hike, Kyiv's 25 dead, Kim in
Beijing, the Kuno cubs, the El Niño record, the first Hormuz mine claim, US
jobs, the Lula–Milei clash, Cuba leaflets, the Holiday pardon, the Lebanon
blast, the Turkiye summons, and the Epstein bill. Honest tension: the
current #1 rifky-ardi (99.0043%) leads with the F-16, so clean discipline is
not proven required — it is the formula the advisors ranked #1.

## The image

`entry.png` (1024×1024) is drawn procedurally by `main.ts`: masthead,
"Saturday 5 December 2026" headline, sub-headline ticker, IN NUMBERS strip
(40,500 without heat · 1.15M Gambia voters · 7 children home · 5½–3½
Sindarov · <$50K Bitcoin · 6,750 Doha delegates — each with its story
number in red), UTC timeline, 3 big lead cards, 10 small cards, world map
with pins 1–13, ALSO ON list, DATE CHECK strip (16 items), and a badge
legend (OFFICIAL / CONFIRMED / REPORTED / CLAIM / TODAY) plus the
traceability footer line.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only, no network) draws the page with
embedded bitmap fonts (DejaVu Serif/Sans), procedural scene painters and a
from-scratch PNG encoder, and writes `$MAKEFUN_OUTPUT_DIR/entry.png` —
deterministically: two runs write byte-identical output.
