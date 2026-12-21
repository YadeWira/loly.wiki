# Using loly

`loly` is a single multiplatform command for raw **lolz v22c4b** streams and `.llyc`
containers. The CLI follows the pack-algorithm / c-ex family conventions: clean
subcommands, readable switches with `=` or a separate value, strict validation, family exit
codes, atomic writes and JSON/stats.

The full specifications are [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md),
[`docs/CONTAINER.md`](https://github.com/YadeWira/loly/blob/main/docs/CONTAINER.md) and
[`docs/SREP.md`](https://github.com/YadeWira/loly/blob/main/docs/SREP.md).

## Commands

| command | what it does | status |
|---|---|---|
| `loly a FILE...` | compress regular `FILE` → `FILE.lly` raw v22c4b; `DIR` or filtered `FILE` → `.llyc` container | works (0.3.0): literals+LZ (greedy/lazy/optimal DP), `cm=0`/`cm=1`, raw fallback, DXT/raw/o1 detection models, C ldmf encoder, levels 1..5, multithreading/multi-stream (`--threads`), folder containers, optional OSREP/SREP filter |
| `loly compat ...` | legacy CLI (`pack`/`unpack`) and argv0 aliases `lolz_x64.exe` / `cls-lolz_x64.exe` | native FPC layer, `CLS.ini`/`arc.ini` mapping; Windows CLS transfer mode pending |
| `loly x FILE...` | raw `.lly`/`.loly`/`.lolz` → `FILE` (else `.out`); `.llyc` container → `DIR` (extracts/verifies entries) | works (decoder 100 %) |
| `loly t FILE...` | decode and verify raw stream, or every container entry + filter + size/SHA-256, without writing | works |
| `loly info FILE...` | raw stream header/parameters or container summary (filter metadata) | works |
| `loly list FILE...` | one-line raw summary or container entry list | works |
| `loly bench [options] FILE...` | time encode + decode runs (raw streams) | works in full builds; refused cleanly in decoder-only builds |
| `loly selftest` | checks of the FPC safety layer, codec abi, container/filters (OSREP) | works (67 checks) |
| `loly --version`, `-V` | version, codec core, build | works |
| `loly --help`, `-h` | help text | works |

`0.3.0` (released) adds live progress, folders/`.llyc` containers and optional
OSREP/SREP dedup filters inside containers. `0.2.0` added the encoder, legacy compat and
six binary targets; `0.1.0` was the decoder-only milestone. Decoder-only binaries
(`*-decoder`) provide `x`/`t`/`info`/`list`/`selftest`/`compat unpack` (including `.llyc`
and embedded-OSREP decode) and refuse `a`, `bench` and `compat pack` with exit 1.

## Names and formats

- `loly a` defaults to **`.lly`** for regular files: `data.bin` → `data.bin.lly` (in the
  input directory unless `-o`/`--output-dir` changes it). Raw output is v22c4b.
- A directory `DIR` → `DIR.llyc`; a regular file with `--osrep`/`--srep` → `FILE.llyc`
  (single-entry container). Containers are detected by content magic regardless of
  extension; renaming a raw stream to `.llyc` still decodes as raw.
- `loly x` strips a case-insensitive **`.lly`**, **`.loly`** or **`.lolz`** suffix from
  raw stream names; any other suffix gets `.out` appended. For containers it strips
  `.llyc` to a directory (`-o DIR`/`--output-dir=DIR` also works).
- **Extension does not control format detection**: `x`, `t`, `info` and `list` parse the
  content regardless of filename. A valid stream named `mystery` decodes to `mystery.out`
  by default; use `-o NAME` for an exact output name.
- `.lolz` remains accepted forever for original lolz streams; `.loly` is a loly alias.
  loly output stays valid v22c4b and original-decoder acceptance is checked best-effort,
  but it is not promised forever (Wira, 2026-12-21).

## Common switches

- `-o PATH`, `--output=PATH` — output path (one input) or directory.
- `--output-dir=DIR` — output directory.
- `-f`, `--force` — replace/merge an existing output (otherwise refused).
- `-th N`, `--threads=N` — worker threads (0 auto or 1..256; default auto).
- `--max-output=SIZE` — cap decoded output (`x`, `t`; for containers caps original bytes;
  default 256M; `0` = no limit).
- `--progress=auto|always|never`, `--no-progress` — live progress on stderr (`a`, `x`,
  `t`, `bench`); auto only on a TTY, `-q` suppresses, stdout/`--json` never polluted.
- `--no-verify`, `--no-sync`, `--clean-temps`, `-n/--dry-run`, `-q/--quiet`,
  `--stats`, `--json`, `--`.
- Encoder parameters (`a`): `--level=1..5`, `--dict=SIZE`, `--block-size=SIZE`,
  `--lmode=0|1`, `--parser-paths`, `--ldmf=on|off`, `--ldmf-min-len`,
  `--ldmf-memory`, `--ldmf-parser`, `--detect=on|off`, `--oh`, `--os`, `--fba`, `--fbb`.
- Container filters (`a` only, mutually exclusive): `--osrep[=PARAMS]` (embedded MIT OSREP
  0.0.23, v7/`-m6`; defaults `minlen=512,align=16,block=8M,digest=off`), `--srep[=PARAMS]`
  (external driver, default `-m3`, parameter allowlist), `--srep-path=PATH` (`a`, `x`,
  `t`). Raw `.lly` files never carry filters.

## Safety rules

- Never overwrite without `-f`; refuse an output equal to any input path or inode; refuse
  duplicate outputs in one run.
- Raw outputs are written to `.loly-tmp-<pid>-<seq>` in the destination directory, `fsync`,
  renamed without clobber, directory fsynced.
- Containers: extraction/creation uses private staging directories and publishes
  atomically only after every entry stream, original size and SHA-256 verify; safe paths
  reject absolute/`..`/backslash/colon/control/duplicate/case-colliding names; symlinks and
  special files inside a directory are skipped with warnings and never followed.
- `--clean-temps` removes only stale loly temporaries (regular files, owned, older than 1 h,
  dead pid); container staging directories are not yet included.
- `--max-output` is enforced by the decoder against declared sizes and emitted bytes (and
  against container declared original size on `x`/`t`).

## Exit codes

| code | meaning |
|---:|---|
| 0 | everything ok |
| 1 | file/format/I-O error (including clean rejection of malformed input/container, missing filter driver) |
| 2 | usage error (unknown option, bad range, missing value, wrong command, both filters) |
| 3 | internal bug |
| 128+sig | terminated by signal (e.g. 130 SIGINT, 143 SIGTERM) |

Errors go to stderr as `ERROR: FILE: message`; a run ends with
`N file(s)  N ok  N error(s)  N warning(s)`.

## Examples

```sh
./build/loly a data.bin                       # data.bin -> data.bin.lly
./build/loly x data.bin.lly                   # data.bin.lly -> data.bin
./build/loly x -o out.bin archive.lolz        # original stream -> exact output name
./build/loly a folder                         # folder -> folder.llyc
./build/loly x -o restored folder.llyc        # extract container
./build/loly list --json folder.llyc          # entry list/filter metadata
./build/loly t folder.llyc                    # verify all streams/sizes/SHA-256
./build/loly a --osrep data.bin               # single-entry .llyc with embedded OSREP
./build/loly a --osrep=minlen=64,align=1 dir  # OSREP params
./build/loly a --srep='-m3 -l64' --srep-path=./srep dir
./build/loly x --srep-path=./srep dir.llyc    # decoding SREP container needs driver
./build/loly a --progress=always -o out.lly file
./build/loly compat pack -mt1 -d16m in.bin out.lolz   # legacy grammar
```

The original positional CLI (`lolz_x64.exe [options] in out`, `cls-lolz_*.exe in out`,
`CLS.ini`/`arc.ini`) is not reproduced by the modern CLI; it is provided by the separate
native legacy compatibility layer (`loly compat ...` or argv0 aliases), see
[[Compatibility]].
