# png-squeeze-01-run-20261127 — "Squeeze screenshots into the smallest PNG"

Lossless PNG re-encoder for 1280×720 RGBA screenshots. One program (`main.ts`,
Node 22, standard library only) answers all 8 instances of a set in one run.

## How it works

1. **Decode** the stored input PNG (own decoder: chunk parsing, inflate, all five
   un-filters, colour types 0/2/3/4/6).
2. **Analyse** each image: opaque? grey? at most 256 colours? a single fully
   transparent value?
3. **Try every colour form that holds it exactly**: palette (by count and by
   luminance, transparent entries first so tRNS stays short), grey / grey+alpha,
   RGB / RGBA, with a tRNS key when there is one transparent value and every
   other pixel is opaque.
4. **Try the filter choices per form**: one fixed filter per row (None, Paeth),
   or per-row by the minimum-sum heuristic or by brute force (each of the five
   filters weighed by a level-1 zlib trial on the row after the previous 32 KiB).
5. **Weigh each choice** by zlib level 6, keep the smallest (IDAT + PLTE + tRNS
   overhead), then re-deflate the winner at level 9. No clock reads, no
   environment-dependent choices: two runs write the same bytes.

## Practice-set results (kit scorer, `program/scorer/score.ts`)

| instance | theme | scale bytes | my bytes | points |
|----------|-------|-------------|----------|--------|
| i001 | flat | 13,547 | 12,496 | 718.4 |
| i002 | rich | 55,063 | 52,273 | 700.4 |
| i003 | alpha | 107,892 | 108,156 | 664.3 |
| i004 | grey | 110,521 | 106,248 | 690.3 |
| i005 | flat | 18,669 | 16,552 | 742.3 |
| i006 | rich | 185,295 | 178,840 | 671.7 |
| i007 | alpha | 64,285 | 60,890 | 701.9 |
| i008 | grey | 26,807 | 24,900 | 714.1 |

**Practice score: 700,415 / 1,000,000** (house baseline fixed-paeth: 420,399 on
the same set — measured with the kit's own baseline + scorer). All 8 instances
answered in format, deterministic (two runs byte-identical).

Wall time on this VM: ~10–17 s for the whole set (user time ~9.7 s), inside
the 60 s budget.

## What was tried and dropped

- Z_FILTERED as a second level-9 trial: only ever won on 1 of 8 images
  (~2% there), while doubling final-deflate cost — dropped.
- Screening only minsum/brute and brute trials only over None/Up/Paeth: saved
  ~2 s but cost ~29,000 points (i007 alone fell 701.9 → 548.2) — reverted.
- Brute-force trials at zlib level 4 → level 1: same ranking, far cheaper.
