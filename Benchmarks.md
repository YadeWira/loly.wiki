# Benchmarks

Reproducible comparison of loly against the original lolz v22c4b binaries
(`lolz_x64.exe` under Wine as encoder oracle; `cls-lolz_x64.exe` as original decoder).
Full methodology, environment, per-file tables, commands and caveats are in
[`docs/BENCHMARKS.md`](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md)
and the filter benchmark in
[`docs/FILTERS-BENCH.md`](https://github.com/YadeWira/loly/blob/main/docs/FILTERS-BENCH.md);
scripts are in [`tools/bench/`](https://github.com/YadeWira/loly/blob/main/tools/bench)
(`compare_lolz.py`, `bench_filters.py`).

```sh
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --no-oracle
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --oracle   # slow: Wine
python3 -I tools/bench/bench_filters.py --list
python3 -I tools/bench/bench_filters.py --srep-path /path/to/srep64 --work-dir /tmp/filters
```

## Current results (refreshed 2026-12-21, WP42; 0.4.0 campaign)

Snapshot: current-main worktree binary at commit `9c3868e`, version string `0.3.0`
(pre-release). The codec (encoder/decoder/stream format) is unchanged in 0.4.0, so these
numbers apply to 0.4.0. Host: Intel Xeon E5-2697A v4, 64 logical CPUs, 157 GiB RAM, Linux
6.12, Wine 10.0. Corpus: 35 cases (28 committed fixture inputs + 7 generated 1–4 MiB),
14,315,909 B. **245/245** loly encodes/decodes byte-exact; **32/32** original streams
decoded by both decoders; **49/49** original-decoder acceptance checks passed.

### Aggregate size (35 cases)

| encoder | stream bytes | ratio | encode total | decode total |
|---|---:|---:|---:|---:|
| loly `--level 1` (`--threads 1`) | 3,667,390 | **25.618 %** | 2.65 s | 669.6 ms |
| loly `--level 3` (`--threads 1`) | 3,533,876 | **24.685 %** | 41.88 s | 691.7 ms |
| loly `--level 5` (`--threads 1`) | 3,455,543 | **24.138 %** | 125.01 s | 692.8 ms |
| loly L3 `--detect=off` | 3,638,900 | 25.419 % | 36.48 s | 712.8 ms |
| loly L3 `--ldmf=off` | 3,533,876 | 24.685 % | 41.67 s | 695.6 ms |
| loly L3 `--threads 4` (mtt0) | 3,575,233 | 24.974 % | 14.40 s | 1.29 s |
| loly L3 `--lmode=1 --threads 4` (mtt1) | 3,533,868 | 24.685 % | 41.85 s | 691.3 ms |

L3 saves 3.64 % stream bytes over L1; L5 saves 5.78 % over L1 and 2.22 % over L3. Unused
ldmf metadata is omitted on this small corpus (all inputs fit the dictionary). Turning
detection off inflates special-model data only. `--threads 4` mtt0 is 2.91× faster to
encode at +1.17 % bytes (small files pay per-stream model resets).

### Paired vs original (13 cases, original `-mt1 -d16m`, 8,781,824 B)

| loly variant | loly/orig ratio | delta | smaller/equal/larger |
|---|---:|---:|---|
| `--level 1` | 1.0568 | +5.68 % | 5/0/8 |
| `--level 3` | 1.0448 | +4.48 % | 8/0/5 |
| `--level 5` | 1.0267 | +2.67 % | 8/0/5 |
| `--level 3 --detect=off` | 1.0778 | +7.78 % | 6/0/7 |
| `--level 3 --ldmf=off` | 1.0448 | +4.48 % | 8/0/5 |
| `--level 3 --threads 4` (mtt0) | 1.0597 | +5.97 % | 0/0/13 |
| `--level 3 --lmode=1 --threads 4` | 1.0448 | +4.48 % | 8/0/5 |

Clear loly wins: `structured_64k` (-37.7 % L3), `raw32_64k` (-34.1 %), `dxt5_16k` (-7.0 %),
`repeat_1m` (-8.6 %), `zero_1m` (-3.9 %), `exe_16k` (-2.8 %), `mixed_64k` (-0.6 %),
`random_64k` (-0.03 %). Largest losses: `text_1m` (+11.3 % L3, +5.5 % L5), `dxt1_32k`
(+8.7 % / +9.8 %), `mixed_1m` (+4.9 % / +4.0 %), `mixed_4m` (+3.4 % / +2.2 %),
`text_64k` (+2.2 % / +1.1 %). On a 21 MiB repeat (separate encoder validation) the C ldmf
encoder reaches 1,063,884 B at L3, L1 detect-off 1,054,104 B (423 B below original oracle
1,054,527 B) vs 2,112,371 B with ldmf off; the 35-case tables do not exercise >4 MiB ldmf.

### Decode and timing caveats

- Decode total 0.67–0.71 s over all 35 cases (L3 691.7 ms; worst `gen_mixed_4m` 102 ms vs
  ~1.41 s historical v0.2.0 total — roughly **2× faster** than v0.2.0; WP39 large-stream
  hot paths are byte-identical). `t4` mtt0 decode is 1.87× slower than L3 due to resets.
- **Cross-campaign timing caveat:** host state differed from v0.2.0 (lower load, slower
  Wine and L3/L5 encode despite that; Wine baseline 2.48 s vs 2.26 s). Do not compare
  absolute wall times across campaigns as controlled; stream sizes/ratios are
  deterministic and directly comparable. Single-run 4 MiB timings are noisy.
- Corpus is small/synthetic (<=4 MiB); results are indicative, not real game assets or
  Enwik-scale data. Timings use `--no-verify --no-sync`; original timings include Wine
  process startup (~2.48 s).

## Filter benchmark (separate, OSREP/SREP; measured with 0.3.0 codec)

`docs/FILTERS-BENCH.md` measures raw `.lly` vs OSREP/SREP `.llyc` on 34 cases (28 fixtures +
6 deterministic generated 2–48 MiB cases; 95,056,261 B total; 7.33 min, single-run, load
6→28). All 238 case × variant combinations round-tripped byte-exact with `loly x` and
passed `loly t`.

- **Helps** repetitive/tiled/far-repeat generated cases: `gen_near_rep_16m` 5,499 B raw L3
  → 1,782–1,859 B filtered (-56–68 %); `gen_raw_8m` 2,745 B → 1,079–1,266 B (-54–61 %);
  `gen_rep_far_48m` 277,611 B → 262,764–265,221 B (-4.5–5.3 %, raw L1 275,530 B). Encode
  is faster on near/tiled cases; decode is much slower (0.6–1.5 s for 8–16 MiB, 3.4–7.7 s
  for 48 MiB vs 29–105 ms raw).
- **Adds overhead** on all 28 fixtures (raw L3 136,515 B vs 155,108–157,766 B filtered),
  DXT-like (3,607 → 5,329–5,872 B), text (485,925 → 486,357–487,438 B) and random
  (8,388,644 → 8,389,069–8,393,249 B); container/filter headers dominate small files.
- Default OSREP (`minlen=512,align=16,block=8M,digest=off`) was slightly better than
  `minlen=64,align=1,block=64K` on 48 MiB far repeats; `digest=on` only added bytes;
  default SREP `-m3` was faster than `-m3 -l64` overall. OSREP v6 modes, the SREP
  shared-library driver and larger real corpora were not benchmarked (0.4.0 adds v6/lib
  support with the same unchanged codec).
- Caveats: synthetic corpus, shared-host rising load, no best-of timings, one binary
  snapshot; see `docs/FILTERS-BENCH.md` for full tables and reproduction commands.
