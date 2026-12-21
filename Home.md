# loly

**loly** is an MIT-licensed, open-source reverse-engineering reconstruction of **lolz v22c4b**,
the closed-source universal compressor by ProFrager (Krinkels.org, 2016–2018; last public
build 2018-12-30). The original author abandoned the project and only Windows binaries remain;
loly keeps lolz streams readable (and aims to make them writable) on current systems with an
independent implementation in **FreePascal + C** (FreePascal for the safety-critical layer,
C for codec hot paths). No external libraries.

The reference binaries are **not** redistributed. They are used only as an oracle during
reverse engineering and verification.

## Progress

| part | progress |
|---|---:|
| **Decoding** (lolz v22c4b streams) | **100 %** |
| Encoding | in progress |

Decoding is complete and verified byte-exact against the original decoder: settings header,
`mtt0`/`mtt1` framing, adaptive rANS, LZ token grammar (`cm=0`/`cm=1`), detection/special
models (DXT1/3/5, raw 8/16/24/32, o1/position contexts), and `ldmf`. See
[[Progress]] for the breakdown and test counts, and [[Safety and robustness|Safety-and-robustness]]
for the known non-reproduced original defects.

Encoding status: `loly a` now compresses on `main` with a real C codec core: type-0 chunks,
literals + LZ (greedy/lazy/optimal DP with exact price model, `auto` selection, presets
`--level 1..5`), `cm=0`/`cm=1`, raw `0x3F` fallback, multi-block/multi-chunk, plus
**special-model detection in C** (DXT1/3/5, raw 8/16/24/32, o1 position contexts with
conservative per-chunk auto-selection). Results: 71/71 full encoder corpus (8.51 MB → 1.58
MB, ratio **0.1854**) and 20/20 quick with the original oracle (ratio 0.7088); text64k
17,777 → 16,550, exe16k 1,391 → 1,357. A Python **ldmf encoder prototype**
(`tools/ref/lolz_refenc_ldmf.py`) is validated against both decoders (12/12 streams,
no-match blobs byte-identical, 21 MiB repeat beats the original by 423 B) and awaits its C
port. Remaining: C `ldmf` encoder, multithreading/`--threads`, legacy compatibility.

## Quick start

```sh
make                          # build/loly (FreePascal + C, no external libraries)
./build/loly x file.lolz      # decompress
./build/loly t file.lolz      # test/verify without writing
./build/loly info file.lolz   # inspect the 9-byte header and stream info
make check                    # CLI smoke tests
tests/run_diff.sh -- tests/decoders/loly.sh   # differential fixtures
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
- [[Releases]] — versions and changes.
- [[FAQ]] — common questions.

Repository docs: [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md),
[`docs/PROJECT.md`](https://github.com/YadeWira/loly/blob/main/docs/PROJECT.md),
[`docs/re/`](https://github.com/YadeWira/loly/tree/main/docs/re) (reverse-engineering reports),
[`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS).
