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

## Format description

The format is described in [`docs/FORMAT.md`](https://github.com/YadeWira/loly/blob/main/docs/FORMAT.md). The working reports, the
Python prototypes and the table extractor used during development are no longer published
in the repository. The generated static tables remain in `src/c/lolz_tables.*`.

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
