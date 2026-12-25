# Releases

Versions follow `x.y.z` (SemVer style). Each published release is a GitHub release with a
tag.

| version | date | highlights |
|---|---|---|
| [v0.9.0](https://github.com/YadeWira/loly/releases/tag/v0.9.0) | 2026-12-25 | **New screen output.** `a`, `x` and `t` show a working block and end with a summary (sizes, time per stage, speed, peak memory, verification); `--no-color` and `NO_COLOR`. Windows: no more `?` in the progress on non-UTF-8 consoles. |
| [v0.8.3](https://github.com/YadeWira/loly/releases/tag/v0.8.3) | 2026-12-25 | **Multithreaded decoding.** `x`, `t` and verification decode the streams of a multi-stream file on several threads; `--threads=1` decodes as before. Files are unchanged. Running out of memory for a dictionary is now reported instead of producing wrong output. |
| [v0.8.2](https://github.com/YadeWira/loly/releases/tag/v0.8.2) | 2026-12-24 | **Speed.** `t`, `x` and `a --verify` of --osrep/--srep containers are many times faster on large files (512 MiB extraction: about 800 s to 21 s); OSREP 0.1.3 encodes on several threads with unchanged streams; the progress line names the filter at work. |
| [v0.8.1](https://github.com/YadeWira/loly/releases/tag/v0.8.1) | 2026-12-24 | **Fix.** `x -f` no longer replaces a file with a folder (0.8.0 and older could delete the original next to its container); containers made from one file extract as that file. See `NEWS`. |
| [v0.8.0](https://github.com/YadeWira/loly/releases/tag/v0.8.0) | 2026-12-24 | **Solid containers and better ratio.** `a --solid` shares one stream per block (much smaller for many similar files; loly 0.7.0 and older refuse it), `x --include/--exclude`, and images, PCM audio, music and executables compress smaller (same stream format). macOS support is theoretical and untested. See `NEWS`. |
| [v0.7.0](https://github.com/YadeWira/loly/releases/tag/v0.7.0) | 2026-12-23 | **ROLZ.** `loly` decodes ROLZ streams (`rt=1`) and adds the opt-in `loly a --rolz`: text about 1.4-2.7 % smaller, logs/SQL/CSV 3-7 %, slower to compress and decompress; the original v22c4b unpacker reads them, loly 0.6.0 and older do not. Output without `--rolz` is unchanged. See `NEWS`. |
| [v0.6.0](https://github.com/YadeWira/loly/releases/tag/v0.6.0) | 2026-12-23 | **Faster compression, clearer output.** Automatic threads by default at levels 1-3 (at least 8 MiB of input per stream); **very repetitive data can give several times larger output, `--threads=1` restores the ratio**; more memory use; parallel candidate passes; shorter match chains at L1/L2. One progress bar per file (name, percent, speed, time left, 80 columns); sizes, ratio and time on success lines and a total for several files; unknown original size of raw streams; option suggestions and error advice. FreePascal 3.2.4 required. Stream formats and `--json` unchanged. See `NEWS`. |
| [v0.5.2](https://github.com/YadeWira/loly/releases/tag/v0.5.2) | 2026-12-22 | **Large extractions.** Without `--max-output`, `x` is limited by the free space of the destination instead of 256 MiB; `t` and stdout are unlimited; an explicit value means what it did. Short options `-1`..`-5`, `-d`, `-b`, `-s`, `-m`, `-i`, `-x`, `-D`. Filtered entries above 2 GiB fixed on x64. Streams and compression unchanged. See `NEWS`. |
| [v0.5.1](https://github.com/YadeWira/loly/releases/tag/v0.5.1) | 2026-12-22 | **Windows fixes.** The x86 decoder loads on XP (0.5.0 and earlier do not); non-ASCII file names work on Windows (arguments, environment, redirected and console output; the console may still show `?` for characters its code page or font lacks). Streams and compression unchanged. Checked on real Windows 10, 7 and XP VMs. See `NEWS`. |
| [v0.5.0](https://github.com/YadeWira/loly/releases/tag/v0.5.0) | 2026-12-22 | **Correctness release.** 0.1.0-0.4.0 could not decode many original streams and their encoder could write streams the original decoder rejects or decodes wrongly (details below). Class 0 tokens; segmented candidate at L4/L5 (about -1 % vs 0.4.0, about 2.7-2.9x CPU); L1-L3 speed essentially unchanged; default `--threads=1`; `tests/regress/`; selftest 91/91 on seven builds; reproducible check 9/9. See `NEWS`. |
| [v0.4.0](https://github.com/YadeWira/loly/releases/tag/v0.4.0) | 2026-12-21 | **Container metadata, split volumes, streams/API, reproducible builds, OSREP v6/SREP library, benchmarks.** `--clean-temps` stale staging dirs and `--include`/`--exclude` globs; opt-in `.llyc` v3 metadata (`--metadata=basic|full`); split volumes (`--split=SIZE`, auto `.001` read); stdin/stdout pipes; public C/Pascal library (`docs/API.md`, `make lib`, examples, 19 checks); OSREP v6 modes `m0..m5`/`mx` + params, filter progress/cancel integration; SREP shared-library driver (`libsrep.so`/`srep.dll`; fake `.so`/`.dll` loading verified, real `libsrep` runtime unverified) with real SREP 3.95 Windows (Wine) / 3.96 Linux verified; `SOURCE_DATE_EPOCH`, static Linux targets, repro check (9 target pairs + packaging), 5-job CI; refreshed 35-case benchmarks + new 34-case filter benchmark (measured with 0.3.0 codec); 503 CLI / 828 container / 521 srep (516 without decoder-only) / 19 API / 277 compat / 112 decoder checks, selftest 91; Wine 10 selftests 91/91 and v3/split roundtrips. See `NEWS` 0.4.0 section. |
| [v0.3.0](https://github.com/YadeWira/loly/releases/tag/v0.3.0) | 2026-12-21 | **Folders, filters, progress and tuning.** Live progress bars/details (`--progress=auto|always|never`, `--no-progress`); folder/multi-file `.llyc` containers (v2, v1 compatible; paths/empty dirs/SHA-256/safe paths/atomic staging); optional dedup filters inside containers — embedded MIT OSREP 0.0.23 (`--osrep`, v7/`-m6`, full + decoder-only) and external SREP driver (`--srep`, `--srep-path`); encoder ratio/ldmf improvements (71/71 full ratio 0.18524, quick 0.70851); decoder hot-path speedups (~2.3x–4.4x large streams, byte-identical). Six binaries, archives with OSREP license/docs, `SHA256SUMS`; 206 CLI / 279 container / 285 (326 with SREP) srep / 277 compat / 112 decoder checks, selftest 67. |
| [v0.2.0](https://github.com/YadeWira/loly/releases/tag/v0.2.0) | 2026-12-21 | **Encoder + cross-platform binaries.** C encoder (`loly a`, levels 1..5, optimal parser, DXT/raw/o1 detection models, ldmf, `--threads` multithreading), native legacy compat layer (`loly compat`, aliases, `CLS.ini`/`arc.ini`), safe modern CLI (`--stats`/`--json`, atomic writes), output default **`.lly`** (`.loly` alias; `.lolz` still accepted). Six prebuilt binaries: Linux/Windows x86_64 full (encode+decode), Linux/Windows x86 and x86_64 decoder-only; archives + `SHA256SUMS`. Verified: 112/112 core + 17/17 large fixtures, decoder fuzz/mutations, 20/20 quick encoder oracle (ratio 0.7090), 71/71 full encoder (ratio 0.1855), 277/277 compat, 245/245 benchmark streams exact / 49/49 original-decoder acceptance. |
| [v0.1.0](https://github.com/YadeWira/loly/releases/tag/v0.1.0) | 2026-12-20 | **Decoder milestone.** Complete lolz v22c4b decoder in FPC+C behind `loly_encode`-ready ABI: `loly x`/`t`/`info`/`list`; format header/framing, adaptive rANS, LZ core, DXT/raw/o1 special models, ldmf; safe CLI with atomic writes, `--max-output`, JSON/stats; CI green; 112/112 core + 17/17 large fixtures, 100/100 differential fuzz, ASan/UBSan clean. Compression not implemented in this release. |

## 0.5.0 upgrade notes

> **Important (0.5.0): upgrading from 0.1.0 - 0.4.0.** Those versions could **not** decode
> many original lolz streams, despite the earlier "100 %" claim (inputs over 16 MiB with a
> dictionary above 16 MiB, including the original's default `-d64m`; DXT5 under the default
> `-dm34`; some raw24/DXT5 tail bytes; `-dtf1` float chunks). Their encoder could also write
> streams the original decoder rejects or decodes wrongly (dictionary above 16 MiB on a
> stream longer than 16 MiB, ldmf pieces over 32 KiB, raw chunk over an ldmf source,
> `--lmode=1` with block larger than dictionary). **Verify such files and recompress from the
> originals.** In rare cases, streams made by older loly from data larger than the dictionary
> decode differently (or are rejected) in 0.5.0; raw streams have no checksum.
> See [[Compatibility]] and [[FAQ]].

If the original file is gone, extract a loly-made stream with the loly version that made it,
then recompress with 0.5.0.

Original-packer defects found (not reproduced by loly's encoder): `-rt1` can write unreadable
streams (the author says `-rt`/`-lm` do not work,
[krinkels.org](https://krinkels.org/resources/lolz.264/)); `-dt0` with `-mt>1` can lose data;
`-gm01/11/21` on 24-bit raw content writes streams that crash the original unpacker.

## 0.4.0 development history (published as v0.4.0; includes unreleased 0.3.1 work)

- **0.3.1 (integrated into 0.4.0)**: OSREP/filter progress details (`read+hash`,
  `pass 1/3..3/3`, `unfilter`, `sha256`), default `[osrep]`/`[srep]` tags on codec
  progress lines, prompt SIGINT/TERM/HUP cancellation hooks, SREP static filter stage;
  `srep_smoke` progress/cancel checks.
- **WP41 container polish**: `--clean-temps` stale `.loly-tmp-<pid>-<seq>` staging
  directory cleanup (lstat/ownership/mtime/dead-PID checks; Windows attribute/reparse
  handling); repeatable `--include=GLOB`/`--exclude=GLOB` (case-sensitive full relative
  path, `*` crosses `/`, `?` one UTF-8 char; excludes prune, includes keep ancestors/
  matching dirs; empty container valid; raw unfiltered file rejected exit 2).
- **WP42 benchmarks**: refreshed current-main 35-case campaign (245/245 exact, 32/32
  original decode, 49/49 acceptance; aggregate L3 24.685%, L5 24.138%, L1 25.618%;
  decode ~2x faster vs v0.2.0; encode timing caveat); new `docs/FILTERS-BENCH.md` +
  `tools/bench/bench_filters.py` (34 cases raw `.lly` vs OSREP/SREP `.llyc`; filters
  help repetitive/far-repeat/raw-like generated cases, add overhead on small/text/DXT/
  random; all roundtrips exact). Measured with 0.3.0 codec (unchanged in 0.4.0).
- **WP43 OSREP/SREP refinements**: embedded OSREP 0.0.23 v7/`-m6` default unchanged plus
  v6 modes `m0..m5`/`mx` and params `minlen/block/digest/stride/chain/threads/seed/dup`
  (strict validation, expected-size/max-output caps, decoder-only decode, progress/
  cancel hooks); SREP shared-library driver `libsrep.so`/`.so.*`/`.dylib`/`srep.dll`
  (`srep_run`/`srep_version`), explicit path suffix selection, library-first discovery,
  null/temp handles and stderr capture; real SREP 3.95 Windows (`srep.exe` under Wine
  10) and 3.96 Linux (`srep64`) verified, old-version warning verified, fake `.so`/
  `.dll` test libraries verified (not committed); real `libsrep` remains unverified.
- **WP44 container metadata v3**: opt-in `--metadata=basic|full` (default v2 bytes
  unchanged); mtime+ns, rwx/sticky modes, POSIX uid/gid, hardlink groups, validated
  relative symlinks, `user.*` xattrs; Windows stores 100ns mtime, read-only mode, NTFS
  hardlinks, skips symlinks/owner/xattrs; `x --no-metadata`/`--metadata=none`; strict
  parse/caps/metadata SHA-256; content/hardlink verification first, dir metadata
  deepest-first, hardlink copy fallback, merge symlink traversal refusal; list/info/JSON
  exposure; decoder-only extraction (incl. split).
- **WP45 split volumes**: `a --split=SIZE` (1 KiB..1 TiB, max 100000 parts) contiguous
  `.001`... parts for raw `.lly` and `.llyc` (no base file; concatenation byte-identical;
  staged atomic publish; no-clobber/`-f` stale higher regular parts); automatic `.001`
  part-set reading (reject direct `.002`, gaps, ambiguous/noncanonical names, symlinks;
  multi-part container reader; streaming raw decode); decoder-only read; stdin+split
  works; `--split` with `-o -` exit 2; legacy compat does not read splits; v3+filters.
- **WP46 streaming and public API**: stdin `-` spooled to registered temp for
  `a`/`x`/`t`/`info`/`list`/`bench`; `-o -` raw stdout for `a`/`x` with stderr status/
  stats/progress (`--json` with `-o -` exit 2); container output/extraction to stdout,
  filter/include/metadata stdin `a`, split to stdout rejected exit 2; `info`/`list`
  reject `-o` but support `--json -`; Windows binary pipes; `a -o -` verifies before
  emitting, `x -o -` documents partial prefix; public `src/c/loly.h`, `docs/API.md`,
  `make lib`/`lib-linux-x64`/`lib-linux-x64-decoder`, `make examples` (C/Pascal),
  `tests/api_smoke.sh` 19 checks, ABI 2, `loly_decode_stream`/`loly_inspect_stream`.
- **WP47 reproducible/static/CI**: `SOURCE_DATE_EPOCH` default 1797811200, deterministic
  C flags/FPC `-Xs`/zero PE timestamps, deterministic archives (`gzip -n`, sorted tar,
  `zip -X -D`, fixed SHA256SUMS order); `static-linux-x64`, `static-linux-x64-decoder`,
  `static-linux-x86`, `check_static`; `make check_repro` / `check_repro.sh` (9 target
  pairs + `--release` packaging); CI jobs Linux x64, Windows x64, Linux/Windows x86
  decoder, repro-static, macOS (macOS passed on main `7d1fef3`); Windows imports only
  system DLLs.
- **WP48 release docs / merged-main verification**: 503 CLI, 828 container (Linux+Wine+
  decoder-only; ~800 Linux-only), 521 srep (516 without decoder-only; real SREP skipped
  in merge suite), 19 API, 277 compat, 112/112 decoder, selftest 91; six targets + three
  static Linux targets built; Wine 10 selftests 91/91 and v3 full/split roundtrips;
  real SREP 3.95/3.96 separately verified in WP43; static/repro verified in WP47;
  macOS CI passed on main `7d1fef3` (pure-Pascal OSREP fallback).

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
  Windows/Linux decoder-only selftests 67; CI update remained future at that release; broader CI landed in 0.4.0 (WP47).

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
