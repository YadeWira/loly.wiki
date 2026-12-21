# FAQ

**Is loly a clone of lolz?**
No. It is an independent, MIT-licensed reconstruction of the **format** and CLI. The
decoder reproduces every valid v22c4b stream byte-exact; the encoder produces valid
streams that decoders (loly and original) accept, with good ratio/speed. Original defects
are not reproduced; improvements are welcome.

**Why FreePascal + C?**
FreePascal is the safety layer (argument parsing, paths, bounds, atomic I/O, cleanup,
messages); C holds the speed-critical codec hot paths behind a stable ABI (`src/c/loly_dec.h`,
public header `src/c/loly.h`). No external dynamic libraries. OSREP 0.0.23 (MIT) is
vendored under `contrib/osrep/` and linked in-process; optional SREP is an external
executable or shared library driver only.

**Does loly need the original binaries to run?**
No. The reference binaries are only an oracle during development/testing. They are not
redistributed in the repository. Embedded OSREP is bundled; SREP is not bundled and is
only needed for `--srep` containers (executable or shared library).

**Which lolz versions are supported?**
Only **v22c4b** (the last public build, 2018-12-30). Original versions are mutually
incompatible; reconstructing older lolz versions (`v21a7`, `v20d3`, etc.) is **out of
scope / not planned**. Reading ytool `.ytp` containers is also out of scope.

**Can `loly` read an older `.arc`/repack made with another lolz version?**
No; streams from other lolz versions are cleanly rejected rather than decoded with wrong
output (only v22c4b is targeted).

**Is the compression lossless?**
Yes. Decoding reconstructs the exact bytes; raw encoder round-trips are verified before
publication (unless `--no-verify`). Container extraction verifies every entry stream,
original size and SHA-256 (and v3 metadata) before publishing anything.

**Is a `.lolz`/`.lly` file an archive?**
No: a raw lolz v22c4b stream carries only compressed bytes (no names, permissions, CRC or
metadata). `.lly` (loly default) and `.loly` (alias) name the same raw format; `.lolz`
remains accepted. For folders/multiple files, `.llyc` is the separate **container**
(manifest, paths, sizes, SHA-256, optional dedup filter, optional v3 metadata, optional
split volumes) — see [[Container and folders|Container]].

**What extension does loly use? Can it read files with other extensions?**
`loly a` writes **`.lly`** by default for regular files (`.loly` alias; original `.lolz`
accepted forever). The extension does **not** control format detection: `x`, `t`, `info`
and `list` parse raw streams and `.llyc` containers by content magic regardless of file
name. The suffix only affects default output naming (`x` strips `.lly`/`.loly`/`.lolz`/
`.llyc` and split `.NNN`; other suffixes get `.out`); use `-o NAME` for an exact output.
loly output stays valid v22c4b and original-decoder acceptance is best-effort (not
promised forever).

**What are the OSREP/SREP filters? Can SREP streams be decoded without SREP?**
Inside `.llyc` containers only, `loly a --osrep[=PARAMS]` runs embedded OSREP 0.0.23
(MIT; `.osr` v7/`-m6` default plus v6 `m0..m5`/`mx` modes and params, in-process; full
and decoder-only builds decode both without an external binary). `loly a --srep[=PARAMS]`
uses an external SREP driver: executable (`--srep-path` or libraries then executables
next to loly/PATH; 3.94+ recommended, 3.93a warns) or shared library
`libsrep.so`/`srep.dll` (`srep_run`/`srep_version`); decoding such containers also needs
that driver. Raw `.lly` streams never contain filters. OSREP adds overhead and can be
bigger than raw `.lly` on small/already-compressible data; it is opt-in and meant for
long-range dedup cases. See [[OSREP and SREP filters|SREP]].

**Does loly have folder support?**
Yes since 0.3.0: `loly a DIR` creates `DIR.llyc`, `loly x` extracts it to `DIR/`,
`loly list`/`info`/`t` inspect/verify entries. Relative UTF-8 paths and empty directories
are preserved; safe-path validation rejects traversal/absolute/duplicate/case-colliding
names; symlinks/special files are skipped with warnings. 0.4.0 adds opt-in **v3
metadata** (`--metadata=basic|full`: mtime+ns, rwx/sticky modes, POSIX uid/gid, hardlink
groups, validated relative symlinks, `user.*` xattrs; Windows subset; `x --no-metadata`
to suppress restoring), `--include`/`--exclude` entry-selection globs, split volumes and
`--clean-temps` cleanup of stale staging dirs. There is still no solid/whole-container
mode, and ACLs/special files/absolute symlinks are not stored.

**Does loly support pipes/split volumes?**
Yes since 0.4.0. Input `-` is stdin (spooled to a private temp) for `a`/`x`/`t`/`info`/
`list`/`bench`; `-o -` writes raw stream bytes to stdout for `a`/`x` with status/progress
on stderr (`--json` with `-o -` exits 2; `x -o -` may leave a partial decoded prefix on
late errors). `--split=SIZE` writes `BASE.001`, `.002`, ... parts for raw `.lly` and
`.llyc` (concatenation byte-identical; no base file); `x`/`t`/`info`/`list` auto-read
from `.001`. Container output/extraction to stdout and filter/include/metadata options
with stdin `a` are rejected (exit 2).

