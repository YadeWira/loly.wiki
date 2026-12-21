# Releases

Versions follow `x.y.z` (SemVer style). Each published release is a GitHub release with a
tag.

| version | date | highlights |
|---|---|---|
| main (unreleased after v0.3.0) | 2026-12-21 | OSREP/filter progress details (`read+hash`, `pass 1/3..3/3`, `unfilter`, `sha256`), default `[osrep]`/`[srep]` tags on codec progress lines, and prompt Ctrl+C cancellation hooks; SREP static filter stage; tests/docs. See `NEWS` 0.3.1 section. |
| [v0.3.0](https://github.com/YadeWira/loly/releases/tag/v0.3.0) | 2026-12-21 | **Folders, filters, progress and tuning.** Live progress bars/details (`--progress=auto|always|never`, `--no-progress`); folder/multi-file `.llyc` containers (v2, v1 compatible; paths/empty dirs/SHA-256/safe paths/atomic staging); optional dedup filters inside containers — embedded MIT OSREP 0.0.23 (`--osrep`, v7/`-m6`, full + decoder-only) and external SREP driver (`--srep`, `--srep-path`); encoder ratio/ldmf improvements (71/71 full ratio 0.18524, quick 0.70851); decoder hot-path speedups (~2.3x–4.4x large streams, byte-identical). Six binaries, archives with OSREP license/docs, `SHA256SUMS`; 206 CLI / 279 container / 285 (326 with SREP) srep / 277 compat / 112 decoder checks, selftest 67. |
| [v0.2.0](https://github.com/YadeWira/loly/releases/tag/v0.2.0) | 2026-12-21 | **Encoder + cross-platform binaries.** C encoder (`loly a`, levels 1..5, optimal parser, DXT/raw/o1 detection models, ldmf, `--threads` multithreading), native legacy compat layer (`loly compat`, aliases, `CLS.ini`/`arc.ini`), safe modern CLI (`--stats`/`--json`, atomic writes), output default **`.lly`** (`.loly` alias; `.lolz` still accepted). Six prebuilt binaries: Linux/Windows x86_64 full (encode+decode), Linux/Windows x86 and x86_64 decoder-only; archives + `SHA256SUMS`. Verified: 112/112 core + 17/17 large fixtures, decoder fuzz/mutations, 20/20 quick encoder oracle (ratio 0.7090), 71/71 full encoder (ratio 0.1855), 277/277 compat, 245/245 benchmark streams exact / 49/49 original-decoder acceptance. |
| [v0.1.0](https://github.com/YadeWira/loly/releases/tag/v0.1.0) | 2026-12-20 | **Decoder milestone.** Complete lolz v22c4b decoder in FPC+C behind `loly_encode`-ready ABI: `loly x`/`t`/`info`/`list`; format header/framing, adaptive rANS, LZ core, DXT/raw/o1 special models, ldmf; safe CLI with atomic writes, `--max-output`, JSON/stats; CI green; 112/112 core + 17/17 large fixtures, 100/100 differential fuzz, ASan/UBSan clean. Compression not implemented in this release. |

## 0.3.0 development history (published as v0.3.0)

- **WP36 live progress**: C/FPC progress ABI version 2 (appended `total_input`,
  `processed_input`, `pass`, `pass_count`); real encoder/decoder counters and worker
  aggregation; `--progress=auto|always|never`, `--no-progress`; stderr-only TTY ASCII bar
  and redirected plain lines for `a`/`x`/`t`/`bench`; JSON stdout clean; tests 206 CLI.
- **WP37 folders/container**: `.llyc` magic `LOLYCTN\x1a`, per-entry independent v22c4b
  streams, manifest (relative UTF-8 paths, original sizes, SHA-256 per file, manifest
  SHA-256, options), empty dirs, safe-path validation, symlink/special-file skip warnings,
  atomic staging extraction, merge/`-f`, dry-run/JSON/stats/max-output/threads; v1
  containers remain readable; 279 container checks; Windows/Wine roundtrip exact.
- **WP40 srep/OSREP pipeline**: container v2 filter metadata (`none`/`osrep`/`srep` with
  params/version); embedded OSREP 0.0.23 MIT vendored in `contrib/osrep/` (`-m6`/v7,
  in-process, full + decoder-only target objects); `--osrep[=PARAMS]`; external SREP
  driver (`--srep[=PARAMS]`, `--srep-path`, discovery/allowlist/3.94+ warning/temp
  isolation/cancel/cleanup/size caps); raw `.lly`/`.loly`/`.lolz` unchanged; 285 srep
  checks (326 with local 3.93a), filters in decoder-only builds.
- **WP38 encoder tuning**: AUTO model-context candidate (strictly-smaller-only), ldmf
  bit/blob omission when no spans, copy-B/run descriptor selection, content-defined grid
  + backward-extension finder; quick 20/20 0.70851, full 71/71 0.18524, 0 regressions,
  deterministic/oracle exact; ~1.2x encode time.
- **WP39 decoder performance**: inline rANS primitives/fast renorm, guarded SSE2 threshold
  comparison with scalar `-mno-sse2` fallback, ring accessors/bulk copies/fills,
  length/distance tables; 112/112 fixtures, ASan/UBSan clean, large-stream decode
  ~2.3x–4.4x faster, byte-identical.
- Release 0.3.0: version strings 0.3.0, NEWS/README/wikis/docs, release staging archives
  include docs/CONTAINER.md, docs/SREP.md, licenses/OSREP-*; six binaries + SHA256SUMS;
  Windows/Linux decoder-only selftests 67; CI update remains future.

## 0.2.0 development history (published as v0.2.0)

- Raw/store encoder (`loly a`): valid oracle-compatible streams using type `0x3F` raw-copy
  chunks + rANS chunk-header encoder; 20/20 encoder harness quick cases pass.
- **C compressing encoder core** (port of the Python reference encoder): type-0 chunks with
  literals + greedy hash-chain LZ (classes 1, 2, 3, 4..10, 12..15), `cm=0`/`cm=1`, raw
  `0x3F` fallback with rollback, multi-block/multi-chunk, `mtt0`/`mtt1` framing, level
  presets 1..5 and `--dict`/`--block-size`/`--parser-paths`/`--lmode`. Results: 71/71
  full encode corpus (8.51 MB → 1.83 MB, ratio 0.2152), 20/20 quick with original oracle.
- Python reference encoder (`tools/ref/lolz_refenc.py`): 28/28 refdec, 30/30 original decoder.
- Python special-model encoder prototype (`tools/ref/lolz_refenc_models.py`): detection
  types 1..7 and 12..15 (DXT1/3/5, raw 8/16/24/32, o1) with 109/109 refdec and 33/33
  original-oracle streams, matching or beating the original on synthetic raw/DXT data.
- **C special-model/detection encoder** (`lolz_enc_models.{c,h}`, Wave 7): DXT1/3/5, raw
  8/16/24/32 (`gm`), o1/pos-mod types with conservative per-chunk auto-selection and
  snapshot/rollback. Full encode corpus: 8.51 MB → 1.58 MB (**ratio 0.1856**, from 0.2152);
  quick with original oracle 20/20 (ratio 0.7099); `dxt1_32k` 6015 → 1458, `raw16_32k`
  21145 → 435, `raw24_48k` 34733 → 844, `raw32_64k` 40316 → 643, `structured_64k` 3521 →
  2393; text/mixed/random unchanged.
- **Python optimal/lazy parser prototype** (`tools/ref/lolz_refenc_opt.py`, Wave 7): exact
  pre-update price model, bounded-lookahead DP (`--tt/--oh/--os`), matchfinder options;
  text64k 17,777 → 16,392 (-7.8 %), mixed64k 16,167 → 15,802, exe16k 1,391 → 1,357;
  28/28 fixtures + 40/40 bench streams + 19/19 oracle exact.
- **Encoder differential fuzz/robustness** (`tests/extra/encode_fuzz.py`, Wave 7): 167/167
  cases, 24/24 original oracle, deterministic 167/167, no leaks/crashes/timeouts.
- **C optimal/lazy parser and exact prices** (`lolz_enc_parser.{c,h}`, Wave 8): price model
  matching Python (200k cases/cm, 0 mismatches), greedy/lazy/optimal DP/auto parsers,
  `--parser-paths/--oh/--os/--fba/--fbb`, level presets 1..5. Full encode corpus ratio
  **0.1854** (1,577,989 B from 1,579,987), quick oracle ratio **0.7088**; text category
  −5.92 %, exe −2.43 %, 0 regressions.
- **Python ldmf encoder prototype** (`tools/ref/lolz_refenc_ldmf.py`, Wave 8): inverse ldmf
  blob encoder, no-match blobs byte-identical to the original packer (14/14), active
  long-distance matches validated on 12 streams / 24 decoder checks; 21 MiB repeat
  1,054,104 B vs original 1,054,527 B and ldmf0 2,102,569 B.
- Encoder verification harness (`tests/encode/`), fuzz/robustness tools (`tests/extra/`),
  `docs/re/encoder-core.md`, `docs/re/refenc-notes.md`, `docs/re/refenc-models-notes.md`,
  `docs/re/refenc-parser-notes.md`, `docs/re/refenc-ldmf-notes.md`,
  `docs/re/encode-fuzz-notes.md`, fixes to `refdec` (`-dt0` type 0x3e row) and DXT5
  `dmY=4` cost in the C decoder, `oracle.sh` absolute-path support.
- **C ldmf encoder** (`lolz_enc_ldmf.{c,h}`, Wave 9): inverse blobs, `f1..f4`, regular +
  flush descriptors, `--ldmf=on/off/min-len/memory/parser`, per-thread blob framing,
  long-distance spans with hash-grid finder, raw-safety, `mtt1` forces ldmf off. No-match
  blobs byte-identical; 21 MiB repeat L3 1,063,884 B vs 2,112,371 B ldmf0 (oracle
  1,054,527 B), L1 detect-off 1,054,104 B (423 B below oracle); full corpus ratio 0.1855
  (lmdf off 0.1854), quick oracle 0.7090.
- **Benchmarks suite** (`tools/bench/`, `docs/BENCHMARKS.md`, Wave 9): 35 cases × 4
  variants + 30 oracle packs; aggregate L1/L3/L5 25.62/24.69/24.14 %, detection on saves
  ~3 % bytes, original decoder accepts checked loly streams; full tables and caveats in
  the report.
- **Legacy compatibility prototype** (`tools/compat/`, `docs/compat.md`, Wave 9): legacy
  CLI option mapping, `CLS.ini`/`arc.ini`, wrappers, CLS v0.10 protocol mock; 109/109
  checks.
- **Native FPC legacy compatibility layer** (Wave 10): `src/fpc/loly_compat.pas`,
  `loly compat pack/unpack`, argv0 aliases, direct C ABI calls, `CLS.ini` discovery and
  overrides, atomic overwrite rules; `tests/cli/compat_smoke.sh` 277/277 checks; native
  output matches Python prototype on 47 cases; CLS transfer invocation detected/rejected
  cleanly on Linux pending a Windows worker/DLL.
- **True multithreading / multi-stream framing** (Wave 10): `--threads=N` (`mtt0`
  per-thread streams with independent model/ring/ldmf/H state and round-major records;
  `mtt1` parallel independent blocks; auto = min(CPUs,16,len/2MiB); deterministic;
  progress/cancel; ASan/UBSan/TSan clean). Quick oracle 20/20 ratio 0.7090, full 71/71
  0.1855; `--threads 4` quick 0.7183 (mtt0 model-reset tradeoff), full 0.1957.
- **Wave 11 audit/benchmarks (pre-0.2.0)**: final audit `docs/re/final-audit-0.2.0.md`
  (all suites pass; metadata/hygiene blockers fixed: version 0.2.0, NEWS, wrapper
  unignore); refreshed 35-case benchmarks (`docs/BENCHMARKS.md`, 245/245 loly streams
  exact, 49/49 original-decoder acceptance); `--threads=0` accepted as auto.
- **Cross-platform binaries and release 0.2.0** (Wave 12): Windows x64 native port
  (portable FPC OS layer, C thread/mutex/clock abstraction, Win64 build target), local
  i386 toolchain + `tools/toolchain/setup_i386.sh`, x86/x64 decoder-only builds
  (`LOLY_DECODER_ONLY`, capabilities 5, clean refusal of encoder commands), Wine 10
  verification (112/112 full Win64; 112/112 each decoder-only x86/x64), release staging
  script (`tools/release/make_release.sh`), six binaries + Linux/Windows archives +
  `SHA256SUMS`, default output extension `.lly` (`.loly` alias; `.lolz` streams still
  accepted), CI updated with compat/decoder-only checks.
- After 0.2.0: Windows CLS transfer worker/DLL and minor tuning gaps (older lolz versions
  are out of scope; only v22c4b is targeted).

See [`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS) for release notes and
[[Progress]] for the current state.
