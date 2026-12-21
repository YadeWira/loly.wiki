# OSREP and SREP filters

Full specification: [`docs/SREP.md`](https://github.com/YadeWira/loly/blob/main/docs/SREP.md).

Added in 0.3.0 (WP40): optional per-entry dedup planner inside `.llyc` containers.
Pipeline (container-only; raw `.lly`/`.loly`/`.lolz` stay pure v22c4b):

```
a: original bytes -> forward filter -> loly v22c4b stream -> .llyc payload
x: .llyc payload -> loly decode -> inverse filter -> size/SHA-256 check -> publish
t: same as x into a discarding sink
```

Container v2 stores filter id (`none`/`osrep`/`srep`), canonical params and version; `list`/
`info`/JSON expose them. v1 containers remain filter `none`.

## CLI

```
loly a --osrep [options] FILE|DIR...        # embedded OSREP, defaults
loly a --osrep=PARAMS ... / --osrep:PARAMS
loly a --srep  [options] FILE|DIR...        # external SREP driver, default -m3
loly a --srep=PARAMS ... / --srep:PARAMS
loly a --srep-path=PATH ...                 # explicit driver (a, x, t)
loly x/t --srep-path=PATH CONTAINER...
```

- `--osrep` and `--srep` are mutually exclusive (exit 2). Filter options are only valid on
  `a`; `--srep-path` is valid on `a`/`x`/`t`. Unfiltered regular files stay raw `.lly`;
  filtered regular files become single-entry `.llyc`; directories become `.llyc` with the
  filter on every regular-file entry. No automatic fallback from an explicit filter: a
  missing/failing driver is a clean error (exit 1) with no output.
- OSREP params: comma `key=value` (`minlen`/`l`, `align`/`a`, `block`/`blocksize`/`b`,
  `digest`/`hash`); defaults `minlen=512,align=16,block=8M,digest=off`; ranges enforced.
- SREP params: whitespace-separated switch allowlist (method `-m0..-m5/-mx`, `-l*`, `-c*`,
  `-a*`, `-b*`, `-t*`, `-s*`, `-v*`, `-f`, `-hash*`, `-mem*`, `-mmap`...); paths/`-d`/
  `-temp=`/`-delete` rejected (exit 2); canonical stored form joined by spaces.

## Embedded OSREP (MIT, bundled)

- Vendor copy: **OSREP 0.0.23**, MIT, under `contrib/osrep/` (units + freestanding C objects
  for Linux/Windows x86/x64 + arm64, `LICENSE`, `VERSION`, `README.md` attribution; copied
  from ytool's embeddable `-m6` unit package, upstream `omega-srep`).
- Uses `osrep_m6.pas` (`OsrepM6Encode`/`OsrepM6OrigSize`/`OsrepM6Decode`), `.osr` **v7** /
  `-m6` memory-to-memory. In-process, no external binary, no global state, self-contained
  decode; linked into full and decoder-only builds. Only `-m6`/v7 is exposed (no OSREP CLI
  or v6 modes).
- Memory based; OSREP search single-threaded (`--threads` applies to loly stages).
  Filter version recorded as `OSREP 0.0.23`; params stored canonically; decode validates
  the `.osr` header/footer original size against the manifest and OSREP checks CRC/VHASH.

## External SREP (proprietary, not bundled)

- SREP sources/binary are not in the repo. Discovery: `--srep-path`, then next to loly
  (`srep64`/`srep64.exe`/`srep`/`srep.exe`), then `PATH`. Missing/non-executable path is a
  clean error.
- **3.94+ recommended**; 3.93a can emit archives 3.94+ cannot decode. First use probes the
  driver with an empty input and parses its `SREP <ver>` banner; older/unknown versions
  warn on stderr once per path; discovered banner stored as `filter_version`. Decoding
  invokes `<srep> -d -v0 <in> <out>` (archive self-describing); decoding a SREP container
  needs the driver.
- Isolation: no shell; Unix `fork`/`execv`, Windows `CreateProcessW` with quoted args and
  `CREATE_NO_WINDOW`, private `.loly-srep-<pid>-<seq>` temp dir with `in.dat`/`out.dat`,
  stderr captured and last ~512 chars included on failure, size caps
  (`original + max(1 MiB, original/8)`), signal kill/cleanup (SIGINT/SIGTERM/SIGHUP;
  SIGKILL may leave a temp dir). `libsrep.so`/`srep.dll` library integration is not
  implemented yet.

## Progress and cancellation (post-0.3.0 main)

Container creation/extraction/verification reports `filter osrep read+hash NAME`, the
three OSREP encoder passes (`pass 1/3` filter, `2/3` matches, `3/3` blocks) with
per-pass bytes/percent/elapsed/speed/ETA, `unfilter osrep` decode progress and
`unfilter osrep sha256` verification through the normal `--progress` UI (stderr only,
TTY bar or plain lines, `-q`/`--json` unchanged). Codec stages of filtered containers
carry a default `[osrep]`/`[srep]` tag in every progress line/bar. External SREP shows a static filter
stage line (driver exposes no internal progress). SIGINT/TERM/HUP is polled while
reading/hashing container files (64 KiB chunks) and at OSREP safe points (256 KiB finder
pieces, block boundaries, decode chunks); cancellation exits 128+sig promptly, cleans
temporaries/staging and publishes nothing. SREP children are killed as before.

## Limits and tests

- No mixed filters, no solid/cross-entry dedup, no v6 OSREP, no libsrep; OSREP adds stream
  overhead so can be larger than raw `.lly` on small/already-compressible data (loly's
  `ldmf` already catches many repeats). Ratio/speed on larger corpora still to benchmark.
- `tests/cli/srep_smoke.sh` (296 checks; 337 with local SREP 3.93a via `LOLY_TEST_SREP`)
  covers OSREP roundtrips/params/determinism, folders, dry-run/overwrite/JSON/list/info,
  malformed containers, raw `.lly` unchanged, committed fixtures, read+hash/filter/
  unfilter/sha256 progress details, prompt OSREP SIGINT cancellation, fake/missing/
  cancelled SREP driver and temp cleanup.
