# Progress

Status of the reconstruction of **lolz v22c4b** (last update: 2026-12-21, release 0.3.0).

## Decoding — 100 %

| area | progress | notes |
|---|---:|---|
| 9-byte settings header + `mtt0`/`mtt1` framing | 100 % | bitfields, record ordering, terminator |
| Entropy layer (adaptive rANS) | 100 % | 14/15/16-bit binary models, 7/8/9/16/32-symbol threshold models, resets |
| Core LZ grammar | 100 % | literals, 16 match classes, rep cache, `cm=0` and `cm=1` |
| Detection and special models | 100 % | DXT1/DXT3/DXT5 colour/alpha, raw 8/16/24/32, o1/position contexts, width hint |
| `ldmf` | 100 % | blob format, state machine, virtual memory/temp spill |
| CLI decode/inspect | 100 % | `x`, `t`, `info`/`list`, `selftest` |
| **Overall decoding** | **100 %** | every format feature emitted by v22c4b |

### Evidence

- **112/112** committed core fixtures byte-exact (or cleanly rejected where the fixture
  expects failure) with `build/loly`.
- **17/17** large fixtures (multi-block, `mtt1`, active `ldmf`, 6/16/21 MiB cases).
- **100/100** random differential fuzz cases against the original decoder oracle.
- **20/20** DXT feature probes (DXT1/3/5, `dmX`/`dmY` selectors), plus 88-probe feature campaign.
- **2,589** malformed/mutation cases: 0 violations (no crash, hang, traceback, partial or
  unbounded output).
- ASan + UBSan + LeakSanitizer clean on all 112 core fixtures; ~5,500 randomized malformed
  mutations clean.
- The reference Python decoder (`tools/ref/lolz_refdec.py`) passed the same corpus first and
  is kept as an executable specification.

### Known limits (not reproduced bugs)

- Streams produced with broken/legacy options `-lm1..4` and `-rt1` are rejected cleanly
  instead of decoded: the original decoder crashes or hangs on them; the committed corpus
  marks those fixtures `safe`.
- `-dt0` streams (pseudo-type `0x3e`) **do decode byte-exact** here, although the original
  decoder page-faults on them (the packer encodes them with the fixed `0x0f` context row).
- Types 8 (BC5) and 32–36 / states 9–13 are never emitted by the v22c4b packer and have no
  meaningful decoder handler in the original; loly treats them safely.

## Encoding — 100 % (0.3.0)

