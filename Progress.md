# Progress

Status of the reconstruction of **lolz v22c4b** (last update: 2026-12-24, release 0.8.2).

0.6.0 (2026-12-23) replaces the progress display with one bar per file, adds sizes, ratio and time to success lines and advice to some errors, and requires FreePascal 3.2.4; stream formats are unchanged. It also makes compression faster: `loly a` uses automatic threads at levels 1-3 (one stream per 8 MiB of input) and one stream at 4-5, so very repetitive data of 16 MiB or more can compress several times worse at levels 1-3 (`--threads=1` restores the ratio). See [[Benchmarks]] and [[Testing]].

0.5.2 (2026-12-22) limits `loly x` by the destination's free space instead of 256 MiB when `--max-output` is not given (`t` and stdout are unlimited) and adds short options; streams and compression are unchanged. See [[Testing]].

0.5.1 (2026-12-22) lets the Windows x86 decoder run on XP and fixes non-ASCII file names on Windows; streams and compression are unchanged from 0.5.0. Checked on real Windows 10 and 7 (x64 full, x64 and x86 decoders) and XP (x86 decoder); see [[Testing]].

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

The "100 %" figures published up to 0.4.0 were wrong; the areas below are implemented and
tested, which is not a proof of completeness.

## Decoding

| area | progress | notes |
|---|---:|---|
| 9-byte settings header + `mtt0`/`mtt1` framing | implemented | bitfields, record ordering, terminator |
| Entropy layer (adaptive rANS) | implemented | 14/15/16-bit binary models, 7/8/9/16/32-symbol threshold models, resets |
| Core LZ grammar | implemented | literals, 16 match classes, rep cache, `cm=0` and `cm=1` |
| Detection and special models | implemented | DXT1/DXT3/DXT5 colour/alpha, raw 8/16/24/32, o1/position contexts, width hint |
| `ldmf` | implemented | blob format, state machine, virtual memory/temp spill |
| CLI decode/inspect | implemented | `x`, `t`, `info`/`list`, `selftest` |
| **Overall decoding** | implemented | 0.5.0: 50/50 original-unpackable test streams and 7 `-dt0` streams exact |

### Evidence

**0.5.0:** 57 original-packer streams (above), `tests/regress/`, selftest 91/91 on seven
builds, 130/130 encode jobs unpacked byte-exact by the original. The list below is from
earlier releases and did not catch the 0.5.0 fixes.

- **112/112** committed core fixtures byte-exact (or cleanly rejected where the fixture
  expects failure) with `build/loly`.
- **17/17** large fixtures (multi-block, `mtt1`, active `ldmf`, 6/16/21 MiB cases).
- **100/100** random differential fuzz cases against the original decoder oracle.
- **20/20** DXT feature probes (DXT1/3/5, `dmX`/`dmY` selectors), plus 88-probe feature campaign.
- **2,589** malformed/mutation cases: 0 violations (no crash, hang, traceback, partial or
  unbounded output).
- ASan + UBSan + LeakSanitizer clean on all 112 core fixtures; ~5,500 randomized malformed
  mutations clean.
- The reference Python decoder (`tools/ref/lolz_refdec.py`) passed the same corpus first and
  is kept as an executable specification.

### Known limits (not reproduced bugs)

- Streams produced with the legacy options `-lm1..4` (and `rt=2`) are rejected cleanly
  instead of decoded; the committed corpus marks those fixtures `safe`.
- 0.7.0: ROLZ (`rt=1`) streams are decoded, and `loly a --rolz` writes
  them (off by default). The original unpacker reads them; its packer accepts `-rt1` but
  was never seen to write a ROLZ token.
- `-dt0` streams (pseudo-type `0x3e`) **do decode byte-exact** here, although the original
  decoder page-faults on them (the packer encodes them with the fixed `0x0f` context row).
- Float chunk types 32–36 (states 9–13, `-dtf1`) are emitted by the packer; loly up to 0.4.0
  decoded them wrongly, fixed in 0.5.0.

## Encoding

0.5.0: encoder fixes, class 0 tokens, segmented L4/L5 candidate, default `--threads=1`.
The table below records earlier milestones; its sizes and counts are historical.

