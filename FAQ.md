# FAQ

**Is loly a clone of lolz?**
No. It is an independent, MIT-licensed reconstruction of the **format** and CLI. The
decoder reproduces every valid v22c4b stream byte-exact; the encoder produces valid
streams that decoders (loly and original) accept, with good ratio/speed. Original defects
are not reproduced; improvements are welcome.

**Why FreePascal + C?**
FreePascal is the safety layer (argument parsing, paths, bounds, atomic I/O, cleanup,
messages); C holds the speed-critical codec hot paths behind a stable ABI (`src/c/loly_dec.h`).
No external dynamic libraries. OSREP 0.0.23 (MIT) is vendored under `contrib/osrep/` and
linked in-process; optional SREP is an external driver only.

**Does loly need the original binaries to run?**
No. The reference binaries are only an oracle during development/testing. They are not
redistributed in the repository. Embedded OSREP is bundled; SREP is not bundled and is
only needed for `--srep` containers.

**Which lolz versions are supported?**
Only **v22c4b** (the last public build, 2018-12-30). Original versions are mutually
incompatible; reconstructing older lolz versions (`v21a7`, `v20d3`, etc.) is **out of
scope / not planned**.

**Can `loly` read an older `.arc`/repack made with another lolz version?**
No; streams from other lolz versions are cleanly rejected rather than decoded with wrong
output (only v22c4b is targeted).

**Is the compression lossless?**
Yes. Decoding reconstructs the exact bytes; raw encoder round-trips are verified before
publication (unless `--no-verify`). Container extraction verifies every entry stream,
original size and SHA-256 before publishing anything.

**Is a `.lolz`/`.lly` file an archive?**
No: a raw lolz v22c4b stream carries only compressed bytes (no names, permissions, CRC or
metadata). `.lly` (loly default) and `.loly` (alias) name the same raw format; `.lolz`
remains accepted. For folders/multiple files, 0.3.0 adds the separate **`.llyc`**
container (manifest, paths, sizes, SHA-256, optional dedup filter) — see
[[Container and folders|Container]].

**What extension does loly use? Can it read files with other extensions?**
`loly a` writes **`.lly`** by default for regular files (`.loly` alias; original `.lolz`
accepted forever). The extension does **not** control format detection: `x`, `t`, `info`
and `list` parse raw streams and `.llyc` containers by content magic regardless of file
name. The suffix only affects default output naming (`x` strips `.lly`/`.loly`/`.lolz`/
`.llyc`; other suffixes get `.out`); use `-o NAME` for an exact output. loly output stays
valid v22c4b and original-decoder acceptance is best-effort (not promised forever).

**What are the OSREP/SREP filters? Can SREP streams be decoded without SREP?**
Inside `.llyc` containers only, `loly a --osrep[=PARAMS]` runs embedded OSREP 0.0.23
(MIT, `.osr` v7/`-m6`, in-process; full and decoder-only builds decode it without an
external binary). `loly a --srep[=PARAMS]` uses an external SREP driver (`--srep-path` or
next to loly/PATH; 3.94+ recommended, 3.93a warns); decoding such containers also needs
that SREP driver. Raw `.lly` streams never contain filters. OSREP adds overhead and can
be bigger than raw `.loly` on small/already-compressible data; it is opt-in and meant for
long-range dedup cases. See [[OSREP and SREP filters|SREP]].

**Does loly have folder support?**
Yes since 0.3.0: `loly a DIR` creates `DIR.llyc`, `loly x` extracts it to `DIR/`,
`loly list`/`info`/`t` inspect/verify entries. Relative UTF-8 paths and empty directories
are preserved; safe-path validation rejects traversal/absolute/duplicate/case-colliding
names; symlinks/special files are skipped with warnings. Not yet stored: timestamps,
permissions, ownership, symlinks; no solid/whole-container mode or split volumes yet.

**Does loly show progress?**
Yes since 0.3.0: `--progress=auto|always|never` (default auto only when stderr is a TTY)
and `--no-progress`. TTY gets a portable ASCII bar with per-file index, percent, stage/
pass, processed/total input, output bytes, elapsed, speed, ETA and overall; redirected
stderr with `always` gets plain periodic lines. Progress goes only to stderr, `-q`
suppresses it and `--json` stdout stays clean. Filtered containers show `read+hash`,
OSREP `pass 1/3..3/3`, `unfilter osrep` and `unfilter osrep sha256` detail; external
SREP has no internal progress. Codec progress lines carry a `[osrep]`/`[srep]` tag by
default. Ctrl+C is polled while reading/hashing and at OSREP safe points, so it exits
promptly with no output/temp leftovers.

**Does loly fix the crashes/bugs of the original decoder?**
Yes. Malformed input yields a clean error (exit 1), never a crash, hang, partial output or
unbounded allocation. `-dt0` type `0x3e` streams, which crash the original decoder, decode
byte-exact in loly. Streams from broken legacy options `-lm1..4`/`-rt1` are rejected cleanly.

**Does loly check integrity?**
Raw v22c4b has no checksum, so a damaged raw stream can decode to wrong bytes undetected;
`loly t` verifies safe decoding only. Containers add SHA-256 per original file and a
manifest SHA-256 (plus OSREP CRC/VHASH when the OSREP digest is enabled) and verify them
before extraction publishing.

**What about `loly a` (compression) and ratio?**
Implemented since 0.2.0 and tuned in 0.3.0: literals + LZ (greedy/lazy/optimal DP with
exact price model, `--level` presets), `cm=0`/`cm=1`, raw fallback, multi-block,
`mtt0`/`mtt1` framing, C special-model/detection encoding, C ldmf encoder and real
multithreading. 0.3.0 adds an AUTO model-context candidate, ldmf blob omission/copy-B/run
descriptors and a better finder: full corpus 8.51 MB → **1,576,802 B** (ratio **0.18524**;
quick oracle 20/20 ratio **0.70851**), 0 regressions, ~1.2x encode time. 21 MiB repeat at
L3 ~1.064 MB vs oracle ~1.054 MB (L1 detect-off 1,054,104 B, 423 B below oracle). Full
35-case v0.2.0 benchmark tables are in [[Benchmarks]] / `docs/BENCHMARKS.md`; 0.3.0
decoder hot-path speedups ~2.3x–4.4x on large streams (byte-identical).

**Which platforms are supported?**
v0.3.0 ships six prebuilt binaries from the same FPC+C sources: Linux x86_64 and Windows
x86_64 (encode + decode), plus Linux and Windows x86/x86_64 decoder-only (they also decode
containers and embedded OSREP). Linux is built/tested in CI; Windows binaries are verified
under Wine 10 (selftests 67/67, container/OSREP roundtrips; no physical Windows VM run).
Archives (`loly-0.3.0-linux.tar.gz`, `loly-0.3.0-windows.zip`) include docs and OSREP
license; `SHA256SUMS` covers all assets. macOS and the Windows CLS worker/DLL remain future
work; details in `docs/PLATFORMS.md`.

**How do I report a bug or contribute?**
Open an issue on GitHub with a minimal reproducer (input/stream/container, command,
version). For crashes include message/exit code; never attach personal or copyrighted data.

**License?**
MIT for loly code/docs, see [`LICENSE`](https://github.com/YadeWira/loly/blob/main/LICENSE).
Vendored OSREP is MIT (`contrib/osrep/LICENSE`). Original lolz binaries and SREP are the
property of their author and are not included.
