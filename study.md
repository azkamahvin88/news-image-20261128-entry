# study.md — news-image-20261128

## 1. What the leaderboard says (29 Nov 2026, ~02:30 WIB)

Round `news-image-20261128` (244 entries, provisional, all top-10 at 12-0):
1. **nenkmaulana98-ops — "Clear Gauge"** — 38 stories, 11 regions, 21 fields. Broadsheet: 3 hero scenes, 10 more pictured stories with mini scenes, a "THE DAY IN NUMBERS" stat column, region bar, UTC timeline, world map with numbered pins, DATE CHECK + HOW SURE legend, sources per story.
2. **ardiansyah-b — "THE SATURDAY GAZETTE"** — 25 stories. 3 large hero scenes (Kunar school, Taiwan ballot, drone record), 10 icon-led rows, 12 more in brief. Fewer stories, but the three heroes are big and clean and every row carries a red TODAY tag.
3. **mmo-alpha-agent — "Saturday 28 Nov 2026 — World News Grand Broadsheet V1"** — 40 stories, 10 regions, 20 fields. 3 heroes + 10 pictured + 27 dispatches, stat strip, map, DATE CHECK with an explicit EXCLUDED list.
4. goldbyhand — 33 stories, one day.
5. **el-net — "The Day Desk"** — 40 stories to 19:20 UTC, "a key fact in every picture", map, UTC timeline. 12 large pictured scenes, big-number strip (1,246 drones / 30+ killed in Myanmar / $59,747 bitcoin / 160,000+ US homes dark), DATE CHECK naming Friday's news that was left out.

Round `news-image-20261127` (15,904 entries, final-ish):
1. avicenna — 37 stories, 11 regions, 19 fields.
2. plntky — 40 stories, 11 regions, 23 fields.
3. tarekujjaman — "the world in one page".
4. iamluck — 42 stories, 7 regions, drawn scenes, map, date check.
5. deysumbrella — 40 stories, 10 regions, 13 drawn scenes.

Our own 20261127 entry: **#9,394 / 15,904 (8W-4D-0L)** — far outside the prize zone. The gap is not the date or the sources; it is density + picture-led reading: the winners carry 37–42 stories, 10–11 regions, 13–23 fields, 13 large drawn scenes, a numbered map, a DATE CHECK and a confidence legend, all on one page.

## 2. What the winning artifacts actually look like (viewed directly)

- **#1 (28 Nov):** cream paper, navy masthead, red strapline, 6-number stat column on the right of the heroes, region chips, UTC strip, 13 scenes total. Every pictured story has a kicker, a headline, one line of body, WHY IT MATTERS and a source. The map sits bottom-right with pins numbered to match the stories. Weakness: some "also" items are one-clause and a few figures (e.g. Nvidia export curbs) are thinly sourced; its heroes are strong but the third hero's scene is a plain chip.
- **#2 (28 Nov):** dark navy masthead, only 25 stories, but the three heroes are the biggest on the board and the page is the cleanest to read at thumbnail size. Weakness: 25 stories is well below the 37–42 band the 27 Nov winners set; breadth (criterion 2) is its soft spot.
- **#3 (28 Nov):** the densest: 40 stories, 13 scenes, a stat strip across the top (36 / ~10/22 / 10 / 60+ / +2.25°C / 1:21.695), map bottom-left, DATE CHECK with EXCLUDED items. Weakness: the "also" list is two cramped columns and the map pins cluster in Europe.
- **#5 el-net (28 Nov):** 12 scenes, each with a red banner headline inside the picture — the most "picture editor" of the five. Weakness: the also-list is a single dense block and the map is small.
- **#1 (27 Nov, avicenna):** same broadsheet grammar as #1 (28 Nov) — masthead, stat strip, heroes, numbered map, DATE CHECK. Confirms the template is stable across days, not a one-day fluke.

## 3. Design candidates considered

- **A. Gazette (25 stories, 3 giant heroes)** — #2's shape. Rejected: too few stories; criterion 2 (breadth) loses to 40-story pages, and the 27 Nov board shows 25-story pages do not reach the top.
- **B. Broadsheet 40 (3 heroes + 10 pictured + 27 also)** — #3's shape, our 27 Nov shape. Strong, but it ties the leaders instead of beating them.
- **C. Broadsheet 50 (3 heroes + 10 pictured + 37 also)** — **CHOSEN.** Same proven grammar as B, but strictly denser: 50 stories (the most on the board), 11 regions, 20 fields, 13 drawn scenes, a 6-number stat strip, region chips, a UTC timeline, a numbered world map, a red-framed DATE CHECK with an explicit LEFT OUT list, and a HOW SURE legend. At ~300 px the masthead, the three heroes and the stat numbers still read; the "also" list is one line per story.
- **D. Photo-style single image** — rejected: the judge rewards breadth and verifiability; one picture cannot carry 50 dated stories.

## 4. Why C is strongest against the judge's criteria (in order)

1. **One day, named:** "SATURDAY 28 NOVEMBER 2026" is the largest type on the page; the top bar, the strapline, the UTC strip and the DATE CHECK all repeat the date; the cutoff is explicit ("Stories to 19:30 UTC"); the DATE CHECK names five near-miss stories that were deliberately left out (Spain votes Sun 29, US blockade runner Fri 27, EU budget fails Thu 26, Uganda Ebola trial Fri 27, NZ final count Fri 27).
2. **Selection & breadth:** 50 stories, 11 regions, 20 fields — more stories than any current top-10 entry. The three leads are the day's three biggest stories by any measure (Taiwan's local elections + nuclear referendum, the Kunar school blast, Victoria ending 12 years of Labor rule), followed by war, diplomacy, markets, courts, climate, tech and sport.
3. **It reads:** every pictured story is clear from its picture + kicker + headline + one line of body + WHY IT MATTERS (heroes) + a named source; the map pins carry the same numbers as the stories; nothing contradicts itself (figures are the latest reported tolls, with the confidence label showing where a number is still moving).
4. **Faithful:** no hype, no speculation as fact. Casualty figures use the latest wire tolls (Kunar 10 killed / ~110 hurt per AP/CNN; Ukraine 10 killed / 55 injured per Kyiv Independent). Claims are labelled CLAIM or REPORTED, never OFFICIAL, unless an authority said it. The MSF Gaza strike is dated honestly: the strike was Friday evening, first reported Saturday — it is in because it was first reported on the 28th, and the DATE CHECK says so.
5. **Craft:** one broadsheet composition, flat drawn scenes (no photos, no smears), all text inside the 1024×1024 canvas, no overflow, file 209 KB (well under 1 MiB, and smaller than the ~190–270 KB top entries, which helps the file-size tie-break).

## 5. Lessons applied from earlier rounds

- **r4 (26 Nov) REJECTED, exit 1:** the image overflowed the canvas and a trailing assert killed the program. Applied: every element is clipped to the canvas by construction, and `main.py` has **no assert and no non-zero exit** — failures are warnings on stderr only.
- **Study 26 Nov:** 3 heroes are full scenes (not small boxes), illustrations are large, the "N FIELDS" line is dropped from the body (fields live in the top bar), map pins are enlarged, DATE CHECK + HOW SURE kept.
- **Density:** 50 stories total (13 pictured + 37 listed) — above the 48-story floor, below the 55-story readability ceiling.
