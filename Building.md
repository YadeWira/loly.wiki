# Building

**macOS support is theoretical and untested**; releases do not wait for the macOS CI job.

## Requirements

- **FreePascal 3.2.4** (`tools/toolchain/setup_fpc.sh` installs it from the official downloads) and **GCC** (or Clang) with `make`.
- Python 3 only for the development tools, tests and reference decoders/encoders.
- Wine and the reference binaries are needed **only** for differential tests against the
  original oracle (`tools/oracle/oracle.sh`) and for optional Windows build smoke checks.
- Windows x64 cross build: `fpc -Twin64` RTL units plus `x86_64-w64-mingw32-gcc`.
- x86 (32-bit) decoder-only builds: 32-bit GCC support (the compiler units come from
  `setup_fpc.sh`; no sudo, no toolchain binaries committed).
- Static Linux builds: static libc/libgcc archives (`libc6-dev`; for `static-linux-x86`
  also `gcc-multilib`/`libc6-dev-i386`) and GNU `ld`.
- Reproducible-build checks need POSIX tools (`sha256sum`, `cmp`, `tar`, `gzip`, `zip`)
  and, for the default Linux+Windows x64 check, the Win64 toolchain. Default
  `SOURCE_DATE_EPOCH=1797811200` (`2026-12-21T00:00:00Z`).
- OSREP 0.0.23 (MIT) is vendored under `contrib/osrep/` (Pascal units + target helper
  objects); all full and decoder-only targets link it in-process, no external runtime
  library.

