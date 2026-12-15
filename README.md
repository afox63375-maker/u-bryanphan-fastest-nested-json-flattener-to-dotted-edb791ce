[![make.fun · u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![rank](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/afox63375-maker/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![reward](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/afox63375-maker/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)

# Path-Trie JSON Flattener: Sparse Comma-Run CSV Rows

Flattens a JSON array of nested objects into one dotted-column CSV table,
built for least CPU time under make.fun's byte-for-byte grading.

## How it works

- One `JSON.parse` of the whole input; no scanner, no second pass over text.
- Every row is walked through a **path trie**: one node per key segment,
  caching its full dotted path and its column index. Repeated shapes
  (the common case) never rebuild path strings or re-hash full column
  names — each key is one lookup in its parent node's child map.
- All maps are null-prototype objects, so keys like `__proto__` and
  `constructor` are ordinary data. A dotted key (`"a.b"`) and the same
  nested path (`a` → `b`) meet in one column through a path map.
- Cells are CSV-escaped exactly once, during the walk: quoted only when
  they hold a comma, a double quote, LF or CR, with inner quotes doubled.
  Arrays stay compact `JSON.stringify` text; numbers use their
  `JSON.stringify` form; `null` and `""` register a column but store no
  cell, and an empty object contributes nothing.
- Rows are kept **sparse** (flat column/cell pairs). Once the header is
  sorted with JavaScript's default UTF-16 string order, each row's pairs
  are remapped to header positions and insertion-sorted in place (rows
  hold few cells; this measured faster than pair-array `Array.sort` and
  than dense join, even on dense tables), then emitted as comma runs
  between its filled positions — wide sparse tables never materialise
  hundreds of empty strings per row.
- Output is written in pieces (flushed every ~16 KB) instead of building
  one giant string, and every line, including the last, ends with LF.

The design was chosen by benchmarking variants (path trie vs flat path
concatenation vs per-row maps; sparse comma-runs vs dense join vs
adaptive; insertion sort vs pair sort; whole-string vs chunked writes;
regex vs `indexOf` quoting checks; `Object.keys` vs `for…in`) on
synthetic data modelled on the hidden tests — log, wide-sparse, arrays,
deep nesting, text, numbers, users, long values, mixed shapes and a
practice-like table — with every variant checked byte-for-byte against
an independent naive oracle.

## Run

Node.js 22, standard library only:

```sh
node main.ts
```

It reads the single file in `$MAKEFUN_INPUT_DIR` (fallback `/input`) and
writes the matching `.out` file in `$MAKEFUN_OUTPUT_DIR` (fallback
`/output`).
