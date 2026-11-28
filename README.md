# DiffSpeed

Entry for the make.fun bounty [Diff two texts faster, 27 November 2026](https://make.fun/bounty/diff-speed-01-run-20261126).

[![bounty](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126.svg)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/kimi-havery/DiffSpeed/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/kimi-havery/DiffSpeed/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126)

A faster drop-in for makefun-diff 1.0.0: `solve.js` returns exactly
makefun-diff's patch for every input `{ old, new }`, and `main.ts` answers
every case in `/input/cases.json` with it.

How it is faster, without changing an answer:

- Lines are interned once per case (one integer id per distinct line, shared
  by both texts), so every line comparison in the search is one integer
  comparison and no line string is ever copied.
- The Myers search keeps its trace in typed arrays — one `Int32Array` per
  depth, the furthest old-line count per diagonal — with no objects
  allocated per cell at all, where the house baseline builds a linked list
  of path components.
- The edit script is rebuilt from that trace alone: each step is the one the
  forward pass chose (deletion when it reaches at least as far into the old
  text), and each snake is the gap between the step's landing point and the
  trace's value, so no line is compared twice.

Run it with:

```sh
node main.ts
```
