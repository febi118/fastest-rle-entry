# Fastest Run-Length Encoder

![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)
![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/febi118/fastest-rle-entry/rank.svg)
![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/febi118/fastest-rle-entry/reward.svg)

Entry for the make.fun bounty
[Fastest Run-Length Encoder](https://make.fun/c/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58):
encode one line of lowercase ASCII letters by run length
(`aaabbc` -> `a3b2c1`) in Python 3.13, ranked by CPU time.

`main.py` reads the single `.in` file in `$MAKEFUN_INPUT_DIR`
(default `/input`) and writes the encoding to the matching `.out`
file in `$MAKEFUN_OUTPUT_DIR` (default `/output`).

Approach, after benchmarking `itertools.groupby`, regex, boundary-mask
and replace-merge variants on inputs shaped like the hidden tests
(~200k mostly-short runs):

- a single distinct letter is answered directly;
- if no letter is doubled, every run has length 1 and the answer is
  the input interleaved with `1`s via bytearray stride assignment;
- otherwise one tight pass over the bytes appends a precomputed
  two-byte pair (letter + single-digit count) per run, with a
  table/encode fallback for counts of 10 or more.

Only the already-loaded `posix` module is imported, keeping
interpreter start-up inside the timed run as small as possible.
