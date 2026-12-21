# Releases

Versions follow `x.y.z` (SemVer style). Each published release is a GitHub release with a
tag.

| version | date | highlights |
|---|---|---|
| [v0.1.0](https://github.com/YadeWira/loly/releases/tag/v0.1.0) | 2026-12-20 | **Decoder milestone.** Complete lolz v22c4b decoder in FPC+C behind `loly_encode`-ready ABI: `loly x`/`t`/`info`/`list`; format header/framing, adaptive rANS, LZ core, DXT/raw/o1 special models, ldmf; safe CLI with atomic writes, `--max-output`, JSON/stats; CI green; 112/112 core + 17/17 large fixtures, 100/100 differential fuzz, ASan/UBSan clean. Compression not implemented in this release. |

## Unreleased on `main` (after v0.1.0)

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
- Encoder verification harness (`tests/encode/`), fuzz/robustness tools (`tests/extra/`),
  `docs/re/encoder-core.md`, `docs/re/refenc-notes.md`, `docs/re/refenc-models-notes.md`,
  fixes to `refdec` (`-dt0` type 0x3e row) and DXT5 `dmY=4` cost in the C decoder,
  `oracle.sh` absolute-path support.
- In progress (Wave 7): C port of the special models + automatic detection, Python optimal
  parser prototype, encoder differential fuzz/robustness; then `ldmf`, multistream/threads
  and the legacy FreeArc/CLS compatibility layer.

See [`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS) for release notes and
[[Progress]] for the current state.
