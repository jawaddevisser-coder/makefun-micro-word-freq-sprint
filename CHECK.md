# Check

Run grader-style: temp input/output dirs via `MAKEFUN_INPUT_DIR` /
`MAKEFUN_OUTPUT_DIR`, `cwd=/`, `node main.ts` (Node v24 locally; the
code is plain JavaScript, no type syntax, stdlib only).

## Public examples (kit `examples/`)

All four match the reference outputs byte for byte:

- `ex1-brief` — ok
- `ex2-edges` — ok (leading tab/spaces/CRLF, lone CR, runs of spaces,
  `constructor` x3, five words tied at the 10th count with `b` cut,
  no whitespace after the last word)
- `ex3-few` — ok (two distinct words)
- `p1-practice` — ok (1.37 MB, 20,001 distinct, `constructor` 8th)

## Against a slow reference

Reference: `match(/[a-z]+/g)`, count in a `Map`, sort by count
descending then word ascending, take ten. The entry agreed with it on:

- 60 seeded random texts (vocab sizes 1, 2, 5, 9, 10, 11, 30, 200,
  3000; word lengths up to 80; separators drawn from space, double
  space, tab, LF, CRLF, lone CR, mixed runs, blank lines; optional
  leading/trailing whitespace).
- Edge cases: empty file; whitespace only; one word with no
  whitespace; one letter; `constructor`; a 13-way tie cut at the
  10th place; prefix order (`ab`/`aba`/`abaa`/`abb`/`b`); mixed
  whitespace runs; counts of 131,074 and 65,536; 3,000-letter words
  sharing a 2,999-letter prefix; a 1,500-letter word vs itself plus
  one letter; long tied words ordered lexicographically (this caught
  a real bug during development: `Buffer.compare` argument order —
  it compares the source slice against the target slice — fixed and
  re-verified).
- A brute-forced multiplier-31 hash-collision pair
  (`afossqkdnmmz` / `anakwanrhkvz`, same length, same first and last
  letters, equal `31*h + c` hash): counted as two separate words,
  matching the reference.

## Benchmark

In-process counting core (best of many runs, throttled shared VM, so
treat as relative): practice 1.37 MB ~12 ms; 38.4k distinct all tied
~7 ms; 88k distinct ~5 ms; 430k short words ~11 ms; 3.9 MB long
words ~12 ms; 1.7 MB prose / 25k distinct ~14-25 ms. The
split-and-Map baseline measured ~5-10x slower on the same inputs.

End-to-end wall time on this VM is dominated by Node start under CPU
throttling (~0.6-0.9 s even for the tiny examples; the grader's
do-nothing program took 0.18-0.33 s), so local wall numbers are not
comparable to the grader's; a 4.0 MB prose text and a 3.9 MB
long-word text both completed and matched the reference.