| area | status |
|---|---|
| Raw/store encoder (`loly a`, type `0x3F` raw-copy chunks) | done, oracle-compatible |
| Python reference encoder: literals + greedy LZ, `cm=0`/`cm=1`, raw fallback | done, validated (28/28 refdec, 30/30 original decoder) |
| C compressing encoder core: literals + greedy hash-chain LZ, `cm=0`/`cm=1`, raw fallback, multi-block/multi-chunk, `mtt0`/`mtt1` framing | **done** — 71/71 encode corpus (8.51 MB → 1.83 MB, ratio 0.2152), 20/20 quick with original oracle; 112/112 decoder fixtures, 137 CLI checks (0.2.0) |
| Presets `--level 1..5`, `--dict`, `--block-size`, `--parser-paths`, `--lmode` | done (applied to the LZ encoder) |
| Python special-model encoder prototype (types 1..7, 12..15: DXT1/3/5, raw 8/16/24/32, o1) | **done** — 109/109 refdec, 33/33 original oracle; matches/beats original on synthetic raw/DXT |
| C port of special models + automatic detection/classifier | **done** — `lolz_enc_models.{c,h}`: DXT1/3/5, raw 8/16/24/32 (`gm`), o1/pos-mod types; conservative auto-selection; 71/71 full corpus ratio **0.1856** (from 0.2152), 20/20 quick with oracle (ratio 0.7099); 53/53 forced cases match the prototype; 148 fallback fuzz cases exact |
| Optimal parser and price-based token selection | **done in Python and C** — `tools/ref/lolz_refenc_opt.py` (exact price model, greedy/lazy/optimal/auto; 28/28 fixtures, 40/40 bench, 19/19 oracle) and C `lolz_enc_parser.{c,h}` (price model 0 mismatches vs Python; `--parser-paths/--oh/--os/--fba/--fbb`; levels 1..5 map to greedy/lazy/auto + chains 64..192): full corpus ratio **0.1854** (from 0.1856), quick oracle ratio **0.7088**, text −5.92 %, exe −2.43 %, 0 regressions |
| Encoder differential fuzz/robustness | **done** — `tests/extra/encode_fuzz.py`: 167/167 cases pass, 24/24 original oracle, deterministic 167/167, 0 leaks/crashes |
| `ldmf` encoder | **done in Python and C** — Python prototype (`tools/ref/lolz_refenc_ldmf.py`: no-match blobs byte-identical 14/14, 12/12 streams, 21 MiB repeat 1,054,104 B vs original 1,054,527 B); C `lolz_enc_ldmf.{c,h}` integrated in `loly a` (`--ldmf=on/off`, `--ldmf-min-len/memory/parser`, per-thread blobs, spans, raw-safety, `mtt1` forces off). No-match blobs match prototype bytes; 21 MiB repeat L3 1,063,884 B vs 2,112,371 B ldmf0 / oracle 1,054,527 B; L1 detect-off 1,054,104 B (423 B below oracle); full corpus 71/71 ratio 0.1855 (0.1854 with ldmf off), quick oracle 20/20 ratio 0.7090 |
| Benchmarks vs original | **done** — `tools/bench/compare_lolz.py` + `docs/BENCHMARKS.md`: 35 cases × 4 loly variants, 30 oracle packs; L1/L3/L5 25.62/24.69/24.14 %, detection off +2.98 % bytes; original decoder accepted 28/28 checked loly streams ([details](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md)) |
| Legacy compatibility layer | **native FPC done** — `src/fpc/loly_compat.pas` + `loly compat pack/unpack` + argv0 aliases (`lolz_x64.exe`, `cls-lolz_x64.exe/x86.exe`, `loly-compat`), original option/config mapping, `CLS.ini`/`arc.ini`, atomic overwrite rules; `tests/cli/compat_smoke.sh` 277/277, native `--print-json` identical to Python prototype on 47 cases; Python prototype + CLS protocol mock kept as reference (109/109, 51 checks). Windows CLS transfer worker/DLL pending |
| Multithreaded/multi-stream `mtt0` (`--threads`) and true `mtt1` | **done** — C `--threads=N` (0 auto; effective cap 16): `mtt0` splits into per-thread streams (own models/ring/ldmf blob/H, round-major records; auto resolves `min(CPUs,16,len/2MiB)`), `mtt1` parallel independent blocks in a worker pool (inline `[V][H][L][data]`), deterministic for fixed options, progress/cancel shared; ASan/UBSan/TSan clean. 71/71 full 0.1855, quick oracle 20/20 0.7090; `--threads 4` quick 0.7183 (model-reset tradeoff), 71/71 0.1957; mtt0/mtt1 mt=4 oracle exact |
| Release 0.2.0 (Wave 11 audit) | metadata/version bumped to 0.2.0, NEWS/README/docs refreshed, stale stub claims fixed, compat wrappers committed, `--threads=0`=auto, audit report `docs/re/final-audit-0.2.0.md` (all suites pass); benchmarks refreshed (`docs/BENCHMARKS.md`) |
| Cross-platform binaries / release (Wave 12) | **done** — Linux x86_64 full (`loly`), Windows x64 full (`loly.exe`), Linux/Windows x64 decoder-only, Linux/Windows x86 decoder-only (capabilities 5, clean `a`/`bench`/`compat pack` refusal); Windows x64 verified under Wine 10 (112/112 fixtures, encoder matrix 22/22), Windows x86/x64 decoder-only 112/112 each under Wine; `tools/release/make_release.sh` stages six binaries + Linux tar.gz + Windows zip + `SHA256SUMS`; release published as v0.2.0; `docs/PLATFORMS.md` |
| Output extension policy | **done** — default `.lly`; `.loly` accepted alias; `.lolz` streams still accepted; extension does not control format detection; original-decoder acceptance of loly output is best-effort (raw v22c4b checked), original input support is permanent (Wira, 2026-12-21) |
| Release 0.3.0 (WP36 progress) | **done** — C/FPC progress ABI v2 (56-byte struct, appended total_input/processed_input/pass/pass_count), real encoder/decoder counters + worker aggregation, `--progress=auto|always|never`, `--no-progress`, TTY ASCII bar / redirected plain lines, `-q`/`--json` isolation, 206 CLI checks |
| Folders / `.llyc` container (WP37) | **done** — folder tree create/extract/list/info/test, per-entry v22c4b streams, manifest paths/sizes/SHA-256/manifest hash/options, empty dirs, safe paths, skip symlinks/special files with warnings, atomic staging, merge/`-f`, v1 read compat, content-magic detection, 279 container checks |
| OSREP/SREP dedup pipeline (WP40) | **done initial** — container v2 per-container/per-entry filter metadata; embedded OSREP 0.0.23 (MIT, v7/`-m6`, in-process, full + decoder-only) with `--osrep[=PARAMS]`; external SREP driver `--srep[=PARAMS]`/`--srep-path` (discovery, allowlist, 3.94+ warning, isolation/cleanup/cancel, size caps); raw streams unchanged; 285 checks (326 with local SREP); gaps: OSREP v6/CLI, libsrep, real Windows SREP runtime, solid/mixed |
| Encoder 0.3.0 tuning (WP38) | **done** — AUTO model-context candidate (strictly smaller only), ldmf blob omission without spans, copy-B/run descriptor selection, content-defined grid + backward-extension finder; quick 20/20 ratio **0.70851**, full 71/71 **0.18524** (from 0.18547), 0 regressions, deterministic; ~1.2x encode time |
| Decoder 0.3.0 performance (WP39) | **done** (single-threaded still) — inline rANS/fast renorm, guarded SSE2 thresholds + scalar fallback, ring/output bulk paths, length/distance tables; 112/112 fixtures, ASan/UBSan clean, ~2.3x–4.4x large-stream decode, byte-identical |
| OSREP filter progress/cancel (0.3.1 work, integrated in 0.4.0) | **done** — container `read+hash`, OSREP `pass 1/3..3/3`, `unfilter osrep`, `sha256` stages; OSREP hooks (`osrep_format` progress/cancel) polled per 256 KiB piece/block/decode chunk and 64 KiB read/hash chunks; Ctrl+C exits 128+sig promptly with no temp/output; SREP static filter stage; srep smoke 296 (337 with local SREP); docs/NEWS/tests updated |
| 0.3.0 binaries/tests | **done** — six targets built, selftest 67; Linux x86/x64 decoder-only 67/67; Wine 10 Windows x64/x86 full+decoder selftests 67/67, container and OSREP roundtrips exact; release staging updated with docs/OSREP licenses |
| Container polish (WP41, 0.4.0) | **done** — `--clean-temps` removes stale `.loly-tmp-<pid>-<seq>` staging directories as well as temp files (lstat/ownership/mtime/dead-PID checks; Windows attributes/reparse); repeatable `--include=GLOB`/`--exclude=GLOB` (case-sensitive full relative path, `*` crosses `/`, `?` one UTF-8 char, literal otherwise; excludes prune subtrees, includes keep ancestors/matching dirs; empty container valid; selection on unfiltered raw file exit 2) |
| Container metadata v3 (WP44, 0.4.0) | **done** — default `a` byte-identical v2; `--metadata=basic` mtime+ns + rwx/sticky; `--metadata=full` + POSIX uid/gid, hardlinks, validated relative symlinks, `user.*` xattrs (Windows subset); `x --no-metadata`/`--metadata=none`; strict parse/caps/metadata SHA-256; verify content/hardlinks first, dir metadata deepest-first, hardlink fallback, merge symlink traversal refusal; list/info/JSON exposure; decoder-only extraction incl. split |
| Split volumes (WP45, 0.4.0) | **done** — `a --split=SIZE` (1 KiB..1 TiB, max 100000 parts) contiguous `.001`... for raw `.lly` and `.llyc` (no base file; concatenation byte-identical; staged atomic publish; no-clobber/`-f` stale higher regular parts); auto `.001` reading (reject direct `.002`, gaps, ambiguous/noncanonical names, symlinks; multi-part container reader + streaming raw decode); decoder-only read; stdin+split; `--split` with `-o -` exit 2; legacy compat no split; v3+filters |
| Streaming + public API (WP46, 0.4.0) | **done** — stdin `-` spooled for `a`/`x`/`t`/`info`/`list`/`bench`; `-o -` raw stdout for `a`/`x` (status/progress stderr; `--json` with `-o -` exit 2; container output/extraction to stdout, filter/include/metadata stdin `a`, split to stdout rejected exit 2); Windows binary pipes; `src/c/loly.h`, `docs/API.md`, `make lib`/`lib-linux-x64-decoder`, C/Pascal examples, `api_smoke` 19; ABI 2, `loly_decode_stream`/`loly_inspect_stream`; `a -o -` verifies before emit, `x -o -` partial-prefix documented |
| OSREP/SREP (WP43 + 0.3.1, 0.4.0) | **done** — OSREP 0.0.23 v7/`-m6` default unchanged + v6 `m0..m5`/`mx` and `minlen/block/digest/stride/chain/threads/seed/dup` (strict validation, decode caps, decoder-only, progress/cancel hooks); SREP shared-library driver `libsrep.so`/`.so.*`/`.dylib`/`srep.dll` (`srep_run`/`srep_version`), path suffix selection, library-first discovery, temp/null/stderr handling; real SREP 3.95 Windows (Wine) and 3.96 Linux verified, old-version warning, fake libs verified; real `libsrep` runtime unverified, in-process call not interruptible; filter progress/cancel (`read+hash`, passes, `unfilter`, `sha256`, tags) integrated |
| Reproducible/static/CI (WP47, 0.4.0) | **done** — `SOURCE_DATE_EPOCH` default 1797811200, deterministic C/FPC `-Xs`/zero PE timestamps, deterministic archives/`SHA256SUMS`; `static-linux-x64`, `static-linux-x64-decoder`, `static-linux-x86`, `check_static`; `make check_repro` / `check_repro.sh` PASS all 9 target pairs + `--release`; CI 5 jobs (Linux x64, Windows x64, Linux/Windows x86 decoder, repro-static, macOS CI passed on main `7d1fef3`; Windows imports only system DLLs |
| Benchmarks (WP42, 0.4.0) | **done** — refreshed 35-case campaign (245/245 exact, 32/32 original decode, 49/49 acceptance; aggregate L3 24.685%, L5 24.138%, L1 25.618%; decode ~2x faster vs v0.2.0; encode timing caveat); new `FILTERS-BENCH.md` + `bench_filters.py` (34 cases raw vs OSREP/SREP, all roundtrips exact); both measured with 0.3.0 codec unchanged in 0.4.0 |
| 0.4.0 tests/release (WP48) | **done** — 503 CLI, 828 container (Linux+Wine+decoder-only; ~800 Linux-only), 521 srep (516 without decoder-only; real SREP skipped in merge suite), 19 API, 277 compat, 112/112 decoder, selftest 91; six targets + three static Linux targets built; Wine 10 selftests 91/91 and v3 full/split roundtrips; NEWS/README/roadmap/docs/wikis refreshed |
| Solid containers (0.8.0) | **done** — `a --solid[=SIZE]`, container version 4 (files share a stream per block, default 64 MiB, ordered by extension/name), `x --include/--exclude`; default containers byte-identical; older loly refuse version 4. Five source snapshots: 2.15 MiB per file vs 0.27 MiB solid, compression 6x and extraction 20x faster (no turbo, loaded machine) |
| Remaining after 0.4.0 | metadata beyond v3 (ACLs/special files/absolute symlinks); encoder class 0/extra models/exposed knobs, special-model price selection, detector/ldmf tuning; decoder multithreading/SIMD/cache tuning and more fuzz; real Windows 10/7/x86 VM matrix (manual checks done in 0.5.1), FreeArc/unarc tests, Windows CLS transfer worker/DLL; real `libsrep` runtime and larger filter benchmarks; optional non-v22c4b extensions. Older lolz versions and `.ytp` are out of scope |

Encoder targets are format validity and compatibility first, then ratio/speed. Per the
project policy, the encoder does **not** need to be byte-identical to the original packer,
and improvements (better ratio, fixed bugs) are welcome.

See [[Releases]] for what is published: `0.1.0` decoder milestone; `0.2.0` encoder, legacy compat and cross-platform binaries; `0.3.0` folders/container, OSREP/SREP filters, live progress and codec tuning; `0.4.0` container metadata v3, split volumes, streams/public API, OSREP v6/SREP library, reproducible/static builds and current benchmarks.
