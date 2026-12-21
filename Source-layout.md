# Source layout

| path | contents |
|---|---|
| `src/fpc/` | FreePascal CLI and safety layer: `loly.lpr`, `loly_cli.pas`, `loly_commands.pas`, `loly_compat.pas` (legacy CLI/CLS.ini/arc.ini + argv0 aliases), `loly_container.pas` (`.llyc` v1/v2 manifest/entries/paths), `loly_filter.pas` (OSREP embedded/SREP external pipeline), `loly_sha256.pas`, `loly_sys.pas`, `loly_util.pas`, `loly_capi.pas`, `loly_defs.pas` |
| `src/c/loly_dec.h` | stable C ABI between FPC and the codec (`loly_decode`, `loly_inspect`, `loly_encode`, capabilities) |
| `src/c/loly_dec.c` | decoder ABI entry points and orchestration (`src/c/lolz_*` modules below) |
| `src/c/loly_enc.c` | encoder ABI entry points and orchestration |
| `src/c/loly_dec_only.c` | decoder-only build stub for `loly_encode` (returns not implemented), excluded from full builds |
| `contrib/osrep/` | vendored MIT OSREP 0.0.23 units/objects (`LICENSE`, `VERSION`, attribution) linked into full/decoder-only builds |
| `src/c/lolz_common.{c,h}` | input readers (BUFFER/FD/FILE*/PATH), sink writer, error/struct helpers |
| `src/c/lolz_framing.{c,h}` | 9-byte settings header, block/stream framing |
| `src/c/lolz_rans.{c,h}`, `lolz_enc_rans.{c,h}` | adaptive rANS decoder/encoder primitives |
| `src/c/lolz_lz.{c,h}` | LZ core decode: tokens, match classes, literal/rep models |
| `src/c/lolz_models.{c,h}` | detection dispatch, DXT and raw special models |
| `src/c/lolz_ldmf.{c,h}` | ldmf blob decoding, state machine, virtual memory |
| `src/c/lolz_enc_lz.{c,h}`, `lolz_enc_stream.{c,h}`, `lolz_enc_rans.{c,h}` | encoder LZ/token grammar, stream orchestration/settings/framing (and special models when ported) |
| `src/c/lolz_enc_models.{c,h}` | C special-model/detection encoder |
| `src/c/lolz_enc_parser.{c,h}` | C optimal/lazy parser with exact pre-update price model |
| `src/c/lolz_enc_ldmf.{c,h}` | C ldmf blob/span encoder |
| `src/c/lolz_tables.{c,h}` | **generated** static tables (do not edit; regenerate with `tools/tables/extract_tables.py`) |
| `src/c/lolz_port.h` | portable OS glue (mutex/thread/CPU count/monotonic clock for POSIX and Win64) |
| `src/c/README.md` | module map, ABI contract, build conventions |
| `tools/ref/` | Python reference decoder `lolz_refdec.py`; encoder prototypes `lolz_refenc.py`, `lolz_refenc_models.py`, `lolz_refenc_opt.py`, `lolz_refenc_ldmf.py`; notes in `docs/re/refenc-*-notes.md` |
| `tools/tables/` | table extractor, manifest, verifier |
| `tools/bench/` | benchmark suite comparing loly with the original binaries |
| `tools/compat/` | legacy CLI/CLS.ini/arc.ini translator, wrappers, CLS protocol mock |
| `tools/oracle/` | Wine oracle wrapper for the original binaries |
| `tools/toolchain/` | local i386 FPC/minGW toolchain setup script + notes (no binaries committed) |
| `tools/release/` | release staging script (`make_release.sh`): six binaries, archives, `SHA256SUMS` |
| `tests/fixtures/` | 112 committed core fixtures + manifests/inputs |
| `tests/decoders/loly.sh` | wrapper used by the differential harness |
| `tests/decoders/loly32.sh` | Linux x86 decoder-only wrapper for the differential harness |
| `tests/cli/container_smoke.sh`, `tests/cli/srep_smoke.sh` | container/folder and OSREP/SREP suites (run by `make check`) |
| `tests/fixtures/containers/` | committed v1 and embedded-OSREP `.llyc` fixtures |
| `tests/run_diff.sh` / `run_diff.py` | corpus differential harness |
| `tests/gen_corpus.py`, `tests/oracle_ref.sh` | fixture generator and oracle verification |
| `tests/encode/` | encoder verification harness (`run_encode_diff.py`, README) |
| `tests/extra/` | fuzz, mutation and feature-probe tools |
| `tests/cli/` | CLI smoke tests |
| `docs/CLI.md` | CLI specification |
| `docs/PROJECT.md` | project context, decisions, rules, status |
| `docs/re/` | reverse-engineering reports (see [[Reverse engineering|Reverse-engineering]]) |
| `docs/BENCHMARKS.md` | benchmark methodology and current numbers |
| `docs/PLATFORMS.md` | platform matrix, cross-build toolchains, Wine results, limitations |
| `docs/CONTAINER.md` | `.llyc` container v1/v2 binary format, safety rules, CLI behavior, limits |
| `docs/SREP.md` | OSREP embedded / external SREP dedup filter design, CLI, limits |
| `docs/ROADMAP.md` | post-0.2.0 future ideas |
| `docs/compat.md` | legacy compatibility requirements, mappings and CLS protocol notes |
| `docs/encode-testing.md` | encoder validation strategy |
| `Makefile` | build, debug, check targets |
| `.github/workflows/ci.yml` | CI workflow |
| `NEWS`, `README.md`, `LICENSE` | release notes, overview, MIT license |
