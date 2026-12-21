# Safety and robustness

`loly` treats input streams as untrusted data. The FreePascal layer owns argument parsing,
paths, bounds, output policy, atomic I/O and cleanup; the C codec core validates sizes and
counts and reports `LOLY_ERR_FILE` with a message instead of trusting the stream.

## Design rules

- **No checksum in raw streams**: lolz streams have no CRC/hash. The decoder validates
  lengths, bounds, framing and internal consistency; it cannot authenticate raw data.
  `.llyc` containers (0.3.0) add manifest SHA-256 + per-original-file SHA-256 and verify
  them before extraction publication; OSREP filters also have CRC/VHASH internally.
- **Never write on failure**: decoded output is written to a temporary file in the
  destination directory, `fsync`ed (unless `--no-sync`) and published with
  `renameat2(RENAME_NOREPLACE)` or `link+unlink` (no clobber without `-f`).
- **Never overwrite without `-f`**; an output equal to any input path/inode is refused; two
  inputs producing the same output are refused.
- **`--max-output=SIZE`** (default 256 MiB; `0` = unlimited) is enforced against declared
  sizes and emitted bytes, in normal and test-only (`-n`) modes.
- **Signals**: `SIGINT`/`SIGTERM` abort cleanly through the progress callback (exit
  130/143), removing the temporary file. `--clean-temps` removes only stale loly
  temporaries (regular files, owned, older than 1 h, dead pid).
- **No reproduction of original defects**: on malformed input the original decoder can
  page-fault, hang, return garbage or exit 0 with 0 bytes; `loly` instead returns a clean
  error (exit 1) with no partial output. `-lm1..4` and `-rt1` streams are rejected cleanly;
  `-dt0` streams (which crash the original decoder) decode byte-exact.
- **Hardening**: C code compiles with `-std=c99 -Wall -Wextra -Wpedantic -Wshadow
  -Wstrict-prototypes -Wmissing-prototypes`; no mutable global state; decodes are
  reentrant/thread-independent.

## Containers and filters (0.3.0)

- `.llyc` parsing bounds-checks magic/version, manifest/trailer sizes, entry counts,
  offsets/ranges (no overlaps/out-of-range), SHA-256 fields, filter metadata lengths/
  control chars, and rejects malformed/truncated inputs cleanly.
- Path validation rejects absolute paths, `..`, backslash/colon, control/NUL, empty
  components, duplicate/case-colliding names and file/dir ancestor conflicts; symlinks
  and special files are not followed/stored. Extraction stages into a private temp dir
  and atomically publishes only after every entry stream, original size and SHA-256
  verify. SREP child runs use private temp dirs (`in.dat`/`out.dat`), no shell, stderr
  capture/size caps, signal cancellation/cleanup; OSREP runs in-process with bounded
  output sizes (`OsrepM6Bound`). `SIGKILL` can leave `.loly-srep-*`/staging temp dirs for
  manual cleanup.
- `--clean-temps` covers stale temp files, not stale container staging directories yet;
  filters apply only inside containers (never raw streams).

## Verification

| check | result |
|---|---|
| Committed core fixtures (`tests/run_diff.sh -- tests/decoders/loly.sh`) | 112/112 pass (byte-exact `exact`, clean failure for malformed, `safe` may reject) |
| Large fixtures (`--all --filter big_`) | 17/17 |
| Random differential fuzz (`tests/extra/fuzz_diff.py`, seed 140014) | 100/100 pass against the original oracle |
| Feature probes (`tests/extra/feature_probes.py`, 88 cases) | 88/88 after the DXT5 `dmY=4` cost fix (regression subset 20/20 DXT) |
| Mutation fuzz (`tests/extra/run_mutation_fuzz.py`, 2,589 mutations) | 0 violations: clean nonzero exits, no timeouts/signals/tracebacks, no partial or unbounded output |
| ASan + UBSan + LeakSanitizer on 112 core fixtures | clean (decoder phase, WP13) |
| ABI contract test (input kinds, sink errors, test-only, max_output, progress/cancel, threads) | pass |
| 0.3.0 CLI / container / srep suites | 206 / 279 / 285 checks (326 with local SREP), selftest 67 |
| 0.3.0 container malformed/safe-path tests + OSREP/SREP error/cancel/temp cleanup | pass (see `tests/cli/container_smoke.sh`, `srep_smoke.sh`) |
| 0.3.0 decoder optimized paths (112 fixtures, ASan/UBSan, SSE2 + scalar fallback) | pass, byte-identical |

Note: stricter header validation rejects some header mutations that the Python reference
decoder tolerated (reserved bits/bytes, invalid parameters, zero dictionary). This is
intentional and not a compatibility issue for valid streams.

## Limitations

- No integrity/authentication: a damaged stream may decode to wrong bytes without
  detection; `t` verifies only that decoding completes safely.
- Fuzz coverage is extensive but not a proof; report crashes with a reproducer.
- The reference binaries are not sandboxed by `loly`; they are only used by developers.
