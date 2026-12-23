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

## 0.6.0: speed and threads (2026-12-22)

64-CPU Linux host, default options, 0.5.2 release against 0.6.0; wall time and output size.

| input | level | 0.5.2 | 0.6.0 | output |
|---|---|---:|---:|---:|
| five files, 1.3-2.6 MiB each | 1 / 3 / 5 | 3.7 / 47 / 434 s | 2.6 / 16 / 189 s | +0.8 / +0.1 / 0 % |
| 32 MiB of mixed files | 1 / 3 / 5 | 43 / 360 / 1651 s | 4.9 / 20 / 760 s | +0.4 / +0.0 / 0 % |
| 21 copies of 1 MiB | 1 / 3 / 5 | 0.7 / 5.0 / 60 s | 0.5 / 2.4 / 41 s | +103 / +98 / 0 % |

**Very repetitive data compresses worse with automatic threads**: 64 MiB made of a 4 MiB
block repeated 16 times gives 25.7 MB at level 3, against 3.3 MB with `--threads=1`
(8 times larger). 128 MiB of mixed files costs +0.6 to +2.3 %. Full tables, memory use and
method: [`docs/BENCHMARKS.md`](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md).

## 0.5.0 measurements (2026-12-22)

Measured on the 0.5.0 tree against 0.4.0 rebuilt from tag sources on the same host.
The host was shared and heavily loaded (load average about 30-78), so **no wall
times are reported**: only stream sizes and paired CPU-time (user+sys) ratios.
All runs use `--threads=1`. Decode speed was not re-measured.

### Corpus survey (134 files, 50,986,537 B of input)

Sample of the local file-format corpus, 12 files per category (2 unknown).
Original sizes are from packing with `-mt1 -d16m`, not the original's default
options. All loly streams round-tripped with loly 0.5.0; the original unpacker
decoded all 268 L4/L5 0.5.0 streams byte-exact.

| level | 0.4.0 B | 0.5.0 B | 0.5.0 vs 0.4.0 | 0.4.0 vs orig | 0.5.0 vs orig | vs 0.4.0 smaller/equal/larger | vs orig smaller/equal/larger | CPU 0.5.0/0.4.0 (total, median, max) |
|---|---:|---:|---:|---:|---:|---|---|---|
| L1 | 33,095,966 | 33,095,966 | 0.00% | +6.71% | +6.71% | 0/134/0 | 2/0/132 | 1.00, 1.01, 1.39 |
| L3 | 31,444,671 | 31,372,854 | -0.23% | +1.38% | +1.15% | 76/11/47 | 46/1/87 | 1.02, 1.02, 1.67 |
| L4 | 31,392,844 | 31,088,435 | -0.97% | +1.22% | +0.23% | 84/50/0 | 74/0/60 | 2.88, 3.39, 6.05 |
| L5 | 31,379,382 | 31,073,364 | -0.98% | +1.17% | +0.19% | 88/46/0 | 82/0/52 | 2.73, 3.35, 5.78 |

The worst L3 growth is +2.15 % (53,983 -> 55,146 B). L5 is larger than L3 on 5
files (871 B in total; 8 files and 2,445 B in 0.4.0).

| category (files) | L1 vs orig | L3 vs orig | L4 vs orig | L5 vs orig | L3 vs 0.4.0 | L4 vs 0.4.0 | L5 vs 0.4.0 |
|---|---:|---:|---:|---:|---:|---:|---:|
| audio (12) | +5.57% | +0.75% | +0.02% | +0.01% | -0.02% | -0.73% | -0.74% |
| document (12) | +3.08% | +0.62% | +0.39% | +0.32% | -0.07% | -0.18% | -0.15% |
| executable (12) | +3.59% | +0.61% | +0.32% | +0.26% | -0.03% | -0.21% | -0.22% |
| font (12) | +17.88% | +1.09% | +0.26% | +0.09% | -0.62% | -1.05% | -0.91% |
| image (12) | +2.42% | -0.14% | -0.21% | -0.25% | -0.13% | -0.15% | -0.17% |
| music (12) | +15.46% | +2.93% | -0.03% | -0.07% | -1.59% | -4.07% | -3.99% |
| other (12) | +11.28% | +0.85% | +0.25% | -0.04% | -0.11% | -0.18% | -0.21% |
| poly (12) | +25.94% | +4.11% | +0.10% | +0.06% | -2.19% | -5.34% | -4.98% |
| text (12) | +53.58% | +1.43% | -0.89% | -0.77% | +0.03% | -0.58% | -0.66% |
| video (12) | +5.34% | +0.92% | +0.49% | +0.41% | -0.07% | -0.28% | -0.32% |
| archive (12) | +4.70% | +1.89% | +0.28% | +0.26% | -0.19% | -1.74% | -1.77% |
| unknown (2) | +14.83% | +0.50% | +0.19% | -0.07% | -0.08% | -0.09% | -0.19% |

### 35-case campaign (14,315,909 B)

| variant | 0.4.0 B | 0.5.0 B | cases smaller/equal/larger vs 0.4.0 |
|---|---:|---:|---|
| L1 | 3,667,390 | 3,667,390 | 0/35/0 |
| L3 | 3,533,876 | 3,533,932 | 2/28/5 |
| L5 | 3,455,543 | 3,449,051 | 5/30/0 |
| L3 `--detect=off` | 3,638,900 | 3,638,962 | 5/24/6 |
| L3 `--ldmf=off` | 3,533,876 | 3,533,932 | 2/28/5 |
| L3 `--threads=4` | 3,575,233 | 3,575,331 | 3/26/6 |
| L3 `--lmode=1 --threads=4` | 3,533,868 | 3,533,924 | 2/28/5 |

A separate paired run gave L4 3,482,676 -> 3,451,381 B (-0.90 %, CPU x2.71) and
L5 CPU x3.51 for -0.19 %. Some files gain nothing: `gen_text_4m` at L5 keeps the
same size (915,966 B) at several times the encode cost.

13-case subset against the original default options (1,421,142 B):

| level | 0.5.0 B | vs original | smaller/equal/larger |
|---|---:|---:|---|
| L1 | 1,501,822 | +5.68% | 5/0/8 |
| L3 | 1,484,878 | +4.48% | 8/0/5 |
| L5 | 1,453,277 | +2.26% (0.4.0: +2.67%) | 8/0/5 |

## Historical results (2026-12-21, 0.4.0 campaign, 0.3.0 codec)

These loly L3/L5 sizes and all encode times do not describe 0.5.0.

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
