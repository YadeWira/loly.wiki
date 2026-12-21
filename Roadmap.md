# Roadmap

Ideas and work items for **after 0.2.0**; not a compatibility promise. Full list and
details in [`docs/ROADMAP.md`](https://github.com/YadeWira/loly/blob/main/docs/ROADMAP.md).
Only lolz **v22c4b** is in scope.

## Completed in 0.2.0 (Wave 12)

- Cross-platform binaries following the lolz philosophy: Linux/Windows x86_64 main
  binaries (encode + decode) and Linux/Windows x86/x86_64 decoder-only binaries.
- Release staging (`tools/release/make_release.sh`): six binaries, Linux/Windows archives
  with docs, `SHA256SUMS`; output default `.lly` (`.loly` alias, `.lolz` input forever);
  CI updated; Wine 10 verification.

## Planned for 0.3.0 (requested by Wira, 2026-12-21)

- **Live progress bar and operation details** for `a`/`x` (optionally `t`/`bench`): use
  the existing C codec progress callback (`input_bytes`, `output_bytes`, `total_output`,
  `stage` = input/header/decode/encode/verify/output/done) instead of cancellation-only.
  Show percentage when total is known, bytes in/out, stage, elapsed, throughput and ETA
  where meaningful, per-file and overall for multi-file runs. UX: `--progress=auto|always|never`
  (or `--no-progress`), auto only on interactive TTY, plain/ASCII fallback for
  non-TTY/Windows, `-q` suppresses, progress on stderr only so `--json` stdout is never
  polluted; keep final lines/summary/`--stats`, add formatting/stage/cadence tests and
  keep callback overhead low.

## After 0.2.0

- **CLI / container**:
  - **folder/directory support (requested by Wira, 2026-12-21)**: compress a directory
    tree and extract/verify/list it recreating paths and file names; safe path rules
    (no absolute/`..`/symlink escapes), empty directories, filters, overwrite/merge
    rules, Windows case collisions, per-entry progress; single-file raw streams unchanged;
  - split volumes (`name.lly.001`, `.002`, …): CLI transport layer, concatenated parts
    remain a valid v22c4b stream;
  - multi-file container (separate format with distinct magic/signature — extension to be
    decided; `.lly`/`.loly`/`.lolz` stay reserved for raw streams — manifest/hashes/safe
    extraction; per-entry streams first, optional solid mode later); basis for folder
    support;
  - **optional srep/OSREP dedup pipeline (design agreed with Wira, 2026-12-21; WP40)**:
    opt-in pipeline/container layer with filter `none`/`osrep`/`srep`, method/params/version;
    compress = dedup -> lolz v22c4b, decompress = inverse; `t`/`info`/`list` show filter;
    atomic/temp-clean/cancel/deterministic; raw `.lly`/`.loly`/`.lolz` unchanged pure
    v22c4b. OSREP (MIT) embedded in-process (v6/v7, `-m6` default, self-contained decode);
    SREP (proprietary) optional external driver `srep64`/`srep.exe` or `libsrep` 3.97+
    (require 3.94+, clear fallback when absent, decode uses same driver); start per-entry,
    solid later; benchmark vs `ldmf`. Reading ytool `.ytp` is separate scope;
  - stdin/stdout streaming and a documented public library/API.
- **Encoder tuning**: class 0 (rep len-1) and class 11 (rolz), extra literal models,
  model-context knobs (`-bc/-bm/-bl*`), special-model DP prices, finer detector
  segmentation/width estimation, ldmf copy-B/run command selection, more level tuning.
- **Decoder performance**: multithreaded decode, SIMD/assembly hot paths, large-dict
  memory tuning; more fuzz/sanitizer campaigns.
- **Windows/CLS**: Win32 CLS transfer worker (named events/mappings) for
  `unarc.exe`/Inno Setup, optional 32-bit `cls-lolz.dll`; Windows 7/10/x86 VM matrix.
- **Release engineering**: static/reproducible builds for all targets, CI per platform,
  checksums/signatures, macOS/build-host coverage.
- **Optional non-v22c4b extensions** (only as a separate container/layer or future
  version): integrity/authentication, metadata container, new models/features.

## Out of scope

- Older lolz versions (`v21a7`, `v22b8o`, etc.): discarded; v22c4b only.
- Reproducing original crash bugs; byte-identical encoder output.
