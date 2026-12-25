# FAQ

**I used loly 0.1.0 - 0.4.0. What do I need to do?**
Two things were wrong. (1) Those versions could not decode many original lolz streams:
retry them with 0.5.0, and re-check any output you extracted from large or DXT5 data.
(2) Their encoder could write streams that the original decoder rejects or decodes wrongly
(dictionary above 16 MiB on a stream longer than 16 MiB, ldmf pieces over 32 KiB, raw chunk
over an ldmf source, `--lmode=1` with block larger than dictionary). Compare the decoded
output with your original files and recompress from the originals. If a stream made by older
loly no longer decodes the same in 0.5.0 (rare; data larger than the dictionary) and the
original is gone, extract it with the version that made it, then recompress. Raw streams
carry no checksum, so a difference can be silent; `loly t` on a `.llyc` container checks
SHA-256.

**Is decoding 100 %?**
We no longer claim that. 0.5.0 decodes byte-exact all 50 original-packer test streams that
the original unpacker decodes, plus 7 `-dt0` streams it cannot. Earlier releases passed
their tests and still had gaps, so please report any mismatch.

**Why is my file larger than with 0.5.x (or why did compression get faster)?**
Since 0.6.0 `loly a` uses several streams at levels 1-3 for inputs of 16 MiB or more (one
per 8 MiB, up to the CPU count and 16). Blocks of the input are dealt to the streams in
turn and each has its own history, so repeated data is often stored again by each stream; on very repetitive data the output can be several times larger.
`--threads=1` restores the single-stream ratio. Levels 4 and 5 use one stream unless you
ask for more. Levels 4 and 5 also try
more candidates: about 2.7-2.9x the CPU time of 0.4.0 for about 1 % smaller output, with no
gain on some files.

