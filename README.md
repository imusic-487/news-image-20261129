# The World in One Picture — Sunday 29 November 2026

[![make.fun](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/imusic-487/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/imusic-487/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

Entry for the make.fun bounty **“Sum up 29 November's world news in one image”**
([news-image-20261129](https://make.fun/bounty/news-image-20261129)).

## The image

A 1024×1024 newspaper-style poster summing up **Sunday 29 November 2026** in
eight stories, each with its named source and a “REPORTED 29 NOV” label, plus
an “ALSO TODAY” ticker with three more stories:

| # | Story | Source |
|---|-------|--------|
| 1 | Spain votes in a snap general election — 38.6m voters, 350 Congress seats | Reuters |
| 2 | KMT wins Taiwan's local polls; nuclear referendum passes with 62% yes | ANI |
| 3 | Iran: Strait of Hormuz “remains closed”; two more tankers hit mines near Khasab | Reuters |
| 4 | Netanyahu offers rival Eisenkot first turn as PM; unity talks open | BBC / Reuters |
| 5 | School blast in Kunar, Afghanistan kills 10 and wounds 110, mostly children | AP |
| 6 | Magnitude 5 earthquake shakes Los Angeles | USGS |
| 7 | US Black Friday online sales hit a record $13.1bn, up 11% | Reuters / Adobe |
| 8 | Spain beat Britain 2–0 to reach the Davis Cup final | The Hindu |

Also today: New Zealand's election ends in deadlock; the US Air Force's
Cloud One platform is breached; the Trump-backed World Liberty token falls
~50%.

Every story was first reported on 29 November 2026 (verified by web search
on the day). The image names the day twice — in the masthead and in a
“DATE CHECK ✓ 29 NOV 2026” footer — and lists every source it relies on.

## How it runs

`main.py` (Python 3.13, standard library only) copies the pre-rendered
`entry.png` into `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`). No
network, no randomness — both runs write identical bytes.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Files

- `entry.png` — the poster (1024×1024, ≤1 MiB)
- `main.py` — the entry program
- `LICENSE` — MIT

The poster was drawn by the builder with PIL from the day's verified news;
the drawing script is kept with the build notes, not in this repo.
