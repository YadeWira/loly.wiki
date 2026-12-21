# Testing

Everything can be reproduced without the reference binaries except the oracle-based
checks (Wine + the original package).

## Decoder differential corpus

`tests/decoders/loly.sh` wraps `build/loly x -q -f -o OUT IN` so the generic harness can
invoke it like a two-argument decoder:

```sh
tests/run_diff.sh -- tests/decoders/loly.sh              # 112 committed core fixtures (~2 s)
tests/run_diff.sh -- tests/decoders/loly32.sh            # same 112 through Linux x86 decoder-only
tests/run_diff.sh --quick -- tests/decoders/loly.sh      # 26 fixtures
tests/run_diff.sh --all --filter big_ -- tests/decoders/loly.sh   # 17 transient large fixtures
tests/run_diff.sh -- tests/decoders/loly.sh --list       # list fixtures
```

Fixtures under `tests/fixtures/` carry a manifest (`manifest.json`/`.tsv`) with input and
stream hashes, pack options, source, feature tags and expectation:

- `exact`: decoder must reproduce the expected bytes;
- `fail`: malformed stream, decoder must exit cleanly nonzero (no timeout/signal);
- `safe`: clean failure or exact output (used for `-lm1..4`/`-rt1`, which crash/hang the
  original decoder).

The same harness runs the Python reference decoder:
`tests/run_diff.sh -- python3 -I tools/ref/lolz_refdec.py`.

**Coverage**: sizes 0/1/2/15/16/63/64/100/4K/16K/64K/2M+/6M/16M+/21M; zeros/repeat/text/
random/structured/PE/ELF/mixed/raw 8-16-24-32/DXT1/DXT3/DXT5; options `-mt*`, `-mtt0/1`,
`-mtb`, `-ldmf0/1` with `-ldl/-lde/-ldc`, `-dt0/1`, `-cm0/1`, `-dmXY`, `-gmXY`, `-lm`, `-pc`,
`-rt`, parser options; 6 tolerated-edge fixtures; 42 malformed fixtures.

`tests/gen_corpus.py` regenerates fixtures/inputs deterministically with the oracle;
`tests/oracle_ref.sh` verifies the original packer/decoder on the corpus
(`--quick`, `--large`).

## Encoder harness

```sh
tests/encode/run_encode_diff.sh --quick          # 20 cases, all three decoders
tests/encode/run_encode_diff.sh                  # full corpus (71 cases)
tests/encode/run_encode_diff.sh --no-oracle --quick
```

Encodes each input with `build/loly a -q -f -o <out> <in>` (or a custom template), decodes
the result with the original oracle, `loly x` and `lolz_refdec.py`, compares byte-exact and
reports stream size/ratio/overhead/timings in a JSON report. `WARN` marks cases where only
the original decoder fails (e.g. `-dt0` type `0x3e`, known original defect).
See `docs/encode-testing.md`.

Results on v0.2.0: **20/20** quick PASS with all three decoders (1.66 MB → 1.18 MB,
ratio 0.7090) and **71/71** full corpus (8.51 MB → 1.58 MB, ratio 0.1855; 0.1854 with
`--ldmf=off`). `--threads 4` quick: 20/20, ratio 0.7183 (mtt0 per-stream model reset);
full `--threads 4` 71/71 ratio 0.1957. The encoder differential fuzz tool
`tests/extra/encode_fuzz.py` passed 167/167 cases (24/24 original oracle, deterministic
167/167, no leaks/crashes); see `docs/re/encode-fuzz-notes.md`. Native compat smoke:
`tests/cli/compat_smoke.sh` 277/277; `make check` 137/137; decoder 112/112 on Linux x64 full, Linux x86 decoder-only and Linux x64 decoder-only; Windows x64/decoder-only verified under Wine 10 (full Win64 112/112, decoder-only x86/x64 112/112 each).

Benchmarks and legacy compatibility checks:

```sh
python3 -I tools/bench/compare_lolz.py --corpus fixtures --levels 1,3,5 --no-oracle
tests/cli/compat_smoke.sh                  # 277 checks (native FPC compat + aliases)
python3 -I tools/compat/test_compat.py     # 109 checks (Python prototype + CLS mock)
```

See [[Benchmarks]], [[Compatibility]] and [[Building]]; release artifacts and platform verification are in `docs/PLATFORMS.md`.

## Fuzz and robustness tools

- `tests/extra/fuzz_diff.py` — random valid input/option differential fuzz (pack via
  oracle, compare candidate decoder; supports `--decoder-cmd`).
- `tests/extra/run_mutation_fuzz.py` — structured mutations; checks clean failures, no
  timeouts/signals/tracebacks/partial or unbounded output.
- `tests/extra/feature_probes.py` — 88 deterministic feature-gap probes (block boundaries,
  mtt0/mtt1 cases, ldmf thresholds, `dtw`, DXT3/DXT5/DXT1 selectors, `gmXY`, `pc`, etc.).
- `tests/extra/encode_fuzz.py` — encoder differential/robustness fuzz (random inputs and
  option combinations, `loly`/refdec/oracle roundtrips, determinism, temp cleanup, CLI).

Results and repros are logged in `docs/re/fuzz-notes.md`. The `-dt0 -pc3/-pc4` row bug and
the DXT5 `dmY=4` cost bug were both found by these tools and fixed.

## Python references

- `tools/ref/lolz_refdec.py in.lolz out.bin` — validated against 112 core + 17 large +
  23 WP3 samples + 44 DXT + 24 raw `gm` cases.
- `tools/ref/lolz_refenc.py in.bin out.lolz [--cm 0|1] [--no-lz] [--dict F] ...` — 28/28
  refdec and 30/30 original decoder exactness in validation runs.
- `tools/ref/lolz_refenc_models.py in.bin out.lolz --type 1..7,12..15 --aux N ...` —
  special-model encoder prototype: 109/109 refdec and 33/33 original-oracle cases exact.
- `tools/ref/lolz_refenc_opt.py` — optimal/lazy parser prototype (price model, `--parser-paths`,
  `--oh/--os`, `--fba/--fbb`): 28/28 fixtures + 40/40 bench + 19/19 oracle exact.
- `tools/ref/lolz_refenc_ldmf.py` — ldmf encoder prototype: 12/12 streams on refdec and
  original oracle (24/24); 21 MiB repeat 1,054,104 B vs original 1,054,527 B.

## CLI and tables

```sh
make check                                  # 137 CLI smoke checks
python3 -I tools/tables/verify.py           # regenerate tables and validate checksums/compile
./build/loly selftest                       # 42 checks
```
