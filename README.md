# PNG Squeeze — Smallest Lossless PNG

[![PNG Squeeze bounty](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/yannyonn94/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/yannyonn94/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A pure Node.js (no dependencies, no install) lossless PNG encoder that
rewrites each 1280×720 screenshot as the smallest valid PNG it can, inside
the 60-second wall for the whole 8-image set. Entry for the
[make.fun PNG Squeeze bounty](https://make.fun/bounty/png-squeeze-01-run-20261127).

## How it works

`main.ts` (single file, plain JavaScript in `.ts`) reads each input PNG with
its own decoder, then re-encodes it from scratch:

- **Colour-form reduction** — per image it tries palette (≤ 256 colours,
  count- and luminance-ordered, transparent entries first with a trimmed
  `tRNS`), greyscale, greyscale+alpha, RGB and RGBA, keeping whichever
  form compresses smallest.
- **Filter search** — per scanline it tries fixed filters (None, Sub, Up,
  Average, Paeth) plus two adaptive schemes (`minsum`, which picks the
  filter minimising the sum of absolute byte values, and `pairs`, which
  scores adjacent-row pairs) and a brute-force per-row deflate probe.
  Candidates are ranked by a real level-6 deflate probe — a level-1 probe
  was measured to rank filters backwards.
- **Two deflate engines** — Node's zlib at level 9 (strategies 0 and 1)
  competes against a hand-written optimal-parsing deflate: hash-chain LZ77
  + forward dynamic-programming parse + bounded package-merge
  length-limited Huffman codes, emitted in 256 KiB dynamic-Huffman blocks.
  The optimal parser tries the Pareto knees of the per-length
  best-distance step function (zopfli-style sublen) on smaller streams,
  where it buys the most points per second, and a third cost-refinement
  iteration of the classic best/longest-match parse on larger streams.
  The smaller total (IDAT + palette chunks + PNG overhead) wins.
- **Deterministic** — all budgets are by amount of work, never by the
  clock, so two runs are byte-identical.

## Practice-set result

| instance | theme | bytes | scale | points |
|----------|-------|-------|-------|--------|
| i001 | flat  | 12,496  | 13,547  | 718.4 |
| i002 | rich  | 52,273  | 55,063  | 700.4 |
| i003 | alpha | 101,880 | 107,892 | 703.8 |
| i004 | grey  | 101,594 | 110,521 | 720.5 |
| i005 | flat  | 16,552  | 18,669  | 742.3 |
| i006 | rich  | 173,543 | 185,295 | 708.9 |
| i007 | alpha | 60,890  | 64,285  | 701.9 |
| i008 | grey  | 24,900  | 26,807  | 714.1 |

**Total practice score: 713,787** (house baseline fixed-paeth: 420,399),
all 8 pixels exact, whole set in ~37 s on this machine — inside the 60 s
wall with margin.

## Usage

```sh
MAKEFUN_INPUT_DIR=<dir with i001..i008/image.png> \
MAKEFUN_OUTPUT_DIR=<output dir> \
node main.ts
```

The program writes `<output>/<id>/image.png` for every input directory.
It needs only Node 22 and the standard library.

## License

MIT — see [LICENSE](LICENSE).
