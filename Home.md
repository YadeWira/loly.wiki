# loly

**loly** is an MIT-licensed, open-source reverse-engineering reconstruction of **lolz v22c4b**,
the closed-source universal compressor by ProFrager (Krinkels.org, 2016–2018; last public
build 2018-12-30). The project appears abandoned by its creator (not confirmed) and only
Windows binaries remain;
loly keeps lolz streams readable **and writable** on current systems with an independent
implementation in **FreePascal + C** (FreePascal for the safety-critical layer, C for codec
hot paths). No external libraries. Version **0.2.0** (decoder + encoder milestone with
prebuilt Linux/Windows binaries) is released; loly writes new compressed files with the
default **`.lly`** extension (`.loly` alias), while original **`.lolz`** streams remain
accepted.

The reference binaries are **not** redistributed. They are used only as an oracle during
reverse engineering and verification.

## Progress

| part | progress |
|---|---:|
| **Decoding** (lolz v22c4b streams) | **100 %** |
| Encoding (lolz v22c4b core) | **100 %** (0.2.0) |
| Release binaries (Linux/Windows x64 full; x86+x64 decoder-only) | **100 %** (0.2.0) |

Decoding is complete and verified byte-exact against the original decoder: settings header,
`mtt0`/`mtt1` framing, adaptive rANS, LZ token grammar (`cm=0`/`cm=1`), detection/special
models (DXT1/3/5, raw 8/16/24/32, o1/position contexts), and `ldmf`. See
[[Progress]] for the breakdown and test counts, and [[Safety and robustness|Safety-and-robustness]]
for the known non-reproduced original defects.

Encoding status: `loly a` now compresses on `main` with a real C codec core: type-0 chunks,
literals + LZ (greedy/lazy/optimal DP with exact price model, `auto` selection, presets
`--level 1..5`), `cm=0`/`cm=1`, raw `0x3F` fallback, multi-block/multi-chunk,
**special-model detection in C** (DXT1/3/5, raw 8/16/24/32, o1 contexts, conservative
auto-selection), a **C ldmf encoder** (byte-identical no-match blobs, active long-distance
spans; `mtt1` forces it off) and **true multithreading** (`--threads=N`: `mtt0` per-thread
streams with round-major records, `mtt1` parallel independent blocks, deterministic).
Results: 71/71 encoder corpus (8.51 MB → 1.58 MB, ratio **0.1855** with ldmf on; 0.1854
off) and 20/20 quick with the original oracle (ratio 0.7090; `--threads 4` quick 0.7183);
35-case **benchmarks** (`docs/BENCHMARKS.md`); 21 MiB repeat 1.064 MB at L3 vs 1.054 MB
oracle (L1 detect-off 1.054.104 B, 423 B below oracle). The **native FPC legacy
compatibility layer** (`loly compat pack/unpack`, argv0 aliases, `CLS.ini`/`arc.ini`,
`docs/compat.md`) passes 277/277 smoke checks; Python prototype + CLS protocol mock remain
as reference (109/109, 51 checks). Release 0.2.0 ships six binaries built from the same
sources: Linux/Windows x86_64 full (encode + decode) and Linux/Windows x86/x86_64
decoder-only, plus archives, docs and `SHA256SUMS`. Remaining after 0.2.0: Windows CLS
transfer worker/DLL and optional encoder/decoder tuning (seen in [[Roadmap]]).

Output extension policy: `loly a` defaults to **`.lly`**; `.loly` is accepted as an alias
and original **`.lolz`** streams remain accepted for `x`/`t`/`info`/`list`. Format
detection does not depend on the extension (any valid v22c4b stream is parsed); only the
default output name uses the suffix. loly output stays a valid v22c4b stream checked
against the original decoder on a best-effort basis (not promised forever); reading
original `.lolz` streams is permanent.

```sh
make                          # build/loly (FreePascal + C, no external libraries)
make windows-x64              # Windows x64 full build -> build/windows-x64/loly.exe
make linux-x86 windows-x86 linux-x64-decoder windows-x64-decoder  # decoder-only
./build/loly a file           # compress -> file.lly
./build/loly x file.lly       # decompress; also strips .loly/.lolz
./build/loly t file.lolz      # test/verify an original stream without writing
./build/loly info file.lolz   # inspect the 9-byte header and stream info
make check                    # CLI smoke tests
tests/run_diff.sh -- tests/decoders/loly.sh   # differential fixtures
tools/release/make_release.sh                 # build/stage release artifacts in dist/
```

## Pages

- [[Progress]] — decoding/encoding progress and evidence.
- [[Using loly|Using-loly]] — commands, switches, exit codes, examples.
- [[Format]] — the lolz v22c4b stream format at a glance.
- [[Reverse engineering|Reverse-engineering]] — history, artifacts, reports in `docs/re/`.
- [[Safety and robustness|Safety-and-robustness]] — malformed inputs, atomic writes, fuzzing.
- [[Building]] — toolchain, build targets, tests.
- [[Source layout|Source-layout]] — where everything lives.
- [[Testing]] — fixture corpus, differential harness, encoder harness, fuzz tools.
- [[Benchmarks]] — loly vs original lolz (ratio, speed), current numbers.
- [[Compatibility]] — legacy CLI, `CLS.ini`/FreeArc and CLS protocol status.
- [[Roadmap]] — future ideas after 0.2.0 (folder/directory support, srep/OSREP pipeline, split/container, tuning, CLS, extensions).
- [[Releases]] — versions and changes.
- [[FAQ]] — common questions.

Repository docs: [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md),
[`docs/PROJECT.md`](https://github.com/YadeWira/loly/blob/main/docs/PROJECT.md),
[`docs/re/`](https://github.com/YadeWira/loly/tree/main/docs/re) (reverse-engineering reports),
[`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS).
