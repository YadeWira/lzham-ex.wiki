# LZHAM (lzham-ex)

**Lossless data compression codec with LZMA-like ratios and 1.5x-8x faster decompression.**

This is the maintained continuation of [LZHAM](https://github.com/richgel999/lzham_codec) by Richard
Geldreich. Upstream has had no commits since January 2022 and never published a release; this fork keeps the
codec building and tested on every current platform **without changing the bitstream or the C ABI**.

* Code: <https://github.com/YadeWira/lzham-ex>
* Latest release: [v1.1.0](https://github.com/YadeWira/lzham-ex/releases/tag/v1.1.0)
* License: public domain (see `LICENSE`)

## Support matrix

| OS | Architectures | Compilers | Verification |
|---|---|---|---|
| Linux | x86, x64, ARM64 | GCC, Clang | CI (ARM64 under QEMU) + local |
| Windows | x86, x64 (Windows 7 or newer) | MSVC 2019/2022, MinGW-w64 | CI + real Windows 7 SP1 / Windows 10 VMs |
| Windows XP SP3 | x86 | MinGW-w64 (32-bit) | `LZHAM_TARGET_WINDOWS_XP`, checked in CI and on an XP VM |
| macOS | arm64 | Apple Clang | CI |

32-bit ARM (ARMv7) and Intel macOS are not supported: an ARMv7 build still compiles but falls back to the
ANSI path (no multithreaded compression), and macOS is only tested on arm64.

## Compatibility guarantees

* `lzham_get_version()` returns `0x1010`, unchanged.
* The bitstream format is frozen: a stream written by any supported build is readable by all the others
  (x86, x64, ARMv7, ARM64) and by upstream LZHAM v1.x.
* Symbol names, public structs and calling conventions are unchanged: this fork only adds.

## Quick start

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Then consume it with `find_package(lzham)` and link `lzham::lzham` (shared) or `lzham::lzham_static`, or use
`-llzhamdll` / `pkg-config lzham`.

Continue with [[Building]], [[Platform support]], [[Migrating from upstream]] and [[Release notes 1.0.1]].
