# Check — local grader-style verification

Entry: `fridge-3am-text` for bounty
`u-jackxyz72-the-fridge-texts-at-3am-9738c6be`
("The Fridge Texts at 3AM").

## Gate

`/output/entry.txt` must be UTF-8 text of 1–160 characters, not only
white space.

## Output line

> you only come to me at 3am, barefoot, eating shredded cheese from the bag like a raccoon with a mortgage.

105 characters (106 bytes with the trailing newline) — inside the gate.

## How it was tested

Grader-style, twice:

- `main.py` copied to a read-only directory (mode 555, file 444),
  so the beside-the-script fallback cannot write there.
- Run as user `nobody`, working directory `/`, with the grader's
  flags: `python3 -P -s main.py`.
- `MAKEFUN_OUTPUT_DIR` pointed at a fresh writable directory per run.

Results:

- Run 1: exit 0, `entry.txt` written (106 bytes).
- Run 2: exit 0, `entry.txt` written (106 bytes).
- `cmp` between the two outputs: identical, byte for byte.
- Gate assertion on the output: 105 non-newline characters,
  1 ≤ 105 ≤ 160, not white space only — pass.

The program is standard-library only (`os`), writes to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, then `/output/entry.txt`, then
beside the script, and swallows `OSError` per location so a
read-only path never fails the run.
