# Roadmap

Ideas and work items for **after 0.3.0**; not a compatibility promise. Full list and
details in [`docs/ROADMAP.md`](https://github.com/YadeWira/loly/blob/main/docs/ROADMAP.md).
Only lolz **v22c4b** is in scope.

## Priority order (Wira, 2026-12-21: easiest first, hardest last)

1. **Quick wins:** stale staging cleanup in `--clean-temps`, container filters/excludes,
   refresh 35-case benchmarks for 0.3.0, docs/CI hygiene. (Filter read/hash/pass/decode/
   sha256 progress and prompt OSREP cancellation landed on main after 0.3.0.)
2. **Medium:** container metadata policy, split volumes, streaming stdin/stdout,
   public library/API, OSREP v6/CLI + more params, `libsrep`, filter benchmarks,
   real Windows SREP test, reproducible/static builds and wider CI/platforms.
3. **Medium-hard (codec tuning):** encoder class 0/extra literal models/exposed knobs,
   special-model price selection, detector segmentation/width, ldmf/level tuning;
   decoder memory/cache tuning and more fuzzing/sanitizers.
4. **Hard:** optional container solid mode, multithreaded decoder, SIMD/assembly hot
   paths, real Windows 7/10/x86 VM matrix and FreeArc/unarc tests.
5. **Hardest / last:** Windows CLS transfer worker (`named events/mappings`), optional
   32-bit `cls-lolz.dll` (`ClsMain`), and optional non-v22c4b extensions (separate
   container/layer or future version). Reading ytool `.ytp` is discarded / not planned.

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

## After 0.3.0

- **Container polish**: optional solid/whole-container mode (currently per-entry
  independent streams), timestamps/permissions/ownership/hardlinks/xattrs, filters/
  excludes, per-entry and filter-step progress, stale staging cleanup in `--clean-temps`;
  split volumes (`name.lly.001`, `.002`, … whose concatenation remains valid v22c4b);
  streaming stdin/stdout and a documented public library/API.
- **Dedup pipeline refinements**: OSREP v6/CLI modes and more parameters, `libsrep.so`/
  `srep.dll` driver, real Windows SREP runtime testing, larger-corpus ratio/speed
  benchmarks; reading ytool `.ytp` containers is discarded / not planned.
- **Encoder tuning**: class 0 tokens, extra literal models, exposed model-context knobs,
  special-model price-optimal token selection, detector segmentation/width estimation,
  further ldmf/level tuning.
- **Decoder performance**: multithreaded decoding, SIMD/assembly beyond the 0.3.0 C fast
  paths, large-dictionary memory/cache tuning, more fuzz/sanitizer campaigns/long runs.
- **Windows/CLS**: Win32 CLS transfer worker (named events/mappings) for
  `unarc.exe`/Inno Setup, optional 32-bit `cls-lolz.dll`, real Windows 7/10/x86 VM test
  matrix, broader FreeArc/unarc tests, ACL/long-path polish.
- **Release engineering**: reproducible/static builds, full per-platform CI, macOS
  coverage, signatures/attestations, package manifests.
- **Optional non-v22c4b extensions** (separate container/layer or future version):
  integrity/authentication, metadata container, new models/features.

## Out of scope

- Older lolz versions (`v21a7`, `v22b8o`, etc.): discarded; v22c4b only.
- Reproducing original crash bugs; byte-identical encoder output.
