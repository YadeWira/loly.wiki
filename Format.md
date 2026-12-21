# Format

lolz v22c4b produces a **raw compressed stream** (not an archive). FreeArc and installers
wrap it as an external compressor with `header = 0`; the stream itself carries no file
names, CRC or metadata. Only the **v22c4b** format is implemented; the original versions
are mutually incompatible (see [[Reverse engineering|Reverse-engineering]]).

The reference specification lives in the repo, not on this wiki:

- [`docs/re/stream-format.md`](https://github.com/YadeWira/loly/blob/main/docs/re/stream-format.md) — framing, settings header, records
- [`docs/re/entropy.md`](https://github.com/YadeWira/loly/blob/main/docs/re/entropy.md) — rANS coder and models
- [`docs/re/lz-core.md`](https://github.com/YadeWira/loly/blob/main/docs/re/lz-core.md) — LZ token grammar
- [`docs/re/detect-models.md`](https://github.com/YadeWira/loly/blob/main/docs/re/detect-models.md) — detection and special models
- [`docs/re/ldmf-blocks.md`](https://github.com/YadeWira/loly/blob/main/docs/re/ldmf-blocks.md) — ldmf and block/thread framing
- [`docs/re/encoder-options.md`](https://github.com/YadeWira/loly/blob/main/docs/re/encoder-options.md) and [`encoder-core.md`](https://github.com/YadeWira/loly/blob/main/docs/re/encoder-core.md) — packer side
- [`docs/re/refdec-notes.md`](https://github.com/YadeWira/loly/blob/main/docs/re/refdec-notes.md) and [`fuzz-notes.md`](https://github.com/YadeWira/loly/blob/main/docs/re/fuzz-notes.md) — corrections found during implementation

## Stream layout

1. **9-byte settings block** (packed bitfields, no fixed magic): model parameters
   (`bm`, `bc`, `bll`, `blr`, `blo`, `pc`, `dmX`, `dmY`, `cm`), `mtt` mode, dictionary size
   in 16 MiB units, thread count, block-size code, `ldmf` flag, raw-graphics mode `gm`.
   The familiar `44 48 28 6e 1f 20 00 00 01` is just the default settings packed.
2. **Per-stream headers** (`mtt0`) or one inline block header (`mtt1`):
   - `mtt0`: for each of `mt` threads, optional `[u32 N][N-byte ldmf blob]` (when `ldmf=1`),
     then `u16` buffer-size code `A` and `[u32 V][V-byte chunk-header stream H]`.
   - `mtt1`: `u16` global `A`, then self-contained blocks written inline as
     `[u32 V][V-byte H][u32 L][L-byte data]`.
3. **Data records** `[u32 L][L bytes]` in round-major / thread-minor order, terminated by a
   single `u32 0`; trailing bytes are ignored. There is no checksum.
4. **Chunk headers** (in the `H` rANS stream): adaptive 16-symbol type + size values.
   Type `0x3F` is a raw-copy chunk (payload copied verbatim); type `0x3E` is the `-dt0`
   pseudo-type; types 1..4 are raw 8/16/24/32-bit pixel chunks, 5..7 DXT1/3/5, 12..15
   o1 position-modelled contexts. The decoded type selects a context row and a model state
   0..8 (DXT colour/alpha, raw pixel predictors); states 9–13 are dead in v22c4b.
5. **Chunk payloads**: an initial 32-bit rANS state followed by the byte stream. The
   entropy coder is an **adaptive byte-renormalised rANS** (threshold `0x800000`, 32-bit
   wrapping state; 14/15/16-bit binary models and cumulative threshold models for
   7/8/9/16/32 symbols, updated toward static target priors).
6. **LZ grammar** inside type-0 chunks: each token starts with a position-masked context and
   a ternary decision (literal / match / special data symbol); 16 match classes cover short
   rep, len-2 with short distances, len-3/4 with 16-slot distances, len ≥ 5 general
   distances, and rep classes with a 22-entry move-to-front cache. `cm=1` adds context
   mixing on literals/matcher/top class; `cm=0` uses single models.
7. **`ldmf`** (long-distance match finder, v22c4+): per-thread rANS-coded blob describing
   long-distance matches outside the dictionary; a history/virtual-memory state machine
   emits copy commands at the start of chunks (`-ldl`, `-lde`, `-ldc` affect it). It is
   forced off in `mtt1`.

Empty input encodes to an empty stream of 0 bytes with the original packer under default
options (it actually crashes); with `-ldmf0` the original writes 23 bytes. loly writes a
valid 23-byte stream. In the `mtt1` format loly's raw encoder writes 15+ bytes as well.
