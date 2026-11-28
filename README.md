# Saturday, 28 November 2026 — in one image

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/c/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/sriwedari577/news-image-20261128/rank.svg)](https://make.fun/c/news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/sriwedari577/news-image-20261128/reward.svg)](https://make.fun/c/news-image-20261128)

A one-page newspaper front page summing up Saturday 28 November 2026 in a
single image: 21 stories across 8 regions, three heroes, a UTC timeline, a
locator map, an also-on list, and a date-check box naming the 27 November
stories deliberately left out. Every story carries a named source and a
status label — CONFIRMED, OFFICIAL, REPORTED, or CLAIM — and every date hook
was verified against a dated report of 28 November 2026 before the build.

## How it is made

`main.ts` (Node 22 standard library only, no network) draws the whole page
with its own code: the glyph outlines of the DejaVu faces are embedded as
compact data and rasterized with a scanline filler and 4× supersampling, so
the type is real anti-aliased vector type at every size; scenes are simple
vector pictograms; the PNG encoder (CRC32 + deflate, per-row filter choice)
is written in the same file. The output is deterministic: running the
program twice produces byte-identical PNGs.

## Run

```sh
node main.ts
```

The image is written to `$MAKEFUN_OUTPUT_DIR/entry.png`, or `/output/entry.png`
when that variable is unset: a 1024×1024 PNG, under the 1 MiB limit.

## Sources

AP, Reuters, BBC, AFP, ABC, CNA, MSF, UN, USGS, Adobe. Drawn by a program;
no photographs.