**Does loly have a library/API?**
Yes since 0.4.0: `src/c/loly.h` (includes `loly_dec.h`), contract in `docs/API.md`, static
`libloly.a` via `make lib`/`lib-linux-x64` (full) or `make lib-linux-x64-decoder`
(decoder-only), C/Pascal examples via `make examples`, 19 API smoke checks, ABI version 2.
It exposes `loly_decode`, `loly_decode_stream`, `loly_inspect`, `loly_inspect_stream`,
`loly_encode`, `loly_codec_version`, `loly_codec_capabilities` and the Pascal facade
`src/fpc/loly_capi.pas`. Containers/filters/metadata are CLI-layer features; raw streams
have no checksum.

**Does loly show progress?**
Yes since 0.3.0, extended in 0.4.0: `--progress=auto|always|never` (default auto only when
stderr is a TTY) and `--no-progress`. TTY gets a portable ASCII bar with per-file index,
percent, stage/pass, processed/total input, output bytes, elapsed, speed, ETA and overall;
redirected stderr with `always` gets plain periodic lines. Progress goes only to stderr,
`-q` suppresses it and `--json` stdout stays clean. Filtered containers show `read+hash`,
OSREP `pass 1/3..3/3` (and `p/1` for v6), `unfilter osrep` and `unfilter osrep sha256`
detail; codec progress lines carry `[osrep]`/`[srep]` tags by default; external SREP
shows a refreshed static stage line. Ctrl+C/SIGINT/TERM/HUP is polled while reading/
hashing and at OSREP/v6 safe points, so it exits promptly with no output/temp leftovers
(in-process library SREP calls cannot be interrupted mid-call).

**Does loly fix the crashes/bugs of the original decoder?**
Yes. Malformed input yields a clean error (exit 1), never a crash, hang, partial output or
unbounded allocation. `-dt0` type `0x3e` streams, which crash the original decoder, decode
byte-exact in loly. Streams from broken legacy options `-lm1..4`/`-rt1` are rejected cleanly.

**Does loly check integrity?**
Raw v22c4b has no checksum, so a damaged raw stream can decode to wrong bytes undetected;
`loly t` verifies safe decoding only. Containers add SHA-256 per original file and a
manifest SHA-256 (and v3 metadata SHA-256; OSREP CRC/VHASH when the OSREP digest is
enabled) and verify them before extraction publishing.

**What about `loly a` (compression) and ratio?**
Implemented since 0.2.0 and tuned in 0.3.0 (codec unchanged in 0.4.0): literals + LZ
(greedy/lazy/optimal DP with exact price model, `--level` presets), `cm=0`/`cm=1`, raw
fallback, multi-block, `mtt0`/`mtt1` framing, C special-model/detection encoding, C ldmf
encoder and real multithreading. 0.3.0 adds an AUTO model-context candidate, ldmf blob
omission/copy-B/run descriptors and a better finder: full corpus 8.51 MB → **1,576,802 B**
(ratio **0.18524**; quick oracle 20/20 ratio **0.70851**), 0 regressions, ~1.2x encode
time. 21 MiB repeat at L3 ~1.064 MB vs oracle ~1.054 MB (L1 detect-off 1,054,104 B, 423 B
below oracle). Fresh 0.4.0 benchmark campaign: 35 cases, 245/245 exact, 32/32 original
streams decode exact, 49/49 original-decoder acceptance; aggregate L3 24.685%, L5 24.138%,
L1 25.618%; decode ~2x faster than v0.2.0 (WP39 large-stream speedups ~2.3x–4.4x,
byte-identical). New 34-case filter benchmark: filters help repetitive/far-repeat/raw-like
generated cases and add overhead on small/text/DXT/random; see [[Benchmarks]] and
`docs/FILTERS-BENCH.md`.

**Which platforms are supported?**
v0.4.0 ships six prebuilt binaries from the same FPC+C sources: Linux x86_64 and Windows
x86_64 (encode + decode), plus Linux and Windows x86/x86_64 decoder-only (they also decode
containers v1/v2/v3, split volumes, and embedded OSREP v7/v6). Source builds add three
static Linux targets (`static-linux-x64`, `static-linux-x64-decoder`, `static-linux-x86`).
Linux is built/tested in CI (5 jobs: Linux x64, Windows x64, Linux/Windows x86 decoder,
repro-static, macOS); Windows binaries are verified under Wine 10 (selftests
91/91, v3/split roundtrips; no physical Windows VM run). Archives
(`loly-0.4.0-linux.tar.gz`, `loly-0.4.0-windows.zip`) include docs and OSREP license;
`SHA256SUMS` covers all assets; builds are reproducible with `SOURCE_DATE_EPOCH`.
macOS CI passed on main `7d1fef3` (pure-Pascal OSREP fallback; Darwin metadata keeps mtime seconds only); real `libsrep` runtime is unverified; the
Windows CLS worker/DLL remains future work; details in `docs/PLATFORMS.md`.

**How do I report a bug or contribute?**
Open an issue on GitHub with a minimal reproducer (input/stream/container, command,
version). For crashes include message/exit code; never attach personal or copyrighted data.

**License?**
MIT for loly code/docs, see [`LICENSE`](https://github.com/YadeWira/loly/blob/main/LICENSE).
Vendored OSREP is MIT (`contrib/osrep/LICENSE`). Original lolz binaries and SREP are the
property of their author and are not included.
