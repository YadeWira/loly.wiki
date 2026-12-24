# Roadmap

Ideas and work items for **after 0.8.0**; not a compatibility promise. Full list and
details in [`docs/ROADMAP.md`](https://github.com/YadeWira/loly/blob/main/docs/ROADMAP.md).
Only lolz **v22c4b** is in scope; older lolz versions and reading ytool `.ytp` are
discarded / not planned.

## Priority order (easiest first, hardest last)

1. **Verification follow-ups (small):** runtime-test real `libsrep.so`/`srep.dll`, filter
   benchmark on larger/real corpora, the automated suites on real Windows
   (manual VM checks were done in 0.5.1).
2. **Medium-hard (codec tuning):** lower L4/L5 CPU cost, L3 per-file regressions, extra literal models/exposed
   model-context knobs, special-model price-optimal selection, detector segmentation/
   width tuning, further ldmf/level presets; decoder memory/cache tuning and extra
   fuzz/sanitizer campaigns.
3. **Hard:** multithreaded decoder and
   SIMD/assembly hot paths beyond the 0.3.0 C fast paths; automated Windows 7/10/XP VM matrix
   and FreeArc/unarc integration tests.
4. **Hardest / last:** Windows CLS transfer worker (`named events/mappings`), optional
   32-bit `cls-lolz.dll` (`ClsMain`), and optional non-v22c4b extensions (separate
   container/layer or future version).

## Completed in 0.8.0 (2026-12-24)

- Solid containers, `x --include/--exclude`, encoder ratio tuning for raw/image/audio data.

## Completed in 0.7.0 (2026-12-23)

- ROLZ (`rt=1`): decoder, and the encoder option `loly a --rolz` (off by default).

## Completed in 0.6.0 (2026-12-22)

- One progress bar per file, sizes/ratio/time summaries, error advice; FreePascal 3.2.4.
- Faster compression: automatic threads at levels 1-3, parallel candidate passes.

## Completed in 0.5.2 (2026-12-22)

- Default extraction limit follows the destination's free space; short options.

## Completed in 0.5.1 (2026-12-22)

- Windows x86 decoder loads on XP; non-ASCII names on Windows. Checked on real Windows 10,
  7 and XP VMs.

## Completed in 0.5.0 (2026-12-22)

- Decoder and encoder correctness fixes (see [[Releases]]), class 0 tokens, segmented L4/L5
  candidate with width hints, default `--threads=1`.

## Completed in 0.4.0 (2026-12-21, WP41–WP48)

- **Container polish (WP41):** `--clean-temps` stale `.loly-tmp-*` staging directory cleanup;
  repeatable `--include=GLOB`/`--exclude=GLOB` container entry selection (case-sensitive
  full relative path, `*` crosses `/`, `?` one UTF-8 char, literal otherwise; excludes prune,
  includes keep ancestors/matching dirs; empty container valid; selection on unfiltered
  raw file exit 2).
- **Benchmarks (WP42):** refreshed current-main 35-case campaign (245/245 exact, 32/32
  original decode, 49/49 acceptance; aggregate L3 24.685%, L5 24.138%, L1 25.618%; decode
  ~2x faster than v0.2.0; encode timing caveat); new `docs/FILTERS-BENCH.md` +
  `tools/bench/bench_filters.py` (34 cases raw `.lly` vs OSREP/SREP `.llyc`; filters help
  repetitive/far-repeat/raw-like generated cases, overhead on small/text/DXT/random; all
  roundtrips exact). Measured with 0.3.0 codec unchanged in 0.4.0.
- **OSREP/SREP (WP43 + 0.3.1):** OSREP v7/`-m6` default unchanged + v6 `m0..m5`/`mx` and
  params `minlen/block/digest/stride/chain/threads/seed/dup` (strict validation, decode
  caps, decoder-only decode, progress/cancel hooks); SREP shared-library driver
  (`libsrep.so`/`.so.*`/`.dylib`/`srep.dll`, `srep_run`/`srep_version`), explicit path
  suffix selection, library-first discovery, temp/null/stderr handling; real SREP 3.95
  Windows (Wine) and 3.96 Linux verified, old-version warning and fake `.so`/`.dll`
  verified; real `libsrep` unverified; filter progress/cancellation integrated (`read+hash`,
  OSREP passes, `unfilter`, `sha256`, `[osrep]`/`[srep]` tags, prompt signal polling).
- **Container metadata v3 (WP44):** opt-in `--metadata=basic|full` (default `a` remains
  byte-identical v2); mtime+ns, rwx/sticky modes, POSIX uid/gid, hardlink groups, validated
  relative symlinks, `user.*` xattrs; Windows subset; `x --no-metadata`/`--metadata=none`;
  strict parsing/caps/metadata SHA-256; verified extraction order, hardlink fallback, merge
  symlink traversal refusal; list/info/JSON exposure; decoder-only extraction.
- **Split volumes (WP45):** `a --split=SIZE` (1 KiB..1 TiB, max 100000 parts) contiguous
  `.001`... parts for raw `.lly` and `.llyc` (no base file; concatenation byte-identical;
  staged atomic publish; no-clobber/`-f` stale higher regular parts); automatic `.001`
  part-set reading (reject direct `.002`, gaps, ambiguous/noncanonical names, symlinks;
  multi-part container reader + streaming raw decode); decoder-only read support;
  stdin+split works; `--split` with `-o -` exit 2; legacy compat does not read splits.
- **Streaming and public API (WP46):** stdin `-` spooled to registered temp for
  `a`/`x`/`t`/`info`/`list`/`bench`; `-o -` raw stdout for `a`/`x` (status/progress stderr;
  `--json` with `-o -` exit 2; container output/extraction to stdout, filter/include/
  metadata stdin `a`, split to stdout rejected exit 2); Windows binary pipes; `src/c/loly.h`,
  `docs/API.md`, `make lib`/`lib-linux-x64-decoder`, `make examples`, `tests/api_smoke.sh`
  19 checks; ABI 2, `loly_decode_stream`/`loly_inspect_stream`.
- **Reproducible/static/CI (WP47):** `SOURCE_DATE_EPOCH` default 1797811200, deterministic
  C/FPC flags and zero PE timestamps, deterministic archives/`SHA256SUMS`;
  `static-linux-x64`, `static-linux-x64-decoder`, `static-linux-x86`, `check_static`;
  `make check_repro` / `check_repro.sh` (all 9 target pairs + `--release` packaging); CI 5
  jobs (Linux x64, Windows x64, Linux/Windows x86 decoder, repro-static, macOS raised on CI); Windows binaries import only system DLLs.
- **Release docs/verification (WP48):** 503 CLI, 828 container (Linux+Wine+decoder-only;
  ~800 Linux-only), 521 srep (516 without decoder-only; real SREP skipped in merge suite),
  19 API, 277 compat, 112/112 decoder, selftest 91; six normal + three static Linux targets
  built; Wine 10 selftests 91/91 and v3 full/split roundtrips; real SREP 3.95/3.96 verified
  separately in WP43; static/repro verified in WP47.

## Completed in 0.3.0 (2026-12-21)

- **Live progress bar/details** (`--progress=auto|always|never`, `--no-progress`) for
  `a`/`x`/`t`/`bench`: stderr-only TTY ASCII bar / redirected plain lines, stage/pass,
  processed/total input, output bytes, elapsed, speed, ETA, per-file/overall; C/FPC
  progress ABI v2 appended fields/counters and worker aggregation.
- **Folders and `.llyc` container (v1/v2)**: recursive directory compress/extract/test/
  list/info, relative UTF-8 paths and empty dirs, per-entry v22c4b streams, manifest
  sizes/SHA-256/manifest hash, safe-path validation, symlink/special-file skip warnings,
  atomic staging/extraction, merge/`-f`, dry-run/JSON/stats/max-output/threads.
- **Optional OSREP/SREP dedup pipeline inside containers**: embedded MIT OSREP 0.0.23
  (`-m6`/v7, in-process, full + decoder-only) and optional external SREP driver
  (`--srep`, `--srep-path`, discovery/allowlist/3.94+ warning/temp isolation/cancel),
  filter metadata in container; raw `.lly`/`.loly`/`.lolz` stay pure v22c4b.
- **Encoder tuning**: AUTO model-context candidate (strictly smaller), ldmf blob omission
  without spans, copy-B/run descriptors, content-defined/backward-extension finder; quick
  20/20 ratio 0.70851, full 71/71 ratio 0.18524, 0 regressions.
- **Decoder hot paths**: fast rANS/LZ/ring/output paths, guarded SSE2 + scalar fallback,
  bulk copies/fills, tables; large-stream decode ~2.3x–4.4x faster, byte-identical,
  ASan/UBSan clean.
- **Release**: six binaries + archives (including docs/CONTAINER/SREP and OSREP license) +
  `SHA256SUMS`; selftest 67, Wine container/OSREP roundtrips exact.

## After 0.5.2

- **Verification follow-ups**: real `libsrep.so`/`srep.dll` runtime test, filter benchmark
  on larger real corpora, automated Windows 10/7/XP VM matrix.
- **Container features**: solid follow-ups (the `a --solid` mode itself is done,
  released in 0.8.0): encode blocks in parallel, one stream with parallel candidate passes for
  large blocks, `t`/`list` selection; metadata beyond v3 (ACLs, special files, absolute/escaping
  symlink policy); mixed-filter entries if useful; size/age/content-based selection.
- **Encoder tuning**: extra literal models, exposed model-context knobs,
  special-model price-optimal token selection, detector segmentation/width estimation,
  further ldmf/level tuning.
- **Decoder performance**: multithreaded decoding, SIMD/assembly beyond the 0.3.0 C fast
  paths, large-dictionary memory/cache tuning, more fuzz/sanitizer campaigns/long runs.
- **Windows/CLS**: Win32 CLS transfer worker (named events/mappings) for
  `unarc.exe`/Inno Setup, optional 32-bit `cls-lolz.dll`, full Windows VM test matrix,
  broader FreeArc/unarc tests, ACL/long-path polish.
- **Optional non-v22c4b extensions** (separate container/layer or future version):
  integrity/authentication, new models/features; release signing/attestation if wanted.

## Out of scope

- Older lolz versions (`v21a7`, `v22b8o`, etc.): discarded; v22c4b only.
- Reproducing original crash bugs; byte-identical encoder output.
- Reading ytool `.ytp` containers.
