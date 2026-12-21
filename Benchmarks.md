# Benchmarks

Reproducible comparison of loly against the original lolz v22c4b binaries
(`lolz_x64.exe` under Wine as encoder oracle; `cls-lolz_x64.exe` as original decoder).
The full methodology, machine info, per-file tables, commands and caveats are in
[`docs/BENCHMARKS.md`](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md);
the scripts are in [`tools/bench/`](https://github.com/YadeWira/loly/blob/main/tools/bench).

Run:

```sh
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --no-oracle
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --oracle   # slow: Wine
```

## Current results (2026-12-21)

Corpus: 35 cases — 28 committed fixture inputs + 7 generated inputs (1–4 MiB text,
mixed, zero, repeat, random) — 14.3 MB total. Four loly variants (`--level 1/3/5`,
level 3 `--detect=off`) and 5 original packer variants on a curated 13-case subset
(30 oracle packs). All 140 loly encodes/decodes were byte-exact; the original decoder
accepted 28/28 checked loly streams (7 cases × 4 variants); 32/32 original streams
decoded byte-exact by both decoders.

### Aggregate size (35 cases)

| encoder | stream bytes | ratio |
|---|---:|---:|
| loly `--level 1` | — | 25.62 % |
| loly `--level 3` | — | 24.69 % |
| loly `--level 5` | — | 24.14 % |
| loly `--level 3 --detect=off` | — | 25.43 % |

L5 is 5.76 % smaller than L1 and 2.22 % smaller than L3; disabling detection costs
+2.98 % bytes.

### Paired vs original (13 cases, original `-mt1 -d16m`)

| loly variant | stream bytes vs original |
|---|---:|
| `--level 1` | +5.68 % |
| `--level 3` | +4.51 % |
| `--level 5` | +2.69 % |
| `--level 3 --detect=off` | +7.82 % |

Per-case L3/L5 is smaller/equal/larger 7/1/5. Biggest wins: `fix_structured_64k` −36.8 %,
`fix_raw32_64k` −32.9 %. Biggest losses: `gen_text_1m` (+11.3 % L3, +5.5 % L5),
`fix_dxt1_32k` (+10.3 %), `gen_mixed_1m` (+4.9 %).

### Speed

- Encode totals (35 cases): L1 9.06 s, L3 55.88 s, L5 182.00 s, detect-off 49.98 s.
  On the 13-case subset: L1 4.32 s, L3 29.43 s, L5 84.28 s (whole 35-case L5 is slower
  than the original packer's 94.63 s for the subset; the original timing includes Wine
  startup).
- Decode: loly mean 69–82 ms across the 35 cases (4 MiB mixed ~0.51 s), versus original
  oracle under Wine mean ~4.39 s (mostly Wine overhead). Pure native comparison is not
  possible on this host.

### Caveats

- The benchmark snapshot predates Wave 10 multithreading; current `main` adds
  `--threads=N` (mtt0 per-thread streams, mtt1 parallel blocks). Quick `--threads 4`:
  ratio 0.7183 (mtt0 model-reset tradeoff); full `--threads 4`: 0.1957. Re-measure at the
  encoder release.
- Small/synthetic corpus and shared-host load; Wine startup dominates oracle timings;
  timing runs use `--no-verify --no-sync`.
- `ldmf` is on in presets 3–5 in the benchmark snapshot; blob overhead on tiny inputs can
  exceed savings (full corpus ~+790 B with ldmf on vs off); on large repeats it wins
  big (21 MiB repeat: 1.06 MB at L3 vs 2.11 MB ldmf off).
- Later releases with multithreading and extra tuning will need re-measurement; update
  this page at each release.