| area | status |
|---|---|
| Raw/store encoder (`loly a`, type `0x3F` raw-copy chunks) | done, oracle-compatible |
| Python reference encoder: literals + greedy LZ, `cm=0`/`cm=1`, raw fallback | done, validated (28/28 refdec, 30/30 original decoder) |
| C compressing encoder core: literals + greedy hash-chain LZ, `cm=0`/`cm=1`, raw fallback, multi-block/multi-chunk, `mtt0`/`mtt1` framing | **done** — 71/71 encode corpus (8.51 MB → 1.83 MB, ratio 0.2152), 20/20 quick with original oracle; 112/112 decoder fixtures, 137 CLI checks (0.2.0) |
| Presets `--level 1..5`, `--dict`, `--block-size`, `--parser-paths`, `--lmode` | done (applied to the LZ encoder) |
| Python special-model encoder prototype (types 1..7, 12..15: DXT1/3/5, raw 8/16/24/32, o1) | **done** — 109/109 refdec, 33/33 original oracle; matches/beats original on synthetic raw/DXT |
| C port of special models + automatic detection/classifier | **done** — `lolz_enc_models.{c,h}`: DXT1/3/5, raw 8/16/24/32 (`gm`), o1/pos-mod types; conservative auto-selection; 71/71 full corpus ratio **0.1856** (from 0.2152), 20/20 quick with oracle (ratio 0.7099); 53/53 forced cases match the prototype; 148 fallback fuzz cases exact |
| Optimal parser and price-based token selection | **done in Python and C** — `tools/ref/lolz_refenc_opt.py` (exact price model, greedy/lazy/optimal/auto; 28/28 fixtures, 40/40 bench, 19/19 oracle) and C `lolz_enc_parser.{c,h}` (price model 0 mismatches vs Python; `--parser-paths/--oh/--os/--fba/--fbb`; levels 1..5 map to greedy/lazy/auto + chains 64..192): full corpus ratio **0.1854** (from 0.1856), quick oracle ratio **0.7088**, text −5.92 %, exe −2.43 %, 0 regressions |
| Encoder differential fuzz/robustness | **done** — `tests/extra/encode_fuzz.py`: 167/167 cases pass, 24/24 original oracle, deterministic 167/167, 0 leaks/crashes |
| `ldmf` encoder | **done in Python and C** — Python prototype (`tools/ref/lolz_refenc_ldmf.py`: no-match blobs byte-identical 14/14, 12/12 streams, 21 MiB repeat 1,054,104 B vs original 1,054,527 B); C `lolz_enc_ldmf.{c,h}` integrated in `loly a` (`--ldmf=on/off`, `--ldmf-min-len/memory/parser`, per-thread blobs, spans, raw-safety, `mtt1` forces off). No-match blobs match prototype bytes; 21 MiB repeat L3 1,063,884 B vs 2,112,371 B ldmf0 / oracle 1,054,527 B; L1 detect-off 1,054,104 B (423 B below oracle); full corpus 71/71 ratio 0.1855 (0.1854 with ldmf off), quick oracle 20/20 ratio 0.7090 |
| Benchmarks vs original | **done** — `tools/bench/compare_lolz.py` + `docs/BENCHMARKS.md`: 35 cases × 4 loly variants, 30 oracle packs; L1/L3/L5 25.62/24.69/24.14 %, detection off +2.98 % bytes; original decoder accepted 28/28 checked loly streams ([details](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md)) |
| Legacy compatibility layer | **native FPC done** — `src/fpc/loly_compat.pas` + `loly compat pack/unpack` + argv0 aliases (`lolz_x64.exe`, `cls-lolz_x64.exe/x86.exe`, `loly-compat`), original option/config mapping, `CLS.ini`/`arc.ini`, atomic overwrite rules; `tests/cli/compat_smoke.sh` 277/277, native `--print-json` identical to Python prototype on 47 cases; Python prototype + CLS protocol mock kept as reference (109/109, 51 checks). Windows CLS transfer worker/DLL pending |
| Multithreaded/multi-stream `mtt0` (`--threads`) and true `mtt1` | **done** — C `--threads=N` (0 auto; effective cap 16): `mtt0` splits into per-thread streams (own models/ring/ldmf blob/H, round-major records; auto resolves `min(CPUs,16,len/2MiB)`), `mtt1` parallel independent blocks in a worker pool (inline `[V][H][L][data]`), deterministic for fixed options, progress/cancel shared; ASan/UBSan/TSan clean. 71/71 full 0.1855, quick oracle 20/20 0.7090; `--threads 4` quick 0.7183 (model-reset tradeoff), 71/71 0.1957; mtt0/mtt1 mt=4 oracle exact |
| Release 0.2.0 (Wave 11 audit) | metadata/version bumped to 0.2.0, NEWS/README/docs refreshed, stale stub claims fixed, compat wrappers committed, `--threads=0`=auto, audit report `docs/re/final-audit-0.2.0.md` (all suites pass); benchmarks refreshed (`docs/BENCHMARKS.md`) |
| Cross-platform binaries / release (Wave 12) | **done** — Linux x86_64 full (`loly`), Windows x64 full (`loly.exe`), Linux/Windows x64 decoder-only, Linux/Windows x86 decoder-only (capabilities 5, clean `a`/`bench`/`compat pack` refusal); Windows x64 verified under Wine 10 (112/112 fixtures, encoder matrix 22/22), Windows x86/x64 decoder-only 112/112 each under Wine; `tools/release/make_release.sh` stages six binaries + Linux tar.gz + Windows zip + `SHA256SUMS`; release published as v0.2.0; `docs/PLATFORMS.md` |
| Output extension policy | **done** — default `.lly`; `.loly` accepted alias; `.lolz` streams still accepted; extension does not control format detection; original-decoder acceptance of loly output is best-effort (raw v22c4b checked), original input support is permanent (Wira, 2026-12-21) |
| Release 0.3.0 (WP36 progress) | **done** — C/FPC progress ABI v2 (56-byte struct, appended total_input/processed_input/pass/pass_count), real encoder/decoder counters + worker aggregation, `--progress=auto|always|never`, `--no-progress`, TTY ASCII bar / redirected plain lines, `-q`/`--json` isolation, 206 CLI checks |
| Folders / `.llyc` container (WP37) | **done** — folder tree create/extract/list/info/test, per-entry v22c4b streams, manifest paths/sizes/SHA-256/manifest hash/options, empty dirs, safe paths, skip symlinks/special files with warnings, atomic staging, merge/`-f`, v1 read compat, content-magic detection, 279 container checks |
| OSREP/SREP dedup pipeline (WP40) | **done initial** — container v2 per-container/per-entry filter metadata; embedded OSREP 0.0.23 (MIT, v7/`-m6`, in-process, full + decoder-only) with `--osrep[=PARAMS]`; external SREP driver `--srep[=PARAMS]`/`--srep-path` (discovery, allowlist, 3.94+ warning, isolation/cleanup/cancel, size caps); raw streams unchanged; 285 checks (326 with local SREP); gaps: OSREP v6/CLI, libsrep, real Windows SREP runtime, solid/mixed |
| Encoder 0.3.0 tuning (WP38) | **done** — AUTO model-context candidate (strictly smaller only), ldmf blob omission without spans, copy-B/run descriptor selection, content-defined grid + backward-extension finder; quick 20/20 ratio **0.70851**, full 71/71 **0.18524** (from 0.18547), 0 regressions, deterministic; ~1.2x encode time |
| Decoder 0.3.0 performance (WP39) | **done** (single-threaded still) — inline rANS/fast renorm, guarded SSE2 thresholds + scalar fallback, ring/output bulk paths, length/distance tables; 112/112 fixtures, ASan/UBSan clean, ~2.3x–4.4x large-stream decode, byte-identical |
| Post-0.3.0 main: OSREP filter progress/cancel | **done** — container `read+hash`, OSREP `pass 1/3..3/3`, `unfilter osrep`, `sha256` stages; OSREP hooks (`osrep_format` progress/cancel) polled per 256 KiB piece/block/decode chunk and 64 KiB read/hash chunks; Ctrl+C exits 128+sig promptly with no temp/output; SREP static filter stage; srep smoke 294 (335 with local SREP); docs/NEWS/tests updated |
| 0.3.0 binaries/tests | **done** — six targets built, selftest 67; Linux x86/x64 decoder-only 67/67; Wine 10 Windows x64/x86 full+decoder selftests 67/67, container and OSREP roundtrips exact; release staging updated with docs/OSREP licenses |
| Remaining after 0.3.0 | container solid mode/metadata/timestamps/symlinks/split volumes/streaming/API; OSREP v6/CLI, libsrep, Windows SREP runtime; encoder class 0/extra models/detector/price tuning; decoder multithreading/SIMD beyond fast paths; Windows CLS transfer worker/DLL and VM matrix; release engineering. Older lolz versions are out of scope (v22c4b only) |

Encoder targets are format validity and compatibility first, then ratio/speed. Per the
project policy, the encoder does **not** need to be byte-identical to the original packer,
and improvements (better ratio, fixed bugs) are welcome.

See [[Releases]] for what is published: `0.1.0` decoder milestone; `0.2.0` encoder, legacy compat and cross-platform binaries; `0.3.0` folders/container, OSREP/SREP filters, live progress and codec tuning.
