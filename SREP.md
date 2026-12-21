# OSREP and SREP filters

Full specification: [`docs/SREP.md`](https://github.com/YadeWira/loly/blob/main/docs/SREP.md).

Added in 0.3.0 (WP40), extended in 0.4.0 (WP43 + 0.3.1): optional per-entry dedup
pipeline inside `.llyc` containers. Pipeline (container-only; raw
`.lly`/`.loly`/`.lolz` stay pure v22c4b):

```
a: original bytes -> forward filter -> loly v22c4b stream -> .llyc payload
x: .llyc payload -> loly decode -> inverse filter -> size/SHA-256 check -> publish
t: same as x into a discarding sink
```

Container v2/v3 stores filter id (`none`/`osrep`/`srep`), canonical params and version;
`list`/`info`/JSON expose them. v1 containers remain filter `none`.

## CLI

```
loly a --osrep [options] FILE|DIR...        # embedded OSREP, defaults (m6/v7)
loly a --osrep=PARAMS ... / --osrep:PARAMS
loly a --osrep=mode=m3,minlen=8,block=64K ...  # OSREP v6 mode
loly a --srep  [options] FILE|DIR...        # external SREP driver, default -m3
loly a --srep=PARAMS ... / --srep:PARAMS
loly a --srep-path=PATH ...                 # explicit driver (a, x, t)
loly a --srep --srep-path=/opt/srep/libsrep.so dir   # SREP shared library
loly x/t --srep-path=PATH CONTAINER...
```

- `--osrep` and `--srep` are mutually exclusive (exit 2). Filter options are only valid on
  `a`; `--srep-path` is valid on `a`/`x`/`t`. Unfiltered regular files stay raw `.lly`;
  filtered regular files become single-entry `.llyc`; directories become `.llyc` with the
  filter on every regular-file entry. No automatic fallback from an explicit filter: a
  missing/failing driver is a clean error (exit 1) with no output. Filters cannot be used
  with stdin `a` (exit 2).
- OSREP params: comma `key=value`. `m6` (default) uses `minlen`/`l`, `align`/`a`,
  `block`/`blocksize`/`b`, `digest`/`hash` (defaults `minlen=512,align=16,block=8M,
  digest=off`); v6 modes `mode=m0..m5`/`mx` add `minlen`, `block`, `digest` (default on),
  `stride`, `chain`, `threads`, `seed`, `dup`. Bad keys/ranges/combinations are exit 2.
- SREP params: whitespace-separated switch allowlist (method `-m0..-m5/-mx`, `-l*`, `-c*`,
  `-a*`, `-b*`, `-t*`, `-s*`, `-v*`, `-f`, `-hash*`, `-mem*`, `-mmap`...); paths/`-d`/
  `-temp=`/`-delete` rejected (exit 2); canonical stored form joined by spaces.

## Embedded OSREP (MIT, bundled)

- Vendor copy: **OSREP 0.0.23**, MIT, under `contrib/osrep/` (units + freestanding C objects
  for Linux/Windows x86/x64 + arm64, `LICENSE`, `VERSION`, `README.md` attribution; copied
  from ytool's embeddable `-m6` unit package, upstream `omega-srep`).
- Default keeps `osrep_m6.pas` (`OsrepM6Encode`/`OsrepM6OrigSize`/`OsrepM6Decode`), `.osr`
  **v7** / `-m6` memory-to-memory; stored/serialized form unchanged from 0.3.0.
- 0.4.0 adds v6 modes `m0..m5` (`mx` = `m5`; suffix spellings canonicalized) using
  `EncodeToStream`/`TArchiveReader`/`BuildDedup` over memory streams; decode selects the
  decoder from stored metadata with expected-size/max-output caps (m6 metadata with v6
  stream or vice versa rejected). In-process, no external binary, no global state,
  self-contained decode; linked into full and decoder-only builds (decoder-only decodes
  v7 and v6).
- Memory based; OSREP search single-threaded in m6 (`--threads` applies to loly stages; v6
  `threads` param controls per-block encoder workers). Filter version recorded as
  `OSREP 0.0.23`; params stored canonically; OSREP checks CRC/VHASH and loly checks
  original size + SHA-256.

## External SREP (proprietary, not bundled)

- SREP sources/binary are not in the repo. Drivers: executable (`srep64`/`srep`/`srep.exe`)
  or shared library (`libsrep.so`/`libsrep*.so`/`.so.*`/`.dylib`/`srep.dll` exporting
  `srep_run`/`srep_version`). Discovery: `--srep-path` (a path ending in `.so`/`.so.*`/
  `.dylib`/`.dll` selects the library; otherwise executable), then libraries next to loly
  followed by executables (`srep64`/`srep64.exe`/`srep`/`srep.exe`), then the same names
  in `PATH`. Missing/non-executable/bad-library path is a clean error.
- **3.94+ recommended**; 3.93a can emit archives 3.94+ cannot decode. First use probes the
  driver with an empty input and parses its `SREP <ver>` banner (or calls
  `srep_version()`); older/unknown versions warn on stderr once per path; discovered
  version stored as `filter_version`. Decoding invokes the driver with `-d -v0 in out`
  exactly like the executable; decoding a SREP container needs the driver.
- Executable isolation: no shell; Unix `fork`/`execv`, Windows `CreateProcessW` with
  quoted args and `CREATE_NO_WINDOW`, private `.loly-srep-<pid>-<seq>` temp dir with
  `in.dat`/`out.dat`, stderr captured and last ~512 chars included on failure, size caps
  (`original + max(1 MiB, original/8)`), signal kill/cleanup (SIGINT/SIGTERM/SIGHUP;
  SIGKILL may leave a temp dir). Shared library: `srep_run(argc, argv, in, out, err)` with
  null-device in/out and temp stderr; the call runs in-process so it cannot be interrupted
  mid-call (cancel checked before/after; temp cleanup on return).
- Verified: real SREP 3.96 Linux (`srep64`, 541 checks), real SREP 3.95 Windows (`srep.exe`
  under Wine 10, `a/info/t/x` byte-identical), SREP 3.93a warning; test-only fake
  `libfakesrep.so`/`libfakesrep.dll` for the library branch (not committed). Real upstream
  `libsrep.so`/`srep.dll` runtime remains unverified.

## Progress and cancellation (0.3.1 integrated in 0.4.0)

Container creation/extraction/verification reports `filter osrep read+hash NAME`, the
three OSREP encoder passes (`pass 1/3` filter, `2/3` matches, `3/3` blocks; `pass p/1` for
v6 single-pass modes) with per-pass bytes/percent/elapsed/speed/ETA, `unfilter osrep`
decode progress and `unfilter osrep sha256` verification through the normal `--progress`
UI (stderr only, TTY bar or plain lines, `-q`/`--json` unchanged). Codec stages of filtered
containers carry a default `[osrep]`/`[srep]` tag in every progress line/bar. External
SREP shows a static filter stage line refreshed while waiting; an in-process library call
shows the static line until it returns. SIGINT/TERM/HUP is polled while reading/hashing
container files (64 KiB chunks) and at OSREP safe points (256 KiB finder pieces, block
boundaries, decode chunks, each v6 block/dedup boundary); cancellation exits 128+sig
promptly, cleans temporaries/staging and publishes nothing. SREP children are killed as
before.

## Limits and tests

- No mixed filters, no solid/cross-entry dedup, no OSREP CLI scripting surface (units are
  called over memory streams); OSREP adds stream overhead so can be larger than raw
  `.lly` on small/already-compressible data (loly's `ldmf` already catches many repeats).
  Filters help repetitive/tiled/far-repeat large cases; see
  [`docs/FILTERS-BENCH.md`](https://github.com/YadeWira/loly/blob/main/docs/FILTERS-BENCH.md)
  (34 cases, measured with 0.3.0 codec unchanged in 0.4.0; no v6/lib benchmark yet).
- `tests/cli/srep_smoke.sh`: **521 checks** on merged 0.4.0 main with decoder-only present
  (516 without it; 500 base; real external SREP skipped in the merge suite; 541 with real
  SREP 3.96; +16 optional library checks with `LOLY_TEST_SREP_LIB`). Covers OSREP
  roundtrips/params/determinism, all v6 modes `m0..m5`/`mx` and extra params, v7/v6
  metadata mismatch rejection, folders, dry-run/overwrite/JSON/list/info, malformed
  containers, raw `.lly` unchanged, committed fixtures, read+hash/filter/unfilter/sha256
  progress details, prompt OSREP SIGINT cancellation, fake/missing/cancelled SREP driver
  and temp cleanup, library driver (with env).
