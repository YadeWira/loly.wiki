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
- Next: C port of the `ldmf` encoder (plus `mtt1`/multi-stream), multistream `mtt0`
  threading, legacy FreeArc/CLS compatibility, then final benchmarks and release.

See [`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS) for release notes and
[[Progress]] for the current state.
