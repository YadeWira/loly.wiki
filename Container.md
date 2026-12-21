# Container and folders (`.llyc`)

Full specification: [`docs/CONTAINER.md`](https://github.com/YadeWira/loly/blob/main/docs/CONTAINER.md).

`.llyc` is a separate versioned multi-file container for folder support, added in 0.3.0
(WP37 + WP40). It does not change raw `.lly`/`.loly`/`.lolz` v22c4b streams.

## Format (version 2; v1 readable)

- Header (32 bytes): magic `"LOLYCTN\x1a"`, version, flags, header size. `x`/`t`/`info`/
  `list` detect it by content magic, not by extension.
- Payload: each regular file is an independent, complete v22c4b stream; streams do not
  overlap. Directory entries preserve empty directories. No solid mode yet.
- Manifest (at `manifest_offset`): version, entry count, encoder options, strict flag/
  reserved checks, 80-byte manifest header, then entries and trailer (`LLYCEOF2`, manifest
  offset/size, total size, entry count, manifest SHA-256). Version 1 (`LLYCEOF1`) remains
  readable/testable/extractable and reports `filter: "none"`.
- Entry: on-disk original relative path (UTF-8, `/` separators), original uncompressed
  size + SHA-256 (bytes after inverse filter), stored stream offset/size, method (`1` =
  lolz v22c4b stream for files, `0` for dirs), entry flags, per-entry filter metadata.
- Version 2 records per-container and per-entry filter = `none`/`osrep`/`srep`, canonical
  params and implementation version. Compression = original → filter → v22c4b; extraction
  = v22c4b decode → inverse filter → original size/SHA-256 check → publish. See
  [[OSREP and SREP filters|SREP]].

## Safety and behavior

- `loly a DIR` walks the tree deterministically (sorted entries), preserves relative paths
  and empty dirs, skips symlinks and special files with a `WARNING:` (never follows/stores
  them), and uses per-entry v22c4b streams via the normal C codec ABI/options.
- Path validation rejects absolute paths, `..`, backslash/colon separators, control/NUL
  chars, empty components, duplicate or case-colliding names, file/dir ancestor conflicts
  and overlapping/out-of-bounds stored ranges; malformed/truncated manifests and trailers
  fail cleanly with bounds checks. Extraction staging uses private temp dirs; nothing is
  published until every entry is decoded, inverse-filtered and checked against manifest
  size/SHA-256. Existing destinations require `-f` (regular-file replacement or directory
  merge with type/symlink preflight); output == input is refused.
- `loly list` shows entries and filter; `info` shows container summary/options; JSON
  exposes `container`, version, counts, sizes, hashes, filter metadata and entries.
  `t` verifies every stream, filter inverse, size and SHA-256 without writing; dry-run,
  `--max-output`, `--threads`, encoder options and `--stats` are supported.
- Not stored yet: timestamps, permissions/modes, ownership, hardlink identity, symlinks,
  ADS/xattrs. `--clean-temps` does not yet clean stale staging directories. No solid/
  whole-container mode, split volumes or streaming I/O yet. Filters are one per container
  (no mixed filters per entry). Progress/cancellation (post-0.3.0 main) covers
  `read+hash`, OSREP passes, `unfilter osrep` + `sha256`; external SREP has no internal
  progress (codec stages carry `[osrep]`/`[srep]` tags by default); Ctrl+C is
  polled during read/hash and OSREP safe points.
