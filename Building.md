# Building

## Requirements

- **FreePascal 3.2.2** (`fpc`, `ppcx64`) and **GCC** (or Clang) with `make`.
- Python 3 only for the development tools, tests and reference decoders/encoders.
- Wine and the reference binaries are needed **only** for differential tests against the
  original oracle (`tools/oracle/oracle.sh`) and for optional Windows build smoke checks.
- Windows x64 cross build: `fpc -Twin64` RTL units plus `x86_64-w64-mingw32-gcc`.
- x86 (32-bit) decoder-only builds: local i386 toolchain prepared by
  `tools/toolchain/setup_i386.sh` (no sudo, no toolchain binaries committed); see
  `tools/toolchain/README.md` and [`docs/PLATFORMS.md`](https://github.com/YadeWira/loly/blob/main/docs/PLATFORMS.md).

No external libraries are linked: the binary uses only libc (FPC runtime) and C99 on
Linux; Windows binaries import only system DLLs.

## Build

```sh
make             # release -> build/loly (Linux x64 full: encode + decode)
make debug       # debug build (FPC range/overflow/stack checks)
make clean       # remove build/ and stray compiler output
make check       # build + tests/cli/cli_smoke.sh (137 checks on main)

make windows-x64           # -> build/windows-x64/loly.exe (Win64 full)
make linux-x64-decoder     # -> build/linux-x64-decoder/loly (Linux x64 decoder-only)
make windows-x64-decoder   # -> build/windows-x64-decoder/loly.exe (Win64 decoder-only)
make linux-x86             # -> build/linux-x86/loly (ELF32 decoder-only)
make windows-x86           # -> build/windows-x86/loly.exe (PE32 decoder-only)
```

Decoder-only targets compile `-DLOLY_DECODER_ONLY` / `-dLOLY_DECODER_ONLY`: capabilities 5
(decode + inspect), no encoder modules or threads, clean refusal of `a`/`bench`/`compat
pack`. Full-build behavior is unchanged when the define is absent. Every `src/c/*.c`
(except the decoder-only stub `loly_dec_only.c`) is compiled automatically into the full
build.

FPC units keep `-Cr -Co -Ct -Ci -Sa` (range, overflow, stack, I/O and assertion checks).
C sources compile with `-O3` release or `-O0 -g3` debug and strict warnings; the Makefile
auto-compiles every `src/c/*.c`, including the generated `lolz_tables.c`.

## Release staging

```sh
tools/release/make_release.sh            # build all targets and stage dist/
tools/release/make_release.sh --no-build # package existing build/ artifacts
```

Produces six plain binaries, `loly-<ver>-linux.tar.gz`, `loly-<ver>-windows.zip` (with
`README.md`, `NEWS`, `LICENSE`, `docs/CLI.md`, `docs/PLATFORMS.md`) and `SHA256SUMS`
under `dist/`.

## Tests

```sh
make check                                         # 137 CLI smoke checks
tests/cli/compat_smoke.sh                          # 277 native legacy compat checks
tests/run_diff.sh -- tests/decoders/loly.sh        # 112 core fixtures (no Wine needed)
tests/run_diff.sh -- tests/decoders/loly32.sh      # 112 core fixtures through Linux x86 decoder-only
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

- Tested: Linux x86_64 (FPC 3.2.2, GCC 14, Ubuntu CI runner), Windows x86_64 (cross-built
  and verified under Wine 10), Windows/Linux x86 and x64 decoder-only builds (Wine 10 and
  native).
- CI: GitHub Actions builds release, runs `make check`, `tests/cli/compat_smoke.sh`, debug
  `selftest`, the 112 decoder fixtures and the Linux x64 decoder-only build/selftest on
  every push/PR.
- Full matrix, toolchain script, OS-layer details, Wine verification results and known
  limitations: [`docs/PLATFORMS.md`](https://github.com/YadeWira/loly/blob/main/docs/PLATFORMS.md).
  macOS builds, a Windows host native build and the Windows CLS transfer worker/DLL remain
  future work.
