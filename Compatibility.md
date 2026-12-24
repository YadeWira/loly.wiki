# Compatibility

loly speaks the **lolz v22c4b stream format**. This page covers drop-in compatibility
with the original command lines and FreeArc/unarc/Inno Setup tooling.

## Stream interoperability

> **Important (0.5.0): upgrading from 0.1.0 - 0.4.0.** Those versions could **not** decode
> many original lolz streams, despite the earlier "100 %" claim (inputs over 16 MiB with a
> dictionary above 16 MiB, including the original's default `-d64m`; DXT5 under the default
> `-dm34`; some raw24/DXT5 tail bytes; `-dtf1` float chunks). Their encoder could also write
> streams the original decoder rejects or decodes wrongly (dictionary above 16 MiB on a
> stream longer than 16 MiB, ldmf pieces over 32 KiB, raw chunk over an ldmf source,
> `--lmode=1` with block larger than dictionary). **Verify such files and recompress from the
> originals.** In rare cases, streams made by older loly from data larger than the dictionary
> decode differently (or are rejected) in 0.5.0; raw streams have no checksum.
> See [[Compatibility]] and [[FAQ]].

- Original v22c4b streams, regardless of file extension: 0.5.0 decoded byte-exact all 50
  test streams (100 KB - 70 MB) that the original unpacker decodes, on Linux x64, linux-x86
  and windows-x64 decoder builds, and 7 `-dt0` streams it rejects. The Python reference
  decoder `tools/ref/lolz_refdec.py` was not part of the 0.5.0 verification.
- Not decodable: `-lm` and `rt=2` streams (`rt=1`/ROLZ is decoded since 0.7.0, not in 0.6.0 or older), and `-gm01/11/21` streams of 24-bit raw content that
  the original unpacker also crashes on.
- loly 0.5.0 streams: 130/130 encode jobs and 268 L4/L5 corpus streams were unpacked
  byte-exact by the original decoder. This output compatibility is **best-effort** within
  v22c4b, not promised forever; loly's own default extension is `.lly` (`.loly` alias)
  while `.lolz` inputs remain supported permanently (Wira, 2026-12-21).
- **Containers/filters (`.llyc`, 0.3.0; v3 metadata and split volumes in 0.4.0)** are
  loly's own container/layer; original lolz reads only the raw v22c4b streams inside, not
  `.llyc` containers. Filters (`osrep`/`srep`) live only in container entries; raw
  `.lly`/`.loly`/`.lolz` streams stay pure v22c4b. Embedded OSREP 0.0.23 is vendored MIT
  (`contrib/osrep/`; v7/`-m6` and v6 `m0..m5`/`mx`); SREP is proprietary, not bundled, and
  decoding a SREP-filtered container needs the external SREP executable or shared library
  driver (`libsrep.so`/`srep.dll`; real `libsrep` runtime unverified). Split volumes are
  contiguous `.001`... parts whose concatenation is byte-identical to the unsplit raw
  stream or container.
- Other lolz versions are **not** supported (the format changed between versions); their
  streams are rejected cleanly. Only v22c4b is in scope; older versions are not planned.

## Legacy compatibility (native FPC)

The legacy layer is built into the FPC binary (`src/fpc/loly_compat.pas`) and dispatches
before the modern parser; `docs/compat.md` has the full requirement matrix and mapping
tables.

- **Entry points**: `loly compat pack|unpack ...`, and argv[0] basename dispatch via raw
  `System.argv[0]`: symlinks/copies named `lolz_x64.exe`, `cls-lolz_x64.exe`,
  `cls-lolz_x86.exe`, `loly-compat` behave like legacy wrappers (and find `CLS.ini` next
  to the alias). Wrapper scripts remain in `tools/compat/` as reference.
- **Packer grammar**: separate legacy tokens mapped to C encoder options with original
  clamps/quirks (`-d16m`, `-mt4/-mt0/-mt17`, `-mtt`, `-mtb32m`, `-tt4`, `-oh/-os`,
  `-fba/-fbb`, `-ldmf/-ldl/-lde/-ldc`, `-dt*`, model pins tolerated, `-m=` ignored,
  colon truncation); calls `loly_encode` directly. `-mt` now maps to real multithreading
  (`--threads`; `loly compat` keeps its default of 1), `-ldmf*` to the C ldmf encoder.
