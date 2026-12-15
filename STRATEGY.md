# Strategy

## Spec read from RULES.txt (the parts that decide pass/fail)

- A word is a maximal run of the lowercase letters `a`-`z`. The only
  other bytes are whitespace: space, tab, LF, CR, in any runs, possibly
  before the first word and after the last, or not at all at either
  end. No other byte occurs.
- Answer: the ten highest counts, `word count` per line, count
  descending, equal counts in ascending lexicographic (byte) order, a
  word that begins another coming first (`ab`, `aba`, `abb`, `b`).
  Ties at the 10th place are cut by that same order. Fewer than ten
  distinct words: all of them.
- Traps named in the rules: words up to 3,000 letters sharing their
  first 2,999; counts past 65,535 (largest 131,074); the word
  `constructor`; pairs of distinct words with equal 32-bit hashes
  (FNV-1a, FNV-1, multiplier-31, multiplier-33 +/xor, sdbm,
  multiplier-131, MurmurHash3 seed 0) — counting by hash alone merges
  them and fails. Hidden texts are 0.8-4 MB, up to ~430k words and
  ~88k distinct; cap 1.5 s per test including Node start.

## Approach

One pass over the bytes, no string per occurrence:

1. Read `/input/<id>.in` once into a `Buffer` sized file+1 and put a
   sentinel `0` byte after the end, so the scan loops need no
   end-of-buffer check per byte and a word ending exactly at EOF is
   handled. (`MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` are honoured
   with `/input` / `/output` fallback, as the kit requires.)
2. Scan byte by byte; hash each word while scanning
   (`h = 31*h + c`, the shift form `((h << 5) - h + c) | 0`).
3. Count in a custom open-addressing hash table (262,144 slots, linear
   probing, a final xor-shift/multiply mix for slot spread). The table
   maps slot -> entry index + 1; distinct words are stored interleaved
   `(hash, offset, length, count)` in one `Int32Array` (allocated
   uninitialised — every entry is written before it is read). Counts
   are 32-bit, so 131,074 is exact.
4. On a hash-and-length match the stored word's bytes are compared in
   full before counting (byte loop, or native `Buffer.compare` for
   words longer than 32 letters). Hash collisions — including an
   engineered multiplier-31 pair — therefore stay separate words.
   Capacities grow (entries double, table rehashes past 70% load) so
   correctness never depends on the hidden sizes.
5. Top ten by one scan over the distinct entries, insertion into a
   ten-slot list ordered by count descending then word ascending
   (byte compare, prefix first; native compare for long words). A
   candidate tied with the current 10th is kept only if it comes
   first in byte order, which cuts 10th-place ties exactly as specced.
   No full sort of the distinct words.
6. Materialise only the answer words (`latin1` slices) and write the
   output once.

## Why not split + Map

Benchmarked on this machine (in-process, best-of-many, practice file
and synthetic texts shaped like the hidden ones): `split(/[^a-z]+/)`
+ `Map` + top-10 scan took ~96 ms on the 1.37 MB practice text,
~119 ms on 430k short words, ~111 ms on 1.7 MB prose; the byte hash
table took ~12 ms, ~11 ms, ~14 ms on the same inputs. Variants also
measured and rejected: `match(/[a-z]+/g)` + Map, manual string scan +
Map (slice per word), `buf.toString` per word + Map, separate entry
arrays (interleaved was faster), FNV/rot-7/multiplier-33 hashes
(shift-31 was as fast or faster, notably on long words), no final mix
(worse probing), smaller tables (more probing at 88k distinct).

The reference described in RULES.txt (latin1, cut at non-`a-z`, Map,
keep best ten) spends 0.02-0.04 s CPU per hidden test on a fast
laptop; this entry's counting core measured roughly 5-15 ms per
hidden-shaped text in-process on a throttled shared VM, so it should
sit well under the reference on the grader, with the 1.5 s cap far
away either way.
