# FAQ

**Is loly a clone of lolz?**
No. It is an independent, MIT-licensed reconstruction of the **format** and CLI. The
decoder reproduces every valid v22c4b stream byte-exact; the encoder only needs to produce
valid streams that decoders (loly and original) accept, with good ratio/speed. Original
defects are not reproduced; improvements are welcome.

**Why FreePascal + C?**
FreePascal is the safety layer (argument parsing, paths, bounds, atomic I/O, cleanup,
messages); C holds the speed-critical codec hot paths behind a stable ABI (`src/c/loly_dec.h`).
No external libraries.

**Does loly need the original binaries to run?**
No. The reference binaries are only an oracle during development/testing. They are not
redistributed in the repository.

**Which lolz versions are supported?**
Only **v22c4b** (the last public build, 2018-12-30). Original versions are mutually
incompatible; reconstructing older lolz versions (`v21a7`, `v20d3`, etc.) is **out of
scope / not planned**.

**Can `loly` read an older `.arc`/repack made with another lolz version?**
No; streams from other lolz versions are cleanly rejected rather than decoded with wrong
output (only v22c4b is targeted).

**Is the compression lossless?**
Yes. Decoding reconstructs the exact bytes; encoder round-trips are verified before
publication (unless `--no-verify`).

**Is a `.lolz`/`.lly` file an archive?**
No: a lolz v22c4b stream carries only compressed bytes. There are no file names,
permissions, CRC or other metadata. FreeArc/installers store those in their own container
(`header = 0` for the external compressor). `.lly` (loly default) and `.loly` (alias) are
naming for the same raw stream format; original `.lolz` files remain supported.

**What extension does loly use? Can it read files with other extensions?**
`loly a` writes **`.lly`** by default (`.loly` is accepted as an alias/input suffix;
original `.lolz` streams are always accepted). The extension does **not** control format
detection: `x`, `t`, `info` and `list` parse any file containing a valid v22c4b stream,
even with no extension or an arbitrary one. The suffix is used only for the default output
name on `x` (`.lly`/`.loly`/`.lolz` stripped; other suffixes get `.out`); pass `-o NAME` to
choose the exact output. loly output stays valid v22c4b and is checked against the original
decoder on a best-effort basis (not promised forever), while reading original `.lolz`
streams is permanent.

**Does loly fix the crashes/bugs of the original decoder?**
Yes. Malformed input yields a clean error (exit 1), never a crash, hang, partial output or
unbounded allocation. `-dt0` type `0x3e` streams, which crash the original decoder, decode
byte-exact in loly. Streams from broken legacy options `-lm1..4`/`-rt1` are rejected cleanly.

**Does loly check integrity?**
It validates framing, lengths, bounds and structure, but the format has no checksum, so a
damaged stream can decode to wrong bytes undetected. `loly t` verifies safe decoding only.

**What about `loly a` (compression)?**
Implemented and released in **v0.2.0** (`v0.1.0` was decoder-only): `loly a` compresses
with a real C codec core: literals + LZ (greedy/lazy/optimal DP with exact price model,
`--level` presets), `cm=0`/`cm=1`, raw fallback, multi-block and `mtt0`/`mtt1` framing, C
special-model/detection encoding (DXT1/3/5, raw 8/16/24/32, o1 contexts), C ldmf encoder
(`--ldmf=on|off`, long-distance spans) and real multithreading (`--threads=N`, mtt0
per-thread streams / mtt1 parallel blocks). Native legacy compatibility (`loly compat`,
argv0 aliases) is implemented for Linux and Windows builds; Windows CLS transfer
worker/DLL and small tuning gaps remain. See [[Progress]].

**What is the compression ratio?**
Current C encoder: 8.51 MB corpus → 1.58 MB (**ratio 0.1855**; 0.1854 with ldmf off; 20/20
quick cases with the original oracle, ratio 0.7090). Big gains on DXT/raw/structured data
(`dxt1_32k` 6,015 → 1,458 B, `raw16_32k` 21,145 → 435 B, `gen_raw_64k` 55,519 → 8,233 B);
text/exe improved with the C optimal parser (text64k 17,777 → 16,550 B); 21 MiB repeat
1,063,884 B at L3 vs 1,054,527 B original (L1 detect-off 1,054,104 B). With `--threads 4`
in `mtt0` the quick ratio is 0.7183 (per-stream model resets buy speed). Full 35-case
benchmark tables are in [[Benchmarks]] / `docs/BENCHMARKS.md`.

**Which platforms are supported?**
v0.2.0 ships six prebuilt binaries built from the same FPC+C sources: Linux x86_64 and
Windows x86_64 (encode + decode), plus Linux and Windows x86/x86_64 decoder-only. Linux
is built and tested in CI; Windows x64 and decoder-only binaries are verified under Wine
10 (no physical Windows VM run in this pass). Release archives and `SHA256SUMS` are on
the v0.2.0 GitHub release. Details: `docs/PLATFORMS.md` (macOS and Windows CLS worker/DLL
remain future work).

**How do I report a bug or contribute?**
Open an issue on GitHub with a minimal reproducer (input/stream, command, version). For
crashes, include the message and exit code; never attach personal or copyrighted data.

**License?**
MIT, see [`LICENSE`](https://github.com/YadeWira/loly/blob/main/LICENSE). The original
lolz binaries are the property of their author and are not included.
