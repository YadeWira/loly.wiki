# Container and folders (`.llyc`)

Full specification: [`docs/CONTAINER.md`](https://github.com/YadeWira/loly/blob/main/docs/CONTAINER.md).

`.llyc` is a separate versioned multi-file container for folder support, added in 0.3.0
(WP37 + WP40), extended in 0.4.0 with entry-selection globs (WP41), opt-in version 3
metadata (WP44) and split volumes (WP45). It does not change raw `.lly`/`.loly`/`.lolz`
v22c4b streams.

## Format (versions 1–3)

- Header (32 bytes): magic `"LOLYCTN\x1a"`, version, flags, header size. `x`/`t`/`info`/
  `list` detect it by content magic, not by extension.
- Payload: each regular file is an independent, complete v22c4b stream; streams do not
  overlap. Directory entries preserve empty directories. The exception is the opt-in solid
  layout below.
- Manifest (at `manifest_offset`): version, entry count, encoder options, strict flag/
  reserved checks, manifest header, then entries and trailer (`LLYCEOF2` for v2; v3 uses
  `LLYCEOF3`, 96-byte header); manifest SHA-256. Version 1 (`LLYCEOF1`) remains
  readable/testable/extractable and reports `filter: "none"`.
- Entry: on-disk original relative path (UTF-8, `/` separators), original uncompressed
  size + SHA-256 (bytes after inverse filter), stored stream offset/size, method (`1` =
  lolz v22c4b stream for files, `0` for dirs), entry flags, per-entry filter metadata.
- Version 2 records per-container and per-entry filter = `none`/`osrep`/`srep`, canonical
  params and implementation version. Compression = original → filter → v22c4b; extraction
  = v22c4b decode → inverse filter → original size/SHA-256 check → publish. See
  [[OSREP and SREP filters|SREP]].
- Default `loly a` writes **byte-identical v2** containers. **Version 3** is opt-in via
  `a --metadata=basic|full`: it adds a metadata policy + feature mask and per-entry
  metadata: `basic` stores file/dir mtime (seconds+nanoseconds) and rwx/sticky mode bits;
  `full` adds POSIX uid/gid, hardlink groups (one data stream + hardlink entries with
  per-path SHA-256), validated relative symlinks and `user.*` xattrs where supported.
  Windows stores 100ns mtime, read-only-derived mode and NTFS hardlinks, and skips
  symlinks/owner/xattrs. `list`/`info`/JSON expose `container_version`, policy, features
  and per-entry metadata. Metadata is also covered by a SHA-256 and strict size caps.
- **Split volumes**: a raw stream or container can be written as contiguous
  `BASE.001`, `.002`, ... parts (`a --split=SIZE`, 1 KiB..1 TiB, max 100000 parts) with no
  base file; concatenation in numeric order is byte-identical to the unsplit output.
  `x`/`t`/`info`/`list` auto-read from `.001`; a multi-part seekable reader crosses part
  boundaries for header/manifest/entries/filters. See [[Using loly|Using-loly]].

## Safety and behavior

- `loly a DIR` walks the tree deterministically (sorted entries), preserves relative paths
  and empty dirs, skips symlinks and special files with a `WARNING:` by default (never
  follows/stores them; `full` on Unix stores safe relative symlinks), and uses per-entry
  v22c4b streams via the normal C codec ABI/options.
- **Solid containers** (0.8.0): `a --solid[=SIZE]` writes format version 4, where
  files ordered by extension and name share one stream per block of at most `SIZE`
  original bytes (default 64M, 64K..1G; a larger file gets its own block; OSREP/SREP
  run once per block). Much smaller for sets of similar files, little gain otherwise;
  reading one file decodes its block up to it, damage costs the block. One thread unless
  `-th` is given (large mixed data then takes longer to compress than without `--solid`). loly 0.7.0 and older refuse version 4. Without `--solid` containers
  are unchanged. Format: `docs/CONTAINER.md`.
- Entry selection (`a`; also `x` since 0.8.0): repeatable `--include=GLOB`/`--exclude=GLOB`; case-sensitive
  full normalized relative paths, `*` crosses `/`, `?` matches one UTF-8 char, other bytes
  literal; excludes win and prune whole subtrees, excluded entries are silent; includes
  keep ancestor dirs and matching dirs; a selection that removes everything yields a valid
  empty container; selection on an unfiltered raw file is exit 2.
- Path validation rejects absolute paths, `..`, backslash/colon separators, control/NUL
  chars, empty components, duplicate or case-colliding names, file/dir ancestor conflicts
  and overlapping/out-of-bounds stored ranges; malformed/truncated manifests and trailers
  fail cleanly with bounds checks. Extraction staging uses private temp dirs; nothing is
  published until every entry is decoded, inverse-filtered and checked against manifest
  size/SHA-256. Existing destinations require `-f` (regular-file replacement or directory
  merge with type/symlink preflight); output == input is refused.
- v3 extraction verifies content/hardlinks first, applies directory modes/mtimes
  deepest-first, falls back to verified hardlink content copy, creates only validated
  relative symlinks, and refuses merge-time symlink traversal; `x --no-metadata` /
  `--metadata=none` suppresses applying modes/times/owner/xattrs while still materializing
  entries. Unsafe/absolute symlink targets and special files are skipped on creation with
  warnings and rejected as malformed on crafted containers.
- Split parts must be regular non-symlink files of the same base; `.001` is the entry
  point, direct `.002`+ is rejected with a hint, gaps/duplicate/noncanonical names and
  symlinks are rejected. `--split` with `-o -` is exit 2; stdin+split to a regular base
  works; legacy `compat` commands do not read split sets.
- `loly list` shows entries and filter/metadata; `info` shows container summary/options;
  JSON exposes `container`, version, counts, sizes, hashes, filter/metadata and entries.
  `t` verifies every stream, filter inverse, metadata and size/SHA-256 without writing;
  dry-run, `--max-output`, `--threads`, encoder options and `--stats` are supported.
- Not stored: ACLs, special files, absolute/escaping symlinks, atime/ctime/birthtime,
  non-`user.*` xattrs; filters are one per container (no
  mixed filters per entry). `--clean-temps`
  covers stale container staging directories as well as temp files (Windows attributes/
  reparse points handled gracefully). Progress/cancellation covers `read+hash`, OSREP
  passes (`pass 1/3..3/3` for m6, `p/1` for v6), `unfilter osrep` + `sha256`; external
  SREP has no internal progress (codec stages carry `[osrep]`/`[srep]` tags by default);
  Ctrl+C/SIGINT/TERM/HUP is polled during read/hash and OSREP/v6 safe points.
