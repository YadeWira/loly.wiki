# Releases

Versions follow `x.y.z` (SemVer style). Each published release is a GitHub release with a
tag.

| version | date | highlights |
|---|---|---|
| [v0.1.0](https://github.com/YadeWira/loly/releases/tag/v0.1.0) | 2026-12-20 | **Decoder milestone.** Complete lolz v22c4b decoder in FPC+C behind `loly_encode`-ready ABI: `loly x`/`t`/`info`/`list`; format header/framing, adaptive rANS, LZ core, DXT/raw/o1 special models, ldmf; safe CLI with atomic writes, `--max-output`, JSON/stats; CI green; 112/112 core + 17/17 large fixtures, 100/100 differential fuzz, ASan/UBSan clean. Compression not implemented in this release. |

## Unreleased on `main` (after v0.1.0)

- Raw/store encoder (`loly a`): valid oracle-compatible streams using type `0x3F` raw-copy
  chunks + rANS chunk-header encoder; 20/20 encoder harness quick cases pass.
- Python reference encoder prototype (`tools/ref/lolz_refenc.py`): compressed type-0
  chunks with literals + greedy LZ, `cm=0`/`cm=1`, raw fallback (28/28 refdec, 30/30
  original decoder).
- Encoder verification harness (`tests/encode/`), fuzz/robustness tools (`tests/extra/`),
  `docs/re/encoder-core.md`, `docs/re/refenc-notes.md`, fixes to `refdec` (`-dt0` type 0x3e
  row) and DXT5 `dmY=4` cost in the C decoder, `oracle.sh` absolute-path support.
- In progress: C compressing encoder core, special-model/detection encoding, then
  `ldmf`/optimal parser/multithreading and the legacy FreeArc/CLS compatibility layer.

See [`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS) for release notes and
[[Progress]] for the current state.
