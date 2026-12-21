# Building

## Requirements

- **FreePascal 3.2.2** (`fpc`, `ppcx64`) and **GCC** (or Clang) with `make`.
- Python 3 only for the development tools, tests and reference decoders/encoders.
- Wine and the reference binaries are needed **only** for differential tests against the
  original oracle (`tools/oracle/oracle.sh`); the committed fixtures run without Wine.

No external libraries are linked: the binary uses only libc (FPC runtime) and C99.

## Build

```sh
make             # release -> build/loly
make debug       # debug build (FPC range/overflow/stack checks)
make clean       # remove build/ and stray compiler output
make check       # build + tests/cli/cli_smoke.sh (133 checks on main)
```

FPC units keep `-Cr -Co -Ct -Ci -Sa` (range, overflow, stack, I/O and assertion checks).
C sources compile with `-O3` release or `-O0 -g3` debug and strict warnings; the Makefile
auto-compiles every `src/c/*.c`, including the generated `lolz_tables.c`.

## Tests

```sh
tests/run_diff.sh -- tests/decoders/loly.sh        # 112 core fixtures (no Wine needed)
tests/run_diff.sh --all --filter big_ -- tests/decoders/loly.sh   # 17 large fixtures (transient corpus)
tests/encode/run_encode_diff.sh --quick            # 20 encode cases; needs Wine + reference binaries
python3 -I tools/ref/lolz_refdec.py in.lolz out.bin # reference decoder
python3 -I tools/ref/lolz_refenc.py in.bin out.lolz # reference encoder prototype
```

## Oracle setup (optional)

Place the extracted reference package at `/mnt/IA_LAB/agentes/loly/ref` (or point
`LOLY_REF` to it) and use `tools/oracle/oracle.sh pack|unpack|version`. Wine prefix defaults
to `/tmp/loly-wine` (`LOLY_WINE_PREFIX` overrides); calls are serialized with `flock`.
The reference binaries are never committed to the repo.

## Platforms

- Tested: Linux x86_64 (FPC 3.2.2, GCC 14, Ubuntu CI runner).
- CI: GitHub Actions builds release, runs `make check`, debug `selftest`, and the 112
  decoder fixtures on every push/PR.
- Source is portable FPC + C; Windows/macOS builds and release archives are planned for
  later versions.
