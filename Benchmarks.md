# Benchmarks

Reproducible comparison of loly against the original lolz v22c4b binaries
(`lolz_x64.exe` under Wine as encoder oracle; `cls-lolz_x64.exe` as original decoder).
Full methodology, environment, per-file tables, commands and caveats are in
[`docs/BENCHMARKS.md`](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md);
scripts are in [`tools/bench/`](https://github.com/YadeWira/loly/blob/main/tools/bench).

```sh
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --no-oracle
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --oracle   # slow: Wine
```

## Current results (refreshed 2026-12-21, Wave 11)

Snapshot: `build/loly` during Wave 11 at commit `d3d19d8`; the detailed campaign below is
the v0.2.0 baseline. In 0.3.0, WP38 encoder tuning improves the encoder harness corpora
(quick 0.70898 → 0.70851, full 0.18547 → 0.18524, 0 regressions, ~1.2x encode time) and
WP39 decoder hot paths speed up large-stream decode ~2.3x–4.4x with identical output; the
35-case benchmark tables here were not re-run for 0.3.0 yet. Host: Xeon E5-2697A v4, 64 logical CPUs, 157 GiB RAM, Linux
6.12; load ~16–18; Wine 10.0. Corpus: 35 cases (28 committed fixture inputs + 7 generated
1–4 MiB), 14,315,909 B. All 245 loly encodes/decodes were byte-exact; 32/32 original
streams decoded by both; **49/49 original-decoder acceptance checks** passed (7 cases × 7
variants).

### Aggregate size (35 cases)

| encoder | stream bytes | ratio | encode | decode |
|---|---:|---:|---:|---:|
| loly `--level 1` (`--threads 1`) | 3,667,390 | 25.618 % | 3.20 s | 1.32 s |
| loly `--level 3` (`--threads 1`) | 3,534,681 | 24.691 % | 23.66 s | 1.41 s |
| loly `--level 5` (`--threads 1`) | 3,456,249 | 24.143 % | 85.83 s | 1.42 s |
| loly L3 `--detect=off` | 3,640,124 | 25.427 % | 20.29 s | — |
| loly L3 `--ldmf=off` | 3,534,278 | 24.688 % | — | — |
| loly L3 `--threads 4` (mtt0) | 3,577,580 | 24.990 % | 8.05 s | 2.06 s |
| loly L3 `--lmode=1 --threads 4` (mtt1) | 3,534,270 | 24.688 % | 24.55 s | — |

Turning detection off costs +2.98 % bytes; ldmf blobs add 12 B/stream on this small corpus
(inputs ≤4 MiB do not exceed the 16 MiB dict, so no long matches). `--threads 4` mtt0 is
2.94× faster to encode (3.3–3.6× on 4 MiB text/mixed at +0.4–1.0 % size; tiny files pay
model-reset penalties). Default mtt1 block resolution yields one block on this corpus
(no parallel gain); with `--block-size=2M`, 4 MiB inputs give 1.49–1.92× speedup with
identical t1/t4 bytes.

### Paired vs original (13 cases, original `-mt1 -d16m`)

| loly variant | stream bytes vs original |
|---|---:|
| `--level 1` | +5.68 % |
| `--level 3` | +4.51 % |
| `--level 5` | +2.69 % |
| `--level 3 --detect=off` | +7.82 % |
| `--level 3 --lmode=1` | +4.50 % |
| `--level 3 --threads 4` | +6.06 % |

L3 wins/ties/loses 7/1/5 per case (ldmf-off 8/0/5). Biggest wins: `structured_64k` −36.8 %,
`raw32_64k` −32.9 %; losses: `text_1m` (+11.3 % L3, +5.5 % L5), `dxt1_32k` (+10.3 %),
`mixed_1m` (+4.9 %). On a 21 MiB repeat at dict 16M the C ldmf encoder reaches
1,063,884 B at L3 (L1 detect-off 1,054,104 B, 423 B below the original oracle's
1,054,527 B) vs 2,112,371 B with ldmf off.

### Caveats

- Small synthetic corpus and shared-host load; Wine startup dominates oracle decode
  timings; timing runs use `--no-verify --no-sync`; decode is single-threaded.
- Re-run the suite on 0.3.0 for updated ratio/speed numbers; see `docs/BENCHMARKS.md`
  for the full per-file table and reproduction commands.
