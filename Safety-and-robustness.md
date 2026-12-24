# Safety and robustness

`loly` treats input streams as untrusted data. The FreePascal layer owns argument parsing,
paths, bounds, output policy, atomic I/O and cleanup; the C codec core validates sizes and
counts and reports `LOLY_ERR_FILE` with a message instead of trusting the stream.

## Design rules

- **No checksum in raw streams**: lolz streams have no CRC/hash. The decoder validates
  lengths, bounds, framing and internal consistency; it cannot authenticate raw data.
  `.llyc` containers add manifest SHA-256 + per-original-file SHA-256 (and v3 metadata
  SHA-256) and verify them before extraction publication; OSREP filters also have CRC/VHASH
  internally (OSREP digest optional).
- **Never write on failure**: decoded output is written to a temporary file in the
  destination directory, `fsync`ed (unless `--no-sync`) and published with
  `renameat2(RENAME_NOREPLACE)` or `link+unlink` (no clobber without `-f`). Split volumes
  stage all parts in a private `.loly-tmp-<pid>-<seq>` directory, verify unless
  `--no-verify`, then publish all parts; failure/cancel removes staging and publishes
  nothing. Raw stdout (`-o -`) is not atomic: `a -o -` verifies before emitting,
  `x -o -` documents partial decoded prefixes on late errors.
- **Never overwrite without `-f`**; an output equal to any input path/inode is refused; two
  inputs producing the same output are refused. With `--split`, `-f` removes stale higher
  numbered regular parts of the exact base only (never symlinks/unrelated files).
- **Output limit:** without `--max-output`, `x` is limited by the destination's free space
  and `t`/stdout are unlimited. A limit (that one or `--max-output=SIZE`; `0` = unlimited)
  is enforced against declared
  sizes and emitted bytes, in normal and test-only (`-n`) modes; stdin is spooled to a
  registered temp before output clobber checks.
- **Signals**: `SIGINT`/`SIGTERM`/`SIGHUP` abort cleanly (exit 128+sig, e.g. 130/143/129),
  removing registered temporaries/staging; broken pipes are reported, SIGPIPE ignored.
  `--clean-temps` removes stale loly temp files and `.loly-tmp-<pid>-<seq>` staging
  directories (owned where supported, older than 1 h, dead pid; system temp included for
  stdin/stdout runs; Windows checks attributes/reparse points and PID liveness only).
- **No reproduction of original defects**: on malformed input the original decoder can
  page-fault, hang, return garbage or exit 0 with 0 bytes; `loly` instead returns a clean
  error (exit 1) with no partial output. `-lm1..4` and `rt=2` streams are rejected cleanly;
  `-dt0` streams (which crash the original decoder) decoded byte-exact in the tests.
- **Hardening**: C code compiles with `-std=c99 -Wall -Wextra -Wpedantic -Wshadow
  -Wstrict-prototypes -Wmissing-prototypes`; no mutable global state; decodes are
  reentrant/thread-independent; reproducible builds with `SOURCE_DATE_EPOCH`.

## Containers, metadata, splits and filters (0.3.0, extended 0.4.0)

- `.llyc` parsing bounds-checks magic/version, manifest/trailer sizes, entry counts,
  offsets/ranges (no overlaps/out-of-range), SHA-256 fields, filter metadata lengths/
  control chars, and rejects malformed/truncated inputs cleanly. v3 metadata parsing
  enforces policy/feature bits, size caps, metadata SHA-256, unique hardlink groups
  (one base file, link count/size/SHA-256/metadata match), lexical containment of relative
  symlink targets and rejection of unsafe/absolute symlinks; unknown versions/kinds/flags/
  policies are rejected.
- Path validation rejects absolute paths, `..`, backslash/colon, control/NUL, empty
  components, duplicate/case-colliding names and file/dir ancestor conflicts; symlinks and
  special files are not followed/stored by default (`full` stores only safe relative
  symlinks). Extraction stages into a private temp dir and atomically publishes only after
  every entry stream, original size and SHA-256 verify; metadata is applied after content
  verification (dir modes/mtimes deepest-first), hardlink copy fallback is verified
  per-path, and merge-time extraction refuses symlink targets traversing existing
  destination symlinks; `--no-metadata` suppresses applying metadata.
- Split volumes: `.001` is the entry point, parts must be regular non-symlink files of the
  same base; direct `.002`+ entry, missing gaps, duplicate/noncanonical numeric suffixes
  and symlink parts are rejected with clear errors; `--split` with `-o -` is exit 2; stdin
  spooling/vector rules enforced.
- SREP child runs use private temp dirs (`in.dat`/`out.dat`), no shell, stderr
  capture/size caps, signal cancellation/cleanup; SREP shared-library calls run in-process
  (cannot be interrupted mid-call; cancellation checked before/after and temp files
  cleaned on return). OSREP runs in-process with bounded output sizes (`OsrepM6Bound`/
  `OsrepV6Bound`, expected original size) and progress/cancel hooks (64 KiB read/hash
  polling, 256 KiB finder/block/decode chunk checks). `SIGKILL` can leave
  `.loly-srep-*`/staging temp dirs for manual cleanup.
- Filters live only inside containers (never raw streams); metadata scope is POSIX rwx+
  sticky, uid/gid, mtime, hardlinks, safe relative symlinks and `user.*` xattrs (no ACLs,
  special files, absolute symlinks; Windows owner/xattrs/symlinks out of scope).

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
| 0.4.0 merged-main suites | CLI 503, container 828 (Linux+Wine+decoder-only; ~800 Linux-only), srep 521 (516 without decoder-only; real SREP skipped in merge suite; 541 with real SREP 3.96), API 19, compat 277, decoder 112/112, selftest 91 |
| 0.4.0 container v1/v2/v3, metadata, split, globs, streams, malformed/safe-path tests | pass (`tests/cli/cli_smoke.sh`, `container_smoke.sh`, `srep_smoke.sh`) |
| 0.4.0 decoder optimized paths (112 fixtures, ASan/UBSan, SSE2 + scalar fallback) | pass, byte-identical |
| 0.4.0 Wine 10 Windows binaries | selftests 91/91; v3 `basic`/`full` and split roundtrips verified |
| 0.4.0 static/reproducible builds | `make check_static` + `make check_repro` / `check_repro.sh --all --release` PASS (9 target pairs + packaging) |

Note: stricter header validation rejects some header mutations that the Python reference
decoder tolerated (reserved bits/bytes, invalid parameters, zero dictionary). This is
intentional and not a compatibility issue for valid streams.

## Limitations

- No integrity/authentication in raw streams: a damaged stream may decode to wrong bytes
  without detection; `t` verifies only that decoding completes safely. Containers verify
  their own SHA-256 digests but are not signed/authenticated.
- Windows behavior is verified under Wine 10 and by manual runs on real Windows 10, 7 and
  (x86 decoder) XP VMs; real
  `libsrep.so`/`srep.dll` runtime is unverified; SREP library calls are not interruptible
  mid-call; macOS CI passed on main `7d1fef3` (pure-Pascal OSREP fallback; Darwin metadata stores mtime seconds).
- Fuzz coverage is extensive but not a proof; report crashes with a reproducer.
- The reference binaries are not sandboxed by `loly`; they are only used by developers.
