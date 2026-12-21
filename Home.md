# loly

**loly** is an MIT-licensed, open-source reverse-engineering reconstruction of **lolz v22c4b**,
the closed-source universal compressor by ProFrager (Krinkels.org, 2016–2018; last public
build 2018-12-30). The project appears abandoned by its creator (not confirmed) and only
Windows binaries remain;
loly keeps lolz streams readable **and writable** on current systems with an independent
implementation in **FreePascal + C** (FreePascal for the safety-critical layer, C for codec
hot paths). No external dynamic libraries; OSREP 0.0.23 (MIT) is vendored in
`contrib/osrep/`. Version **0.3.0** (folders, filters, live progress and codec tuning) is
released with prebuilt Linux/Windows binaries; loly writes new compressed files with the
default **`.lly`** extension (`.loly` alias), while original **`.lolz`** streams remain
accepted.

The reference binaries are **not** redistributed. They are used only as an oracle during
reverse engineering and verification. SREP (proprietary) is also not bundled.

## Progress

| part | progress |
|---|---:|
| **Decoding** (lolz v22c4b streams) | **100 %** (single-threaded; 0.3.0 hot paths optimized) |
| Encoding (lolz v22c4b core) | **100 %** (0.3.0 ratio/ldmf improvements) |
| Release binaries (Linux/Windows x64 full; x86+x64 decoder-only) | **100 %** |
| CLI extras (0.3.0): progress, `.llyc` folders/container, OSREP/SREP filters | **done** (initial versions; see limits) |

Decoding is complete and verified byte-exact against the original decoder: settings header,
`mtt0`/`mtt1` framing, adaptive rANS, LZ token grammar (`cm=0`/`cm=1`), detection/special
models (DXT1/3/5, raw 8/16/24/32, o1/position contexts), and `ldmf`. 0.3.0 optimizes hot
rANS/LZ/ring/output paths (guarded SSE2 + scalar fallback), byte-identical, ~2.3x–4.4x
faster large-stream decode in host measurements; decoder is still single-threaded. See
[[Progress]] and [[Safety and robustness|Safety-and-robustness]].

Encoding status: `loly a` compresses with a real C codec core: type-0 chunks, literals +
LZ (greedy/lazy/optimal DP with exact price model, `auto` selection, presets
`--level 1..5`), `cm=0`/`cm=1`, raw `0x3F` fallback, multi-block/multi-chunk, detection
models (DXT1/3/5, raw 8/16/24/32, o1 contexts), C ldmf encoder and `--threads`
multithreading (`mtt0`/`mtt1`, deterministic). 0.3.0 adds an AUTO-parser model-context
candidate (kept only when smaller), ldmf blob omission without long spans, copy-B/run
descriptors and a content-defined/backward-extension ldmf finder. Results: 71/71 corpus
(8.51 MB → 1.58 MB, ratio **0.18524**; quick oracle 20/20 ratio **0.70851**), all cases
improved or equal; 0.3.0 candidate costs ~1.2x encode time on the corpus. Native legacy
compatibility (`loly compat`, aliases, `CLS.ini`/`arc.ini`) passes 277/277 checks.
Remaining work: see [[Roadmap]].

**0.3.0 additions**:

- **Live progress** (`--progress=auto|always|never`, `--no-progress`): stderr-only TTY
  ASCII bar or plain periodic lines for `a`, `x`, `t`, `bench`; stage/pass, processed/
  total input, output bytes, elapsed, speed, ETA, per-file and overall; `-q` suppresses,
  `--json` stdout stays clean. C/FPC progress ABI extended compatibly (version 2).
- **Folders / `.llyc` container (v1/v2)**: `loly a DIR` -> `DIR.llyc`; `x`/`t`/`list`/
  `info` detect containers by content magic; relative UTF-8 paths and empty dirs; per-entry
  independent v22c4b streams; manifest relative paths, original sizes/SHA-256 and manifest
  hash; safe-path validation; symlink/special-file skipping with warnings; atomic staging
  extraction; merge/`-f`, dry-run, JSON/stats/max-output/threads; v1 compatibility.
- **Optional dedup filters inside `.llyc` only**: embedded **OSREP 0.0.23** (MIT, in-process
  v7/`-m6`, full + decoder-only builds, no external binary) via `--osrep[=PARAMS]`;
  optional external **SREP** driver via `--srep[=PARAMS]`/`--srep-path` (discovery,
  allowlist, 3.94+ warning, temp isolation/cancel/cleanup; decode needs the driver). Raw
  `.lly`/`.loly`/`.lolz` streams stay pure v22c4b and never carry filters.

Output extension policy: `loly a` defaults to **`.lly`**; `.loly` is accepted as an alias
and original **`.lolz`** streams remain accepted for `x`/`t`/`info`/`list`. Format
detection does not depend on the extension (any valid v22c4b stream is parsed); only the
default output name uses the suffix. loly output stays a valid v22c4b stream checked
against the original decoder on a best-effort basis (not promised forever); reading
original `.lolz` streams is permanent.

```sh
make                          # build/loly (FreePascal + C + vendored OSREP, no external libs)
make windows-x64              # Windows x64 full build -> build/windows-x64/loly.exe
make linux-x86 windows-x86 linux-x64-decoder windows-x64-decoder  # decoder-only
./build/loly a file           # compress -> file.lly
./build/loly x file.lly       # decompress; also strips .loly/.lolz
./build/loly a folder         # folder tree -> folder.llyc container
./build/loly a --osrep file   # single-entry .llyc with embedded OSREP
./build/loly --progress=always a file
./build/loly t file.lolz      # test/verify an original stream without writing
./build/loly info file.lolz   # inspect the 9-byte header and stream info
make check                    # CLI + container + srep smoke tests
tests/run_diff.sh -- tests/decoders/loly.sh   # differential fixtures
tools/release/make_release.sh                 # build/stage release artifacts in dist/
```

## Pages

- [[Progress]] — decoding/encoding progress and evidence.
- [[Using loly|Using-loly]] — commands, switches, exit codes, examples.
- [[Container and folders|Container]] — `.llyc` format, safety rules and CLI behavior.
- [[OSREP and SREP filters|SREP]] — optional dedup pipeline inside containers.
- [[Format]] — the lolz v22c4b stream format at a glance.
- [[Reverse engineering|Reverse-engineering]] — history, artifacts, reports in `docs/re/`.
- [[Safety and robustness|Safety-and-robustness]] — malformed inputs, atomic writes, fuzzing.
- [[Building]] — toolchain, build targets, tests.
- [[Source layout|Source-layout]] — where everything lives.
- [[Testing]] — fixture corpus, differential harness, encoder harness, fuzz tools.
- [[Benchmarks]] — loly vs original lolz (ratio, speed), current numbers.
- [[Compatibility]] — legacy CLI, `CLS.ini`/FreeArc and CLS protocol status.
- [[Roadmap]] — future ideas after 0.3.0.
- [[Releases]] — versions and changes.
- [[FAQ]] — common questions.

Repository docs: [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md),
[`docs/CONTAINER.md`](https://github.com/YadeWira/loly/blob/main/docs/CONTAINER.md),
[`docs/SREP.md`](https://github.com/YadeWira/loly/blob/main/docs/SREP.md),
[`docs/PROJECT.md`](https://github.com/YadeWira/loly/blob/main/docs/PROJECT.md),
[`docs/re/`](https://github.com/YadeWira/loly/tree/main/docs/re),
[`NEWS`](https://github.com/YadeWira/loly/blob/main/NEWS).