- **Decoder**: positional `IN OUT` maps to `loly_decode` (default overwrite, atomic temp,
  output==input refused, `--max-output=0` default). Reads `<exe dir>/CLS.ini` (section
  derived `cls-<method>`/`--section`, keys `Bufsize`, `transfer_*`, `MaxThreadsUsage`,
  `MaxMemoryUsage`, `ldmfTempPath/MaxMemoryUsage/DeleteTmp`, `-Key=val` overrides) and
  `arc.ini` `[External compressor:lolz]` `packcmd`/`unpackcmd` expansion helpers.
- **Verified**: `tests/cli/compat_smoke.sh` **277/277** checks (mapping, fixtures, paths
  with spaces/`--`, overwrite, CLS.ini discovery/floors/caps/overrides, symlink aliases,
  simulated FreeArc invocation, optional Wine oracle); native `--print-json` matches the
  Python prototype field-for-field on 47 cases; `tools/compat/test_compat.py` 109/109 and
  CLS mock 51 checks remain as reference. 0.4.0 merged-main suites: CLI smoke 503,
  container 828 (Linux+Wine+decoder-only; ~800 Linux-only), srep 521 (516 without
  decoder-only; real SREP skipped in merge suite; 541 with real SREP 3.96), API 19,
  decoder 112/112, selftest 91; Wine 10 selftests 91/91 and v3/split roundtrips; real SREP
  3.95 Windows (Wine) verified separately in WP43.
- **Limits**: legacy `compat` commands do not read split volumes or v3 metadata (they
  remain raw-stream/compat oriented); x86 decoder-only builds are decode-only; Windows
  builds exist (x64 full and x86/x64 decoder-only), verified under Wine 10 and, since 0.5.1, on real
  Windows 10 and 7 VMs (x86 decoder also on XP; 0.5.0 and earlier x86 decoders do not load
  there); the Windows CLS transfer worker/DLL remains future work; model pins without
  C options (`-pc/-cm/-dm/-gm/...`) are accepted/ignored; CLS runtime-only keys are
  parsed/reported but not mapped in file mode; stream bytes can differ from the original
  (format compatibility is verified).

## CLS transfer mode

The original `cls-lolz.dll` (32-bit CLS v0.10 bridge) launches
`cls-lolz_x64.exe d|e - - -idx=NN` and exchanges data through session-local named events
and mappings (`IOEvent_`, `IOCompleteEvent_`, `IO_MapFile_`,
`Global\Read_MapFile_`, `Global\Write_MapFile_`) using a 3-command handshake
(read request / output offer / finish) and 4-slot ring buffers. The full protocol is in
`docs/re/x86-and-cls.md` and `docs/compat.md`.

`tools/compat/cls_protocol_mock.py` simulates that protocol on Linux against a real
`loly x` worker (51 checks pass: handshake, chunking, ring, callbacks, suffix probing,
error path, op dispatch). The native FPC compat layer detects CLS-transfer invocations
(`d|e - - -idx=NN`) and rejects them cleanly on Linux with diagnostics (`--print-command`/
JSON; Windows builds behave the same), pending a Windows worker executable and optional
32-bit `cls-lolz.dll` exporting
`ClsMain`; named objects/WoW64/unarc/Inno remain untested on Windows until then.

## Arc.ini example

```ini
[External compressor:lolz]
header    = 0
packcmd   = loly-compat pack {options} $$arcdatafile$$.tmp $$arcpackedfile$$.tmp
unpackcmd = loly-compat unpack $$arcpackedfile$$.tmp $$arcdatafile$$.tmp
```

(Original `packcmd = lolz_x64.exe {options} in out` uses FreeArc as the option owner;
FreeArc's `-m=lolz:mtt0:mt3:d64m` syntax is expanded by `arc.exe`, not the packer.)
