# Using loly

`loly` is a single multiplatform command for raw **lolz v22c4b** streams. The CLI follows
the pack-algorithm / c-ex family conventions: clean subcommands, readable switches with
`=` or a separate value, strict validation, family exit codes, atomic writes and JSON/stats.

The full specification is [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md).

## Commands

| command | what it does | status |
|---|---|---|
| `loly a FILE...` | compress `FILE` → `FILE.lly` | works (0.2.0): literals+LZ (greedy/lazy/optimal DP), `cm=0`/`cm=1`, raw fallback, DXT/raw/o1 detection models, C ldmf encoder, levels 1..5, multithreading/multi-stream (`--threads`) |
| `loly compat ...` | legacy CLI (`pack`/`unpack`) and argv0 aliases `lolz_x64.exe` / `cls-lolz_x64.exe` | native FPC layer, `CLS.ini`/`arc.ini` mapping; Windows CLS transfer mode pending |
| `loly x FILE...` | decompress `FILE.lly` / `.loly` / `.lolz` → `FILE` (else `FILE.out`) | works (decoder 100 %) |
| `loly t FILE...` | decode and verify without writing | works |
| `loly info FILE...` | human-readable stream header/parameters | works |
| `loly list FILE...` | one-line summary per file | works |
| `loly bench [options] FILE...` | time encode + decode runs | works in full builds; refused cleanly in decoder-only builds |
| `loly selftest` | checks of the FPC safety layer and linked codec | works |
| `loly --version`, `-V` | version, codec core, build | works |
| `loly --help`, `-h` | help text | works |

`0.2.0` (released) implements the encoder as well as `x`, `t`, `info`, `list`, `selftest`,
`bench` and the native legacy compatibility layer. Decoder-only binaries
(`*-decoder`) still provide `x`/`t`/`info`/`list`/`selftest`/`compat unpack`, and refuse
`a`, `bench` and `compat pack` with exit 1. `0.1.0` was the decoder-only milestone.

## Names and formats

- `loly a` defaults to **`.lly`**: `data.bin` → `data.bin.lly` (in the input directory
  unless `-o`/`--output-dir` changes it). The output is a raw v22c4b stream.
- `loly x` strips a case-insensitive **`.lly`**, **`.loly`** or **`.lolz`** suffix;
  any other suffix gets `.out` appended (`thing.bin` → `thing.bin.out`).
- **Extension does not control format detection**: `x`, `t`, `info` and `list` parse the
  stream bytes regardless of the filename. A valid stream named `mystery` decodes fine
  (to `mystery.out` by default; use `-o NAME` for the exact output name).
- `.lolz` remains accepted forever for original lolz streams; `.loly` is a loly alias.
  loly output stays valid v22c4b and original-decoder acceptance is checked best-effort,
  but it is not promised forever (Wira, 2026-12-21).

## Common switches

- `-o PATH`, `--output=PATH` — output path (one input) or directory.
- `--output-dir=DIR` — output directory.
- `-f`, `--force` — replace an existing output (otherwise refused).
- `-th N`, `--threads=N` — worker threads (0 auto or 1..256; default auto).
- `--max-output=SIZE` — cap decoded output (`x`, `t`; default 256M; `0` = no limit).
- `--no-verify`, `--no-sync`, `--clean-temps`, `-n/--dry-run`, `-q/--quiet`,
  `--stats`, `--json`, `--`.
- Encoder parameters (`a`): `--level=1..5`, `--dict=SIZE`, `--block-size=SIZE`,
  `--lmode=0|1`, `--parser-paths`, `--ldmf=on|off`, `--ldmf-min-len`,
  `--ldmf-memory`, `--ldmf-parser`, `--detect=on|off`, `--oh`, `--os`, `--fba`, `--fbb`.
  Options not yet applied by the encoder are validated and documented; see `--help`.

## Safety rules

- Never overwrite without `-f`; refuse an output equal to any input path or inode; refuse
  duplicate outputs in one run.
- Write to `.loly-tmp-<pid>-<seq>` in the destination directory, `fsync`, rename without
  clobber (`renameat2(RENAME_NOREPLACE)` or `link+unlink`), fsync the directory.
- `--clean-temps` removes only stale loly temporaries (regular files, owned, older than 1 h,
  dead pid).
- `--max-output` is enforced by the decoder against declared sizes and emitted bytes.

## Exit codes

| code | meaning |
|---:|---|
| 0 | everything ok |
| 1 | file/format/I-O error (including clean rejection of malformed input) |
| 2 | usage error (unknown option, bad range, missing value, wrong command) |
| 3 | internal bug |
| 128+sig | terminated by signal (e.g. 130 SIGINT, 143 SIGTERM) |

Errors go to stderr as `ERROR: FILE: message`; a run ends with
`N file(s)  N ok  N error(s)  N warning(s)`.

## Examples

```sh
./build/loly a data.bin                       # data.bin -> data.bin.lly
./build/loly x data.bin.lly                   # data.bin.lly -> data.bin
./build/loly x -o out.bin archive.lolz        # original stream -> exact output name
./build/loly t --max-output=1G archive.lolz
./build/loly info archive.lolz
./build/loly a -q -f -o archive.lly data.bin
./build/loly x --json archive.lly
./build/loly compat pack -mt1 -d16m in.bin out.lolz   # legacy grammar
```

The original positional CLI (`lolz_x64.exe [options] in out`, `cls-lolz_*.exe in out`,
`CLS.ini`/`arc.ini`) is not reproduced by the modern CLI; it is provided by the separate
native legacy compatibility layer (`loly compat ...` or argv0 aliases), see
[[Compatibility]].