Details and platform matrix: [`docs/PLATFORMS.md`](https://github.com/YadeWira/loly/blob/main/docs/PLATFORMS.md).

## Build

```sh
make             # release -> build/loly (Linux x64 full: encode + decode)
make debug       # debug build (FPC range/overflow/stack checks)
make clean       # remove build/ and stray compiler output
make check       # build + cli_smoke + container_smoke + srep_smoke + api_smoke
make lib         # static C library -> build/lib-linux-x64/libloly.a (alias lib-linux-x64)
make lib-linux-x64-decoder  # decoder+inspect subset -> build/lib-linux-x64-decoder/libloly.a
make examples    # C/Pascal API demos -> build/examples/loly_c_api_demo

make windows-x64           # -> build/windows-x64/loly.exe (Win64 full)
make linux-x64-decoder     # -> build/linux-x64-decoder/loly (Linux x64 decoder-only)
make windows-x64-decoder   # -> build/windows-x64-decoder/loly.exe (Win64 decoder-only)
make linux-x86             # -> build/linux-x86/loly (ELF32 decoder-only)
make windows-x86           # -> build/windows-x86/loly.exe (PE32 decoder-only)

make static-linux-x64          # -> build/static-linux-x64/loly (static ELF64)
make static-linux-x64-decoder  # -> build/static-linux-x64-decoder/loly (static ELF64)
make static-linux-x86          # -> build/static-linux-x86/loly (static ELF32)
make check_static              # file/ldd/selftest on static x64 binaries
make check_repro               # two-path Linux+Win64 reproducible check
```

Decoder-only targets compile `-DLOLY_DECODER_ONLY` / `-dLOLY_DECODER_ONLY`: capabilities 5
(decode + inspect), no encoder modules or threads, clean refusal of `a`/`bench`/`compat
pack`; they still include embedded OSREP v7/v6 decode, v1/v2/v3 container extraction and
split-volume reading. Full-build behavior is unchanged when the define is absent. Every
`src/c/*.c` (except the decoder-only stub `loly_dec_only.c`) is compiled automatically into
the full build.

FPC units keep `-Cr -Co -Ct -Ci -Sa` (range, overflow, stack, I/O and assertion checks).
C sources compile with `-O3` release or `-O0 -g3` debug and strict warnings; the Makefile
auto-compiles every `src/c/*.c`, including generated `lolz_tables.c`. Release builds use
deterministic C flags (`-ffile-prefix-map`, `-fdebug-prefix-map`, `-fno-ident`), FPC `-Xs`
and zero PE timestamps.

## Release staging

```sh
tools/release/make_release.sh            # build all targets and stage dist/
tools/release/make_release.sh --no-build # package existing build/ artifacts
tools/release/check_repro.sh --all --release  # reproducibility check (9 target pairs + packaging)
```

Produces six plain binaries, `loly-<ver>-linux.tar.gz`, `loly-<ver>-windows.zip` (with
`README.md`, `NEWS`, `LICENSE`, `docs/CLI.md`, `docs/CONTAINER.md`, `docs/SREP.md`,
`docs/PLATFORMS.md`, `licenses/OSREP-*`) and deterministic `SHA256SUMS` under `dist/`
(`SOURCE_DATE_EPOCH` timestamps, sorted tar, `gzip -n`, `zip -X -D`).

## Tests

```sh
make check                                         # 503 CLI + 828 container + 521 srep + 19 API checks (merged 0.4.0; counts depend on Wine/decoder-only presence)
LOLY_TEST_SREP=/path/to/srep tests/cli/srep_smoke.sh # also real SREP (541 checks with 3.96)
LOLY_TEST_SREP_LIB=/path/libsrep.so tests/cli/srep_smoke.sh  # optional library branch (+16)
tests/cli/compat_smoke.sh                          # 277 native legacy compat checks
tests/run_diff.sh -- tests/decoders/loly.sh        # 112 core fixtures (no Wine needed)
tests/run_diff.sh -- tests/decoders/loly32.sh      # 112 through Linux x86 decoder-only
tests/run_diff.sh --all --filter big_ -- tests/decoders/loly.sh   # 17 large fixtures (transient corpus)
tests/encode/run_encode_diff.sh --quick            # 20 encode cases; needs Wine + reference binaries
python3 -I tools/ref/lolz_refdec.py in.lolz out.bin # reference decoder
python3 -I tools/ref/lolz_refenc.py in.bin out.lolz # reference encoder prototype
./build/loly selftest                              # 92 checks
```

Container smoke counts: 828 on merged main with Linux+Wine+decoder-only (~800 Linux-only
when Windows/Wine checks are skipped); srep smoke: 521 with decoder-only binary present,
516 without (500 base) when real external SREP is not configured.

## Oracle setup (optional)

Place the extracted reference package at `/mnt/IA_LAB/agentes/loly/ref` (or point
`LOLY_REF` to it) and use `tools/oracle/oracle.sh pack|unpack|version`. Wine prefix defaults
to `/tmp/loly-wine` (`LOLY_WINE_PREFIX` overrides); calls are serialized with `flock`.
The reference binaries are never committed to the repo.

## Platforms

- Tested: Linux x86_64 (FPC 3.2.2, GCC 14, Ubuntu CI runner), Windows x86_64 (cross-built
  and verified under Wine 10), Windows/Linux x86 and x64 decoder-only builds (Wine 10 and
  native), and the three static Linux targets (`static-linux-x64`, `-decoder`,
  `static-linux-x86`).
- CI (`.github/workflows/ci.yml`): 5 jobs on every push/PR — `linux-x64` (release `make`,
  `make check`, compat, debug selftest, 112 decoder fixtures, decoder-only selftest, static
  + `check_static`), `windows-x64` (build + PE timestamp/DLL whitelist + optional Wine
  selftest), `linux-windows-x86-decoder` (i386 toolchain, Linux/Win32 builds + Wine
  selftest), `repro-static` (`make check_repro` + `make check_static`), `macos` (Homebrew
  FPC/GCC + host `selftest`; CI passed on main `7d1fef3` with pure-Pascal OSREP fallback).
- 0.4.0 verification: six normal targets + three static Linux targets built; Wine 10
  selftests **91/91** on all three Windows binaries and v3 `basic`/`full` + split-container
  roundtrips; `make check_repro` / `check_repro.sh --all --release` PASS on all 9 target
  pairs and packaging. Real SREP 3.95 Windows (Wine) and 3.96 Linux verified separately
  (WP43); real `libsrep.so`/`srep.dll` runtime remains unverified.
- Full matrix, toolchain script, OS-layer details, historical verification sections and
  known limitations: [`docs/PLATFORMS.md`](https://github.com/YadeWira/loly/blob/main/docs/PLATFORMS.md).
  Windows is verified under Wine 10 on Linux and, since 0.5.1, by manual runs on real
  Windows 10, 7 and (x86 decoder) XP VMs; macOS CI passed
  on main `7d1fef3` (Homebrew FPC/GCC, pure-Pascal OSREP fallback; Darwin metadata stores
  mtime seconds only); the Windows CLS transfer worker/DLL remains future work. Static glibc emits
  the known `cthreads` `dlopen`/NSS warning; optional shared-library SREP loading is not
  guaranteed in static binaries.
