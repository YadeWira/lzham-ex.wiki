# Installing

lzham-ex is distributed as source. Each release attaches a reproducible tarball (`git archive` of the
tag) and a `SHA256SUMS` file; there are no official prebuilt binaries. The tarball is the full source
tree, with no generated files. Build it with CMake 3.15 or newer (see [Building](Building)).

## Platforms

| OS | Architectures | Compiler |
|---|---|---|
| Linux | x86, x64, ARM64 | GCC, Clang |
| Windows | x86, x64 (Windows 7 or newer) | MSVC 2019/2022, MinGW-w64 |
| Windows XP SP3 | x86 | MinGW-w64 with `-DLZHAM_TARGET_WINDOWS_XP=ON` |
| macOS | arm64 | Apple Clang |

Windows on ARM64, Android, iOS, 32-bit ARM (ARMv7), Intel macOS and big-endian targets are not supported;
see [Platforms](Platforms).

## From a release tarball

The current release is [v1.1.1](https://github.com/YadeWira/lzham-ex/releases/tag/v1.1.1). The attached
`SHA256SUMS` covers the tarball:

```sh
curl -LO https://github.com/YadeWira/lzham-ex/releases/download/v1.1.1/lzham-ex-1.1.1.tar.gz
curl -LO https://github.com/YadeWira/lzham-ex/releases/download/v1.1.1/SHA256SUMS
sha256sum -c SHA256SUMS
tar xzf lzham-ex-1.1.1.tar.gz
cd lzham-ex-1.1.1
```

## Build and install

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
cmake --install build --prefix /usr/local
```

On Windows with MSVC:

```bat
cmake -S . -B build -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

Use `-A Win32` for the x86 build. MinGW-w64 works through a toolchain file; the DLLs and tools link the
static libgcc/libstdc++ runtime and need no extra DLLs next to them.

## Consuming the installed library

* CMake: `find_package(lzham 1.0 REQUIRED)` and link `lzham::lzham` (shared) or `lzham::lzham_static`.
* pkg-config: `pkg-config --cflags --libs lzham`.
* Manual: include `lzham.h` and link `-llzhamdll` (or the static `-llzhamlib`).

A project linking `lzham::lzham_static` must enable the CXX language in `project()` even if its own code is
C, because the static library contains C++ code.

## First run

Build the test tools with `LZHAM_BUILD_TESTS=ON` (the default) and run a roundtrip:

```sh
./build/bin/Release/lzhamtest c file file.lz
./build/bin/Release/lzhamtest d file.lz restored
cmp file restored
```

`lzhamtest` writes its own 13-byte `LZH0` container; `lzham_compress` writes a bare stream. Running
`lzhamtest` with no arguments prints the usage and runs its built-in memory-to-memory self-test. See
[Using lzham](Using-lzham) for the difference.

The unified `lzham` front-end (with `selftest`, `info` and the other common commands) is planned for the
next release; until then use `lzhamtest`.

## macOS quarantine

Source tarballs are not quarantined. If you distribute a built binary or dylib and macOS refuses to run it,
clear the quarantine attribute on that file:

```sh
xattr -d com.apple.quarantine ./lzhamtest
```

See [Building](Building) for cross-compilation, the CMake package and every build option.
