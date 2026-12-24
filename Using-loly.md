# Using loly

`loly` is a single multiplatform command for raw **lolz v22c4b** streams and `.llyc`
containers. The CLI follows the pack-algorithm / c-ex family conventions: clean
subcommands, readable switches with `=` or a separate value, strict validation, family exit
codes, atomic writes and JSON/stats.

The full specifications are [`docs/CLI.md`](https://github.com/YadeWira/loly/blob/main/docs/CLI.md),
[`docs/CONTAINER.md`](https://github.com/YadeWira/loly/blob/main/docs/CONTAINER.md),
[`docs/SREP.md`](https://github.com/YadeWira/loly/blob/main/docs/SREP.md) and the public
library contract [`docs/API.md`](https://github.com/YadeWira/loly/blob/main/docs/API.md).

## Commands

| command | what it does | status |
|---|---|---|
| `loly a FILE...` | compress regular `FILE` → `FILE.lly` raw v22c4b; `DIR` or filtered `FILE` → `.llyc` container | works: literals+LZ (greedy/lazy/optimal DP), `cm=0`/`cm=1`, raw fallback, DXT/raw/o1 detection models, C ldmf encoder, levels 1..5 (4/5 try more candidates since 0.5.0), multithreading/multi-stream (`--threads`), folder containers, optional OSREP/SREP filter, entry selection, v3 metadata, `--split=SIZE`, stdin/stdout pipes |
| `loly compat ...` | legacy CLI (`pack`/`unpack`) and argv0 aliases `lolz_x64.exe` / `cls-lolz_x64.exe` | native FPC layer, `CLS.ini`/`arc.ini` mapping; Windows CLS transfer mode pending; does not read split sets |
| `loly x FILE...` | raw `.lly`/`.loly`/`.lolz` → `FILE` (else `.out`); `.llyc` container → `DIR` (extracts/verifies entries) | works (see [[Compatibility]] for verified coverage) |
| `loly t FILE...` | decode and verify raw stream, or every container entry + filter + metadata + size/SHA-256, without writing | works |
| `loly info FILE...` | raw stream header/parameters or container summary (filter/metadata info) | works |
| `loly list FILE...` | one-line raw summary or container entry list | works |
| `loly bench [options] FILE...` | time encode + decode runs (raw streams) | works in full builds; refused cleanly in decoder-only builds |
| `loly selftest` | checks of the FPC safety layer, codec abi, container/filters/metadata/split (OSREP) | works (101 checks) |
| `loly --version`, `-V` | version, codec core, build | works |
| `loly --help`, `-h` | help text | works |

`0.4.0` (released) adds container metadata v3 (`--metadata=basic|full`), split volumes
(`--split=SIZE`, automatic `.001` part sets), stdin/stdout pipes, OSREP v6 modes and the
SREP shared-library driver, entry-selection globs, stale staging cleanup and the public
C/Pascal library. `0.3.0` added live progress, folders/`.llyc` containers and optional
OSREP/SREP dedup filters inside containers. `0.2.0` added the encoder, legacy compat and
six binary targets; `0.1.0` was the decoder-only milestone. Decoder-only binaries
(`*-decoder`) provide `x`/`t`/`info`/`list`/`selftest`/`compat unpack` (including `.llyc`
v1/v2/v3 (v4 solid since the next release), split-volume reading and embedded-OSREP v7/v6 decode) and refuse `a`, `bench`
and `compat pack` with exit 1.

## Names, formats and streams

- `loly a` defaults to **`.lly`** for regular files: `data.bin` → `data.bin.lly` (in the
  input directory unless `-o`/`--output-dir` changes it). Raw output is v22c4b.
- A directory `DIR` → `DIR.llyc`; a regular file with `--osrep`/`--srep` → `FILE.llyc`
  (single-entry container). Containers are detected by content magic regardless of
  extension; renaming a raw stream to `.llyc` still decodes as raw.
- `loly x` strips a case-insensitive **`.lly`**, **`.loly`** or **`.lolz`** suffix from
  raw stream names; any other suffix gets `.out` appended. For containers it strips
  `.llyc` to a directory (`-o DIR`/`--output-dir=DIR` also works). Split parts strip the
  `.NNN` suffix first (`foo.lly.001` → `foo`, `foo.llyc.001` → `foo`).
- **Extension does not control format detection**: `x`, `t`, `info` and `list` parse the
  content regardless of filename. A valid stream named `mystery` decodes to `mystery.out`
  by default; use `-o NAME` for an exact output name.
- `.lolz` remains accepted forever for original lolz streams; `.loly` is a loly alias.
  loly output stays valid v22c4b and original-decoder acceptance is checked best-effort,
  but it is not promised forever (Wira, 2026-12-21).
- **Streaming (0.4.0):** input `-` means stdin for `a`/`x`/`t`/`info`/`list`/`bench`,
  spooled to a registered private temp file; it cannot be mixed with file inputs or
  repeated. `a`/`x` with stdin require explicit `-o PATH`, `-o -` or `--output-dir=DIR`
  (default base names `stdin.lly`, `stdin.out`, `stdin`). `-o -`/`--output=-` writes raw
  stream bytes to stdout for `a`/`x` only; status/stats/progress/errors go to stderr,
  `--json` with `-o -` exits 2, and `info`/`list` reject `-o` (but accept `--json -`).
  Container output/extraction to stdout, filters/includes/metadata with stdin `a`, and
  split to stdout are rejected (exit 2). Container input from stdin works for
  `t`/`info`/`list`/`x - -o DIR` via the spool. `a -o -` verifies before emitting; `x -o -`
  may leave a partial decoded prefix on late errors.
- **Split volumes (0.4.0):** `a --split=SIZE` (1 KiB..1 TiB, max 100000 parts) writes
  contiguous `BASE.001`, `.002`, ... parts for raw `.lly` and `.llyc` (no base file;
  concatenation is byte-identical to the unsplit output). Reading uses the `.001` entry
  point and discovers contiguous same-base siblings; `.002` given directly, gaps,
  ambiguous/noncanonical names and symlink parts are rejected.

## Common switches

- Short forms (0.5.2): `-1`..`-5` (level), `-d` (dict), `-b` (block size), `-s` (split),
  `-m` (metadata), `-i` (include), `-x` (exclude), `-D` (output dir); values are a separate
  argument. Not for `loly compat`.
- `-o PATH`, `--output=PATH` — output path (one input) or directory; `-o -` for raw stdout.
- `--output-dir=DIR` — output directory (exclusive with `-o`).
- `-f`, `--force` — replace/merge an existing output (otherwise refused); with `--split`
  removes stale higher regular numbered parts of the same base only.
- `-th N`, `--threads=N` — worker threads (0 auto or 1..256). Default for `a` since 0.6.0:
  auto at levels 1-3, one stream at 4-5. Auto gives each stream at least 8 MiB of input.
  Several streams compress worse, much worse on very repetitive data; `--threads=1` gives
  the best ratio and the same bytes on every machine.
- `--max-output=SIZE` — cap decoded output (`x`, `t`; for containers caps original bytes;
  `0` = no limit). Without it, `x` is limited by the free space of the destination
  (256M only if that cannot be queried); `t` and stdout output are unlimited.
- `--progress=auto|always|never`, `--no-progress` — live progress on stderr (`a`, `x`,
  `t`, `bench`); auto only on a TTY, `-q` suppresses, stdout/`--json` never polluted.
- Success lines show sizes, ratio and time (`t`: decoded bytes and time), with a `total:`
  line for several files; `-q` prints only errors. `info`/`list` say the original size of
  a raw stream is unknown (it is not stored).
- `--no-verify`, `--no-sync`, `--clean-temps` (stale temp files + `.loly-tmp-*` staging
  dirs, plus system temp for stdin/stdout runs), `-n/--dry-run`, `-q/--quiet`, `--stats`,
  `--json`, `--`.
- Split: `--split=SIZE` (`a` only; binary K/M/G suffixes; 1 KiB..1 TiB).
- Solid containers (`a`, since 0.8.0, off by default): `--solid[=SIZE]` compresses files
  together in blocks (default 64M); see [[Container]].
- Container selection (`a`; `x` too since 0.8.0, to extract part of a
  container): repeatable `--include=GLOB`, `--exclude=GLOB`
  (case-sensitive full relative path; `*` crosses `/`; `?` one UTF-8 char; other bytes
  literal; excludes win; selection on an unfiltered raw file is exit 2).
- Metadata: `--metadata=none|basic|full` (`a`; `x` only accepts `none`) and
  `--no-metadata` (alias for `none`; on `x` suppresses applying metadata).
- Encoder parameters (`a`): `--level=1..5`, `--dict=SIZE`, `--block-size=SIZE`,
  `--lmode=0|1`, `--parser-paths`, `--ldmf=on|off`, `--ldmf-min-len`,
  `--ldmf-memory`, `--ldmf-parser`, `--detect=on|off`, `--oh`, `--os`, `--fba`, `--fbb`.
- `--rolz` (`a` only; since 0.7.0, off by default): an extra match type (ROLZ,
  header `rt=1`). It made text files about 1.4-2.7 % smaller and logs 3-7 % in our tests; executables and mixed data gain under 1 %. Decoding needs more time and up to 56 MiB more memory per stream.
  The original unpacker reads these streams; loly 0.6.0 and older do not.
- Container filters (`a` only, mutually exclusive): `--osrep[=PARAMS]` (embedded MIT OSREP
  0.0.23; v7/`-m6` default `minlen=512,align=16,block=8M,digest=off`; v6 modes
  `mode=m0..m5`/`mx` with `minlen/block/digest/stride/chain/threads/seed/dup`),
  `--srep[=PARAMS]` (external driver, default `-m3`, parameter allowlist),
  `--srep-path=PATH` (`a`, `x`, `t`; executable or shared library
  `libsrep.so`/`.so.*`/`.dylib`/`srep.dll`). Raw `.lly` files never carry filters.

## Library / API (0.4.0)

- Header: `src/c/loly.h` (includes `src/c/loly_dec.h`); contract: `docs/API.md`.
- Build: `make lib` / `lib-linux-x64` → `build/lib-linux-x64/libloly.a` (static, PIC,
  decoder+encoder+inspect); `make lib-linux-x64-decoder` → decoder+inspect subset;
  `make examples` → C and Pascal demos. ABI version 2; no shared-library build yet.
- Functions: `loly_decode`, `loly_decode_stream`, `loly_inspect`, `loly_inspect_stream`,
  `loly_encode`, `loly_codec_version`, `loly_codec_capabilities`; Pascal facade
  `src/fpc/loly_capi.pas`. Streaming entry points read through a callback without
  loading the whole raw stream (used by the CLI for split volumes); containers, filters
  and metadata are CLI-layer features, not C API. Raw streams have no checksum; the API
  validates structure, not arbitrary corruption.

## Safety rules

- Never overwrite without `-f`; refuse an output equal to any input path or inode; refuse
  duplicate outputs in one run.
- Raw outputs are written to `.loly-tmp-<pid>-<seq>` in the destination directory, `fsync`,
  renamed without clobber, directory fsynced. Splits stage all parts in a private
  `.loly-tmp-<pid>-<seq>` directory, verify unless `--no-verify`, then publish all parts.
- Containers: extraction/creation uses private staging directories and publishes
  atomically only after every entry stream, original size and SHA-256 verify; safe paths
  reject absolute/`..`/backslash/colon/control/duplicate/case-colliding names; symlinks and
  special files inside a directory are skipped with warnings and never followed (v3
  `full` stores validated relative symlinks).
- v3 metadata extraction verifies content/hardlinks first, applies directory modes/mtimes
  deepest-first, falls back to verified hardlink copy, and refuses merge-time symlink
  traversal; `x --no-metadata` skips applying modes/times/owner/xattrs.
- `--clean-temps` removes stale loly temporaries and `.loly-tmp-<pid>-<seq>` staging
  directories (regular files/dirs, owned where supported, older than 1 h, dead pid);
  Windows checks attributes/reparse points and uses PID liveness only.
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
./build/loly a folder                         # folder -> folder.llyc (v2)
./build/loly a --metadata=full folder         # v3: mtime/modes/uid/gid/hardlinks/safe symlinks/xattrs
./build/loly x -o restored folder.llyc        # extract container
./build/loly x --no-metadata -o restored folder.llyc  # extract without applying metadata
./build/loly a --include='*.log' --exclude='tmp/*' folder  # entry selection
./build/loly list --json folder.llyc          # entry list/filter/metadata
./build/loly t folder.llyc                    # verify all streams/sizes/SHA-256
./build/loly a --split=64M big.bin            # big.bin.lly.001, .002, ... (no base file)
./build/loly x big.bin.lly.001 -o big.bin     # auto-read contiguous parts
./build/loly a --osrep data.bin               # single-entry .llyc with embedded OSREP
./build/loly a --osrep=minlen=64,align=1 dir  # OSREP v7 params
./build/loly a --osrep=mode=m3,minlen=8,block=64K,digest=on dir  # OSREP v6 mode
./build/loly a --srep='-m3 -l64' --srep-path=./srep dir
./build/loly a --srep --srep-path=/opt/srep/libsrep.so dir       # shared library
./build/loly x --srep-path=./srep dir.llyc    # decoding SREP container needs driver
./build/loly a --progress=always -o out.lly file
cat in.bin | ./build/loly a --level=1 - -o - > stream.lly  # stdin -> stdout
./build/loly x - -o - < stream.lly > out.bin              # stdin -> stdout
./build/loly x - -o extracted < archive.llyc              # container via stdin spool
./build/loly compat pack -mt1 -d16m in.bin out.lolz       # legacy grammar
```

The original positional CLI (`lolz_x64.exe [options] in out`, `cls-lolz_*.exe in out`,
`CLS.ini`/`arc.ini`) is not reproduced by the modern CLI; it is provided by the separate
native legacy compatibility layer (`loly compat ...` or argv0 aliases), see
[[Compatibility]].
