# Source layout

| path | contents |
|---|---|
| `src/fpc/` | FreePascal CLI and safety layer: `loly.lpr`, `loly_cli.pas`, `loly_commands.pas`, `loly_compat.pas` (legacy CLI/CLS.ini/arc.ini + argv0 aliases), `loly_container.pas` (`.llyc` v1/v2/v3 manifest/entries/metadata/paths), `loly_parts.pas` (split-volume reader/writer), `loly_filter.pas` (OSREP embedded v7/v6 + SREP executable/library pipeline), `loly_sha256.pas`, `loly_sys.pas` (POSIX/Windows OS layer, static stdin/stdout pipes), `loly_util.pas`, `loly_capi.pas` (public Pascal facade), `loly_defs.pas` |
| `src/c/loly.h` | public convenience header (includes `loly_dec.h`) |
| `src/c/loly_dec.h` | stable C ABI between FPC and the codec (`loly_decode`, `loly_decode_stream`, `loly_inspect`, `loly_inspect_stream`, `loly_encode`, capabilities; ABI 2) |
| `src/c/loly_dec.c` | decoder/inspect ABI entry points, streaming reader, orchestration (`src/c/lolz_*` modules below) |
| `src/c/loly_enc.c` | encoder ABI entry points and orchestration |
| `src/c/loly_dec_only.c` | decoder-only build stub for `loly_encode` (returns not implemented), excluded from full builds |
| `contrib/osrep/` | vendored MIT OSREP 0.0.23 units/objects (v7 `-m6` and v6 `m0..m5`; `LICENSE`, `VERSION`, attribution) linked into full/decoder-only builds |
| `src/c/lolz_common.{c,h}` | input readers (BUFFER/FD/FILE*/PATH), sink writer, error/struct helpers |
| `src/c/lolz_framing.{c,h}` | 9-byte settings header, block/stream framing |
| `src/c/lolz_rans.{c,h}`, `lolz_enc_rans.{c,h}` | adaptive rANS decoder/encoder primitives |
| `src/c/lolz_lz.{c,h}` | LZ core decode: tokens, match classes, literal/rep models |
| `src/c/lolz_models.{c,h}` | detection dispatch, DXT and raw special models |
| `src/c/lolz_ldmf.{c,h}` | ldmf blob decoding, state machine, virtual memory |
| `src/c/lolz_enc_lz.{c,h}`, `lolz_enc_stream.{c,h}`, `lolz_enc_rans.{c,h}` | encoder LZ/token grammar, stream orchestration/settings/framing |
| `src/c/lolz_enc_models.{c,h}` | C special-model/detection encoder |
| `src/c/lolz_enc_parser.{c,h}` | C optimal/lazy parser with exact pre-update price model |
| `src/c/lolz_enc_ldmf.{c,h}` | C ldmf blob/span encoder |
| `src/c/lolz_tables.{c,h}` | **generated** static tables (do not edit; regenerate with `tools/tables/extract_tables.py`) |
| `src/c/lolz_port.h` | portable OS glue (mutex/thread/CPU count/monotonic clock for POSIX and Win64) |
| `src/c/README.md` | module map, ABI contract, build conventions |
| `examples/` | `loly_c_api_demo.c` and `loly_pascal_demo.pas` (built by `make examples`) |
| `tools/ref/` | Python reference decoder `lolz_refdec.py`; encoder prototypes `lolz_refenc.py`, `lolz_refenc_models.py`, `lolz_refenc_opt.py`, `lolz_refenc_ldmf.py`; notes in `docs/re/refenc-*-notes.md` |
| `tools/tables/` | table extractor, manifest, verifier |
| `tools/bench/` | `compare_lolz.py`/`compare_lolz.sh` codec benchmark suite and `bench_filters.py` OSREP/SREP filter benchmark |
| `tools/compat/` | legacy CLI/CLS.ini/arc.ini translator, wrappers, CLS protocol mock |
| `tools/oracle/` | Wine oracle wrapper for the original binaries |
| `tools/toolchain/` | local i386 FPC/minGW toolchain setup script + notes (no binaries committed) |
| `tools/release/` | `make_release.sh` (six binaries, archives, deterministic `SHA256SUMS`), `check_repro.sh` (reproducibility check) |
| `tests/fixtures/` | 112 committed core fixtures + manifests/inputs; container fixtures in `tests/fixtures/containers/` (v1 and embedded-OSREP `.llyc`) |
| `tests/decoders/loly.sh`, `loly32.sh` | wrappers used by the differential harness (Linux x64, Linux x86 decoder-only) |
| `tests/cli/` | `cli_smoke.sh`, `container_smoke.sh`, `srep_smoke.sh`, `compat_smoke.sh` (run by `make check` except compat) |
| `tests/api_smoke.sh` | public library/API smoke checks (19 checks; run by `make check`) |
| `tests/run_diff.sh` / `run_diff.py` | corpus differential harness |
| `tests/gen_corpus.py`, `tests/oracle_ref.sh` | fixture generator and oracle verification |
| `tests/encode/` | encoder verification harness (`run_encode_diff.py`, README) |
| `tests/extra/` | fuzz, mutation and feature-probe tools |
| `docs/CLI.md` | CLI specification (streams, split, metadata, filters, JSON, exits) |
| `docs/PROJECT.md` | project context, decisions, rules, status |
| `docs/API.md` | public C/Pascal library contract, examples, limits |
| `docs/re/` | reverse-engineering reports (see [[Reverse engineering|Reverse-engineering]]) |
| `docs/BENCHMARKS.md` | benchmark methodology and current numbers (35-case campaign) |
| `docs/FILTERS-BENCH.md` | raw `.lly` vs OSREP/SREP `.llyc` benchmark (34 cases) |
| `docs/PLATFORMS.md` | platform matrix, static/repro builds, CI matrix, Wine results, limitations |
| `docs/CONTAINER.md` | `.llyc` container v1/v2/v3 binary format, metadata, split volumes, safety rules, limits |
| `docs/SREP.md` | OSREP embedded (v7/v6) / SREP executable+library dedup filter design, CLI, limits |
| `docs/ROADMAP.md` | completed 0.4.0 items and future work after 0.4.0 |
| `docs/compat.md` | legacy compatibility requirements, mappings and CLS protocol notes |
| `docs/encode-testing.md` | encoder validation strategy |
| `Makefile` | build, lib, examples, static/decoder targets, check, check_static, check_repro |
| `.github/workflows/ci.yml` | 5-job CI workflow (Linux x64, Windows x64, Linux/Windows x86 decoder, repro-static, macOS) |
| `NEWS`, `README.md`, `LICENSE` | release notes, overview, MIT license |
