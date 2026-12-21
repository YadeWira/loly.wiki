# Compatibility

loly speaks the **lolz v22c4b stream format**. This page covers drop-in compatibility
with the original command lines and FreeArc/unarc/Inno Setup tooling.

## Stream interoperability

- Original v22c4b streams decode byte-exact in loly (`loly x`/`t`, `tools/ref/lolz_refdec.py`).
- loly-encoded streams are accepted by the original decoder on all checked cases (20/20
  quick oracle suite, 28/28 benchmark streams, targeted DXT/raw/multi-block/ldmf cases).
- Other lolz versions are **not** supported (the format changed between versions); their
  streams are rejected cleanly.

## Legacy CLI prototype

`tools/compat/` (Wave 9, prototype; see [`docs/compat.md`](https://github.com/YadeWira/loly/blob/main/docs/compat.md)):

- `legacy_cli.py` maps original packer tokens (`-d16m`, `-mt4`, `-mtt0`, `-mtb32m`,
  `-tt4`, `-oh/-os`, `-fba/-fbb`, `-ldmf/-ldl/-ldc/-lde`, `-dt*`, …) and decoder positional
  calls (`cls-lolz_x64.exe IN OUT`) to `build/loly a`/`x`; enforces atomic writes,
  overwrite safety and path handling. Tolerates legacy/unknown tokens; model pins
  without modern switches are accepted/ignored.
- Wrapper names `lolz_x64.exe`, `cls-lolz_x64.exe`, `cls-lolz_x86.exe`, `loly-compat`
  are provided in `tools/compat/`.
- Parses `<exe dir>/CLS.ini` (section `lolz`, keys `Bufsize`, `transfer_*`,
  `MaxThreadsUsage`, `MaxMemoryUsage`, `ldmfTempPath/MaxMemoryUsage/DeleteTmp`) and
  expands `arc.ini` `[External compressor:lolz]` `packcmd`/`unpackcmd`.
- **Verified**: 109/109 checks (`python3 -I tools/compat/test_compat.py`): option profiles
  over fixtures decode exact with `loly x` and compat unpack; compat-packed streams decode
  exact in the original oracle; original-packed streams (ldmf/mtt0/mtt1/mt2) decode
  through compat unpack; simulated FreeArc `arc.ini` commands.
- Current limits: Python prototype spawning `build/loly` (not a native Windows drop-in);
  `--threads` remains single-worker; native FPC integration is next.

## CLS transfer mode

The original `cls-lolz.dll` (32-bit CLS v0.10 bridge) launches
`cls-lolz_x64.exe d|e - - -idx=NN` and exchanges data through session-local named events
and mappings (`IOEvent_`, `IOCompleteEvent_`, `IO_MapFile_`,
`Global\Read_MapFile_`, `Global\Write_MapFile_`) using a 3-command handshake
(read request / output offer / finish) and 4-slot ring buffers. The full protocol is in
`docs/re/x86-and-cls.md` and `docs/compat.md`.

`tools/compat/cls_protocol_mock.py` simulates that protocol on Linux against a real
`loly x` worker (51 checks pass: handshake, chunking, ring, callbacks, suffix probing,
error path, op dispatch). A real Windows drop-in needs an FPC/C worker executable and
optionally a 32-bit `cls-lolz.dll` exporting `ClsMain`; named objects/WoW64/unarc/Inno
remain untested on Windows until that implementation and VM runs.

## Arc.ini example

```ini
[External compressor:lolz]
header    = 0
packcmd   = loly-compat pack {options} $$arcdatafile$$.tmp $$arcpackedfile$$.tmp
unpackcmd = loly-compat unpack $$arcpackedfile$$.tmp $$arcdatafile$$.tmp
```

(Original `packcmd = lolz_x64.exe {options} in out` uses FreeArc as the option owner;
FreeArc's `-m=lolz:mtt0:mt3:d64m` syntax is expanded by `arc.exe`, not the packer.)
