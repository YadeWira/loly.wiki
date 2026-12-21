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