**Are there known defects in the original lolz?**
Yes. `-rt1` (rolz) can write streams the original unpacker cannot read (data lost);
the author states that `-rt` and `-lm` do not work
([krinkels.org](https://krinkels.org/resources/lolz.264/)). `-dt0` with `-mt>1` can store
data that is not the input. `-gm01`/`-gm11`/`-gm21` on 24-bit raw content wrote streams the
original unpacker crashes on, and loly cannot decode them either.

**Is loly a clone of lolz?**
It is an unofficial reconstruction of the lolz **format** and CLI, built by reverse engineering
the original programs (not clean-room). It is not affiliated with ProFrager. The
decoder aims to reproduce every valid v22c4b stream byte-exact (see below for what is
verified); the encoder produces streams that loly and the original decoder accepted in
every 0.5.0 test. Original defects
are not reproduced; improvements are welcome.

**Why FreePascal + C?**
FreePascal is the safety layer (argument parsing, paths, bounds, atomic I/O, cleanup,
messages); C holds the speed-critical codec hot paths behind a stable ABI (`src/c/loly_dec.h`,
public header `src/c/loly.h`). No external dynamic libraries. OSREP 0.1.3 (MIT) is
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
Inside `.llyc` containers only, `loly a --osrep[=PARAMS]` runs embedded OSREP 0.1.3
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
`--clean-temps` cleanup of stale staging dirs. ACLs/special files/absolute symlinks are
not stored.

**Can similar files share data (solid mode)?** Since 0.8.0: `loly a --solid folder` packs
files into blocks that share one stream (default 64 MiB). For many similar files the
container can be several times smaller; unrelated files gain little. See [[Container]].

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
Yes: one bar per file (`Compressing`, then `Verifying`; `Extracting`; `Testing`;
`Benchmarking`) with the file name, percent, speed and time left, on stderr, by default
only on a terminal (`--progress=auto|always|never`, `--no-progress`; `-q` suppresses it).
Time left appears once it means something and is rough, because the codec reports by
blocks and passes. Redirected `--progress=always` prints plain lines. Ctrl+C exits
promptly and leaves no output or temporary files (an in-process library SREP call cannot
be interrupted mid-call).

**Does loly fix the crashes/bugs of the original decoder?**
Yes. Malformed input yields a clean error (exit 1), never a crash, hang, partial output or
unbounded allocation. `-dt0` type `0x3e` streams, which crash the original decoder, decoded
byte-exact in loly in the tests. Streams from the broken legacy option `-lm1..4` (and `rt=2`) are
rejected cleanly. `rt=1` (ROLZ) streams are rejected by 0.6.0 and older; `main` decodes them.

**What is `--rolz`?** (since 0.7.0) An optional second match type the v22c4b
format has and the original unpacker decodes: a match named by its age among the recent
positions that followed the same byte. It is off by default. It made text files about 1.4-2.7 % smaller and logs 3-7 % in our tests; executables and mixed data gain under 1 %.

**Does loly check integrity?**
Raw v22c4b has no checksum, so a damaged raw stream can decode to wrong bytes undetected;
`loly t` verifies safe decoding only. Containers add SHA-256 per original file and a
manifest SHA-256 (and v3 metadata SHA-256; OSREP CRC/VHASH when the OSREP digest is
enabled) and verify them before extraction publishing.

**What about `loly a` (compression) and ratio?**
Levels 1-5, optimal parser, special models, ldmf, `mtt0`/`mtt1`. On a 134-file corpus
sample with `--threads=1`, 0.5.0 is +6.71 % (L1), +1.15 % (L3), +0.23 % (L4) and +0.19 %
(L5) in total size against the original packer at `-mt1 -d16m`. L4/L5 are never larger than
0.4.0 on that sample; L3 is slightly smaller in total but larger on 47 files (worst +2.15 %).
See [[Benchmarks]].

**Which platforms are supported?**
v0.6.0 ships six prebuilt binaries from the same FPC+C sources: Linux x86_64 and Windows
x86_64 (encode + decode), plus Linux and Windows x86/x86_64 decoder-only (they also decode
containers v1/v2/v3, split volumes, and embedded OSREP v7/v6). Source builds add three
static Linux targets (`static-linux-x64`, `static-linux-x64-decoder`, `static-linux-x86`).
Linux is built/tested in CI (5 jobs: Linux x64, Windows x64, Linux/Windows x86 decoder,
repro-static, macOS); Windows binaries are verified under Wine 10 and on
real Windows 10 and 7 VMs; the x86 decoder also on XP (0.5.0 and earlier do not load
there). Non-ASCII names work since 0.5.1; the console may show `?` for characters its code
page or font lacks. Archives
(`loly-0.6.0-linux.tar.gz`, `loly-0.6.0-windows.zip`) include docs and OSREP license;
`SHA256SUMS` covers all assets; builds are reproducible with `SOURCE_DATE_EPOCH`.
macOS CI passed on main `7d1fef3` (pure-Pascal OSREP fallback; Darwin metadata keeps mtime seconds only); real `libsrep` runtime is unverified; the
Windows CLS worker/DLL remains future work; details in `docs/PLATFORMS.md`.

**`--max-output exceeded` when extracting a large file?**
Up to 0.5.1 `x` and `t` were capped at 256 MiB unless `--max-output` was given (`0` = no
limit). Since 0.5.2 `x` is limited by the free space of the destination and `t` is
unlimited.

**How do I report a bug or contribute?**
Open an issue on GitHub with a minimal reproducer (input/stream/container, command,
version). For crashes include message/exit code; never attach personal or copyrighted data.

**License?**
MIT for the contributors' own work, see [`LICENSE`](https://github.com/YadeWira/loly/blob/main/LICENSE)
and [`NOTICE`](https://github.com/YadeWira/loly/blob/main/NOTICE): some data tables and code structure come
from the original binaries, and MIT grants no rights over that material.
Vendored OSREP is MIT (`contrib/osrep/LICENSE`). Original lolz binaries and SREP are the
property of their author and are not included.
