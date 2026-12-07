# Test Results — One-Line Memecoin Pitch

Run 8 Dec 2026, Node v24.22.1, from the package directory.

## Command

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45-out node main.ts
cmp entry.txt /tmp/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45-out/entry.txt
sha256sum entry.txt /tmp/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45-out/entry.txt
wc -c entry.txt .makefun/owner.json
grep -c "make.fun/badge" README.md
```

## Output (real)

```
wrote /tmp/u-ninetynine99-n-one-line-memecoin-pitch-49a12b45-out/entry.txt (153 chars, 155 bytes, cap 160)
cmp: identical
ed21a93682e039da5f133526f129dc936f7bf64dd9b11ea8dfe7aae840a62b39  entry.txt
ed21a93682e039da5f133526f129dc936f7bf64dd9b11ea8dfe7aae840a62b39  /tmp/...-out/entry.txt
155 entry.txt
 58 .makefun/owner.json
badges=3
output mode: 644
```

## Checks

- [x] Exit 0, output byte-identical to committed `entry.txt` (cmp + sha256 match)
- [x] 153 chars ≤ 160 cap; 155 bytes; exactly one line, one sentence; no trailing newline; no control chars
- [x] Markers present: RentDue / ($RENT) / stake it / auto-debits / never rugged
- [x] Output file mode 644 (world-readable)
- [x] `.makefun/owner.json` = 58 bytes
- [x] README badge count (`make.fun/badge`) = 3
