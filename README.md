# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636) [![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/jawaddevisser-coder/makefun-micro-word-freq-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard) [![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/jawaddevisser-coder/makefun-micro-word-freq-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/leaderboard)

Entry for the make.fun bounty [Fastest Top-10 Word Frequency Sprint in Node](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636).

`main.ts` (Node 22, standard library only) reads the text from
`/input/<id>.in` and writes the ten most frequent words to
`/output/<id>.out`, one `word count` line each: highest count first,
equal counts in ascending lexicographic order, ties at the 10th place
cut by that same order.

Instead of splitting the text into strings and counting in a `Map`, it
reads the file once into a `Buffer` (with a sentinel byte at the end),
scans it byte by byte hashing each word as it goes, and counts in a
custom open-addressing hash table over the bytes — no string is
allocated per occurrence. Words are always compared in full on a hash
match, so hash collisions, 3,000-letter words, and counts past 65,535
are all handled exactly. The best ten are kept by a single scan over
the distinct words with insertion into a ten-slot list, never sorting
every distinct word.
