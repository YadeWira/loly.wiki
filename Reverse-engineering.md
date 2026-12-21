# Reverse engineering

## Origin

**lolz** is a closed-source, universal compressor by **ProFrager** (Krinkels.org), published
in late 2017 and updated through December 2018. It became popular in game repacks because
it compressed structured data better than LZMA while decompressing quickly (~100 MB/s in
forum tests), and was integrated with FreeArc and Inno Setup/`unarc.dll`. The project
appears abandoned by its creator (not confirmed with certainty); only Windows binaries
remain. There is no source code, no official format
document, and the author stated that **each version is incompatible with the others**
(decoders only read streams written by their own packer version).

Public versions from the communities that preserved them:

`lolz` (2016-12) → `lolzi` (2017-03) → `lolzx` / test17g (2017-06) → `lolly` v19j
(2017-09) → `lollypop` v20d3 (2017-10) → `lollypop2` v21a7 (2018-01) → `magic`/`magicl`
v22b8o (2018-07) → **`magic2`/`magic2l` v22c4b (2018-12)**. `loly` targets **v22c4b**, the
last public build.

## Reference binaries (not redistributed)

| binary | role | sha256 |
|---|---|---|
| `pack/lolz_x64.exe` | compressor | `1a70827e…399c8d42` |
| `unpack/cls-lolz_x64.exe` | decoder (x64) | `d92f7c60…1f062ea29` |
| `unpack/cls-lolz_x86.exe` | decoder (x86) | `6ea07aa4…39c091a9` |
| `unpack/cls-lolz.dll` | 32-bit CLS bridge to the decoders | `87df573a…1154f061` |

The archives are Windows PE executables (statically linked C++/Intel runtime; PDB paths of
the author's project tree). `loly` never ships or requires them at runtime; they are used
as an **oracle** under Wine (and the Windows VMs) during development and verification.
`tools/oracle/oracle.sh` wraps pack/unpack calls.

## Artifacts and reports

All findings are in [`docs/re/`](https://github.com/YadeWira/loly/tree/main/docs/re):

| report | contents |
|---|---|
| `decoder-map.md` | entry/main, CLI, CLS transfer mode, 9-byte header parser, primitive addresses, static tables |
| `x86-and-cls.md` | x86 vs x64 comparison, CLS v0.10 bridge protocol, `CLS.ini` options, ldmf temp files |
| `stream-format.md` | empirical framing/header matrix, records, blocks, validation behavior |
| `encoder-options.md` | packer CLI parsing, config struct, header emission, detection controls, encoder outline |
| `entropy.md` | full adaptive rANS spec and primitives, model reset layouts, extracted tables |
| `lz-core.md` | token grammar, match classes, context tables, model buffers, C-ready pseudocode |
| `detect-models.md` | detection chunk/type/aux wire mapping, context dispatch, DXT/raw models, width hint |
| `ldmf-blocks.md` | exact mtt0/mtt1 framing, record order, ldmf blob/state machine/VM, encoder side |
| `encoder-core.md` | packer internals: matchfinder/parser, forward model events + backward rANS, detection, ldmf, threading |
| `refdec-notes.md` | corrections to the Wave 2 docs found while writing the reference decoder |
| `fuzz-notes.md` | differential/mutation fuzz and 88 feature probes; type-0x3e row bug and fix |
| `refenc-notes.md` | Python encoder prototype design, verification, ratios, C porting plan |

Whitepaper-style executable references:

- [`tools/ref/lolz_refdec.py`](https://github.com/YadeWira/loly/blob/main/tools/ref/lolz_refdec.py) — validated Python decoder (5262 lines); used to correct and confirm all specs.
- [`tools/ref/lolz_refenc.py`](https://github.com/YadeWira/loly/blob/main/tools/ref/lolz_refenc.py) — Python compressing encoder prototype (literals + greedy LZ, `cm=0`/`cm=1`, raw fallback).
- [`tools/tables/extract_tables.py`](https://github.com/YadeWira/loly/blob/main/tools/tables/extract_tables.py) — deterministic extraction of the 77 static tables (25,898 bytes) into `src/c/lolz_tables.*`.

## Notable findings

- The 8/9-byte stream prefix is **not a magic**: it is the packed settings block.
- The entropy coder is **rANS**, not the range coder of LZMA, despite the LZMA-like
  option names and structure (optimal parser, BT matchfinder, literals/rep0 contexts).
- Forward updates record 8-byte events; the original encoder emits coded streams
  **backwards** (rANS), which is why exact decoder symmetry is the key to writing valid streams.
- The original packer encodes `-dt0` type `0x3e` using context row `0x0f`, while the
  original decoder clamps it to row `0x24` and crashes. `loly` implements the packer's
  contract and decodes those streams (found by WP14 feature probes with `-pc3/-pc4`).
- The CLS bridge DLL is a generic `cls-uni` wrapper reused from earlier versions; only the
  worker EXEs are version-specific.
- Several author options are dead or ignored (`-rt`, `-lm`, `-fbb` was broken until v22c4),
  and `-dt0`, `-lm1..4`, `-rt1` streams crash/hang the original decoder.

## Policy

`loly` is **not** a 100 % clone. Fidelity is required for the format and for reading
original streams; the original defects are not reproduced. The encoder need not emit
byte-identical archives: valid, original-decoder-compatible streams with good ratio and
speed are the goal, and improvements over the original are welcome. See
[`docs/PROJECT.md`](https://github.com/YadeWira/loly/blob/main/docs/PROJECT.md) for the full
fidelity and CLI policies.
