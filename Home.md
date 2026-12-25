# loly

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

**loly** is an MIT-licensed, open-source reverse-engineering reconstruction of **lolz v22c4b**,
the closed-source universal compressor by ProFrager (Krinkels.org, 2016–2018; last public
build 2018-12-30). The project appears abandoned by its creator (not confirmed) and only
Windows binaries remain;
loly keeps lolz streams readable **and writable** on current systems with its own
implementation (unofficial, built by reverse engineering; see
[NOTICE](https://github.com/YadeWira/loly/blob/main/NOTICE)) in **FreePascal + C** (FreePascal for the safety-critical layer, C for codec
hot paths). No external dynamic libraries; OSREP 0.1.3 (MIT) is vendored in
`contrib/osrep/`. Version **0.9.1** (fixes folder archiving silently leaving files out; 0.9.0: new progress block and summary, `--no-color`; 0.8.3: multithreaded decoding: `x` and `t` several times faster on large files; 0.8.2: much faster filtered containers, OSREP 0.1.3; 0.8.1: one-file containers extract as files, safer -f; 0.8.0: solid containers, better ratio for images/audio/executables; macOS support theoretical; 0.7.0: opt-in `--rolz` and ROLZ decoding; 0.6.0: faster compression with automatic threads at levels 1-3, one progress bar per file, clearer messages, built with FreePascal 3.2.4; 0.5.2 limited extraction by free disk space instead of 256 MiB, short options; 0.5.1 brought the Windows XP x86 decoder and non-ASCII names on Windows; 0.5.0 brought
decoder/encoder correctness fixes, smaller L4/L5 output and a default of one thread) is
released with prebuilt Linux/Windows binaries; loly writes new compressed files with the
default **`.lly`** extension (`.loly` alias), while original **`.lolz`** streams remain
accepted.

The reference binaries are **not** redistributed. They are used only as an oracle during
reverse engineering and verification. SREP (proprietary) is also not bundled.

## Progress

| part | progress |
|---|---:|
| **Decoding** (lolz v22c4b streams) | verified on 50/50 original-unpackable streams (100 KB - 70 MB) plus 7 `-dt0` streams; not proven complete |
| Encoding (lolz v22c4b core) | working; 130/130 test jobs unpacked byte-exact by the original |
| Release binaries (Linux/Windows x64 full; x86+x64 decoder-only; release ships 6 binaries; source adds 3 static Linux targets) | **100 %** |
| CLI extras (0.3.0 + 0.4.0): progress, `.llyc` v1–v3 containers, OSREP/SREP filters, split volumes, stdin/stdout streams, metadata, API | **done** (v3 metadata/split/streams/API; no solid mode, single-threaded decoder) |
| Reproducible/static builds + CI (5 jobs) | **done** (macOS CI passed on main `7d1fef3`) |

0.5.0 fixes decoder and encoder mistakes that loly-only round-trips could not show (see
above and [[Releases]]). Levels 4 and 5 are about 1 % smaller than 0.4.0 on a 134-file
corpus sample and cost about 2.7-2.9x the CPU time; L1 and L3 speed is essentially unchanged.
Since 0.6.0 the default is automatic threads at levels 1-3 (at least 8 MiB of input each) and one stream at 4-5; very repetitive data compresses several times worse with more than one stream, `--threads=1` avoids it. Current numbers are in [[Benchmarks]]. Remaining work:
[[Roadmap]].

**0.4.0 additions** (WP41–WP48, includes the unreleased 0.3.1 OSREP progress/cancel work):

- **Container polish (WP41):** `--clean-temps` removes stale `.loly-tmp-<pid>-<seq>`
  staging directories as well as temp files (safe lstat/ownership/mtime/dead-PID checks;
  Windows attributes/reparse points documented); repeatable `--include=GLOB` /
  `--exclude=GLOB` entry selection (case-sensitive full relative path, `*` crosses `/`,
  `?` one UTF-8 char, literal otherwise; excludes win/prune; empty container valid;
  selection on an unfiltered raw file rejected exit 2).
- **Container metadata v3 (WP44):** default `a` remains byte-identical v2;
  `--metadata=basic` adds mtime+ns and rwx/sticky modes; `--metadata=full` adds POSIX
  uid/gid, hardlinks, validated relative symlinks and `user.*` xattrs (Windows subset);
  `x --no-metadata`/`--metadata=none` suppresses applying metadata; strict parsing/caps/
  metadata SHA-256, content verification first, hardlink fallback, merge symlink refusal;
  `list`/`info`/JSON expose policy/features/entries; decoder-only extracts v3.
- **Split volumes (WP45):** `a --split=SIZE` (1 KiB..1 TiB, max 100000 parts) writes
  contiguous `BASE.001`, `.002`, ... parts for raw `.lly` and `.llyc` (no base file;
  concatenation byte-identical to unsplit output); staged atomic publish, no-clobber/`-f`
  stale higher-part cleanup; `x`/`t`/`info`/`list` auto-read from `.001` (gap/ambiguity/
  symlink rejection, multi-part container reader, streaming raw decode); decoder-only
  reads split input; `--split` with `-o -` exit 2.
- **Streaming stdin/stdout and public API (WP46):** stdin `-` spooled to registered temp
  for `a`/`x`/`t`/`info`/`list`/`bench`; `-o -` raw stdout for `a`/`x` with status/progress
  on stderr (`--json` with `-o -` exit 2); container output/extraction to stdout and
  filter/include/metadata stdin options rejected (exit 2); Windows binary pipes; public
  C/Pascal library (`src/c/loly.h`, `docs/API.md`, `make lib`/`lib-linux-x64-decoder`,
  examples, 19 API checks, ABI 2, no stream checksum).
- **OSREP/SREP (WP43 + 0.3.1):** OSREP (0.1.3 since 0.8.2) keeps v7/`-m6` default and adds v6
  `m0..m5`/`mx` modes plus `minlen/block/digest/stride/chain/threads/seed/dup` (strict
  validation, decode caps, decoder-only decode, progress/cancel hooks); SREP shared-library
  driver (`libsrep.so`/`.so.*`/`.dylib`/`srep.dll`, `srep_run`/`srep_version`), path suffix
  selection and library-first discovery; real SREP 3.95 Windows (Wine) and 3.96 Linux
  verified, real `libsrep` unverified; filter progress (`read+hash`, passes, `unfilter`,
  `sha256`, `[osrep]`/`[srep]` tags) and prompt SIGINT/TERM/HUP cancellation.
- **Reproducible/static/CI (WP47):** `SOURCE_DATE_EPOCH` default 1797811200, deterministic
  flags/FPC `-Xs`/zero PE timestamps, deterministic archives/`SHA256SUMS`;
  `static-linux-x64`, `static-linux-x64-decoder`, `static-linux-x86`, `check_static`;
  `make check_repro` / `check_repro.sh` (9 target pairs + `--release`); CI 5 jobs (Linux
  x64, Windows x64, Linux/Windows x86 decoder, repro-static, macOS); Windows
  imports only system DLLs.
- **Benchmarks (WP42):** refreshed 35-case campaign (`docs/BENCHMARKS.md`: 245/245 exact,
  32/32 original decode, 49/49 acceptance; aggregate L3 24.685%, L5 24.138%, L1 25.618%;
  decode ~2x faster than v0.2.0; encode timing caveat) and new `docs/FILTERS-BENCH.md` +
  `tools/bench/bench_filters.py` (34 cases raw `.lly` vs OSREP/SREP `.llyc`; filters help
  repetitive/far-repeat/raw-like generated cases, overhead otherwise; all roundtrips
  exact). Both measured with the 0.3.0 codec, unchanged in 0.4.0.
- **0.3.0 remains included:** live progress (`--progress=auto|always|never`,
  `--no-progress`, ABI v2 progress struct), folders/`.llyc` v1/v2, embedded OSREP and
  external SREP filters, encoder ratio/ldmf tuning and decoder hot-path speedups.

Output extension policy: `loly a` defaults to **`.lly`**; `.loly` is accepted as an alias
and original **`.lolz`** streams remain accepted for `x`/`t`/`info`/`list`. Format
detection does not depend on the extension (any valid v22c4b stream is parsed); only the
default output name uses the suffix. loly output stays a valid v22c4b stream checked
against the original decoder on a best-effort basis (not promised forever); reading
original `.lolz` streams is permanent.

```sh
make                          # build/loly (FreePascal + C + vendored OSREP, no external libs)
make check                    # CLI + container + srep + API smoke suites
make lib                      # build/lib-linux-x64/libloly.a (public C/Pascal library)
make windows-x64              # Windows x64 full build -> build/windows-x64/loly.exe
make linux-x86 windows-x86 linux-x64-decoder windows-x64-decoder  # decoder-only
make static-linux-x64 static-linux-x64-decoder static-linux-x86  # static Linux
make check_static check_repro # static and reproducible build checks
./build/loly a file           # compress -> file.lly
./build/loly x file.lly       # decompress; also strips .loly/.lolz
./build/loly a folder         # folder tree -> folder.llyc container (v2)
./build/loly a --metadata=full folder          # v3 metadata container
./build/loly a --split=64M file                # file.lly.001, .002, ...
./build/loly a --osrep data.bin                # single-entry .llyc with embedded OSREP
./build/loly a --osrep=mode=m3,block=64K dir   # OSREP v6 mode
./build/loly a --srep --srep-path=./libsrep.so dir  # SREP shared-library driver
cat in.bin | ./build/loly a - -o - > stream.lly     # stdin/stdout pipes
./build/loly --progress=always a file
./build/loly t file.lolz      # test/verify an original stream without writing
./build/loly info file.lolz   # inspect the 9-byte header and stream info
./build/loly selftest         # 91 checks
tests/run_diff.sh -- tests/decoders/loly.sh   # differential fixtures
tools/release/make_release.sh                 # build/stage release artifacts in dist/
```

## Pages

- [[Progress]] — decoding/encoding progress and evidence.
- [[Using loly|Using-loly]] — commands, switches, exit codes, examples.
- [[Container and folders|Container]] — `.llyc` format, v3 metadata, split volumes, safety rules.
- [[OSREP and SREP filters|SREP]] — optional dedup pipeline inside containers (v7/v6, executable/library).
- [[Format]] — the lolz v22c4b stream format at a glance.
- [[Reverse engineering|Reverse-engineering]] — history and findings.
- [[Safety and robustness|Safety-and-robustness]] — malformed inputs, atomic writes, fuzzing.
- [[Building]] — toolchain, build targets, static/repro, tests, CI.
- [[Source layout|Source-layout]] — where everything lives.
- [[Testing]] — fixture corpus, differential harness, encoder harness, fuzz tools.
- [[Benchmarks]] — loly vs original lolz (ratio, speed), current numbers.
- [[Compatibility]] — legacy CLI, `CLS.ini`/FreeArc and CLS protocol status.
- [[Roadmap]] — completed work and future ideas.
- [[Releases]] — versions and changes.
- [[FAQ]] — common questions.

Repository docs: [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md),
[`docs/CONTAINER.md`](https://github.com/YadeWira/loly/blob/main/docs/CONTAINER.md),
[`docs/SREP.md`](https://github.com/YadeWira/loly/blob/main/docs/SREP.md),
[`docs/API.md`](https://github.com/YadeWira/loly/blob/main/docs/API.md),
[`docs/PLATFORMS.md`](https://github.com/YadeWira/loly/blob/main/docs/PLATFORMS.md),
[`docs/BENCHMARKS.md`](https://github.com/YadeWira/loly/blob/main/docs/BENCHMARKS.md),
[`docs/FILTERS-BENCH.md`](https://github.com/YadeWira/loly/blob/main/docs/FILTERS-BENCH.md),
[`docs/PROJECT.md`](https://github.com/YadeWira/loly/blob/main/docs/PROJECT.md),
[`docs/FORMAT.md`](https://github.com/YadeWira/loly/blob/main/docs/FORMAT.md),
[`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS).
