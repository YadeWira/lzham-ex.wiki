# Building

The supported build system is CMake (3.15 or newer) on every platform. The old Visual Studio 2010 solution
is still in the repository but is not maintained.

## What gets built

| Artifact | Linux / macOS | Windows |
|---|---|---|
| Shared library | `liblzhamdll.so` / `liblzhamdll.dylib` (SONAME 1) | `lzham_x86.dll`, `lzham_x64.dll` |
| Static library | `liblzhamlib.a` | `lzhamlib_x86.lib`, `lzhamlib_x64.lib` |
| Tools | `lzhamtest`, `lzham_roundtrip_test`, `lzham_output_limit_test` | same, `.exe` |

The import library and Debug variants keep the historical names (`lzham_x64.lib`, `lzham_x64D.dll`, ...).

## Requirements

* CMake 3.15 or newer.
* A C++98/C++03 compiler: GCC, Clang or MSVC (2019/2022).
* **`-fno-strict-aliasing` is mandatory with GCC and Clang.** The codec type-puns in several places. The CMake
  build adds the flag for you; if you compile the sources in-tree instead (the way zpaq-std vendors its LZHAM
  block decoder), you must pass it yourself. MSVC does not need it.

## Native builds

```sh
# Linux and macOS
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build --output-on-failure
```

```bat
:: Windows, MSVC (Visual Studio 2019 or 2022)
cmake -S . -B build -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
:: use -A Win32 for the x86 build
```

MinGW-w64 works through a toolchain file; the DLLs and tools are linked against the static libgcc/libstdc++
runtime, so they need no extra DLLs next to them.

## Cross-compiling and 32-bit builds

```sh
# 32-bit x86 on a 64-bit host
cmake -S . -B build-x86 -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_FLAGS=-m32 -DCMAKE_CXX_FLAGS=-m32

# ARM64 with the Debian/Ubuntu cross toolchain, tests run under QEMU
cmake -S . -B build-arm64 -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
      -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
      -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
      -DCMAKE_CROSSCOMPILING_EMULATOR="qemu-aarch64;-L;/usr/aarch64-linux-gnu"
```

ARMv7 is the same with `arm-linux-gnueabihf-*` and `qemu-arm`.
The `BUILD_X64` option of the old build system is gone and ignored with a deprecation message.

## macOS notes

```sh
# Universal binary
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_OSX_ARCHITECTURES="x86_64;arm64" \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0
```

`CMAKE_OSX_DEPLOYMENT_TARGET` must be 11.0 or newer for arm64 slices; x86_64 alone works back to 10.13.

## Options

| Option | Default | Meaning |
|---|---|---|
| `LZHAM_BUILD_SHARED` | ON | Build the shared library |
| `LZHAM_BUILD_STATIC` | ON | Build the static library |
| `LZHAM_BUILD_TESTS` | ON | Build `lzhamtest` and the CTest tests |
| `LZHAM_ENABLE_MULTITHREADING` | ON | Win32 threads / pthreads backend. OFF builds the ANSI C/C++ fallback (no threads, no atomics, slower) |
| `LZHAM_INSTALL` | ON | Generate install rules, CMake package and `lzham.pc` |

## Installing and consuming

```sh
cmake --install build --prefix /usr/local
```

* CMake: `find_package(lzham 1.0 REQUIRED)`, then `target_link_libraries(app PRIVATE lzham::lzham)` or
  `lzham::lzham_static`.
* pkg-config: `pkg-config --cflags --libs lzham`.
* Manual: include `lzham.h` and link `-llzhamdll` (or the static `-llzhamlib`).

A project that links **`lzham::lzham_static`** must enable the CXX language in `project()` even if its own
code is C, because the static library contains C++ code and CMake has to add the C++ runtime to the link line.

## Tests

* `lzham_roundtrip` - the public API over six buffer sizes, four data patterns and three levels, plus the
  zlib-style API, raw deflate streams and the default dictionary size.
* `lzham_output_limit` - compresses against a copy of the library whose internal limit was lowered to 8 MB,
  to prove that a stream that cannot fit fails cleanly instead of corrupting memory (upstream issue #19).

Run them with `ctest`. On cross builds add `-DCMAKE_CROSSCOMPILING_EMULATOR` to run the tests under QEMU.

## Troubleshooting

* **Strict aliasing**: `-fno-strict-aliasing` is required with GCC/Clang. The CMake build sets it; a
  hand-written build must too.
* **`liblzhamdll.so.1: cannot open shared object file`**: either set `LD_LIBRARY_PATH`, install the library,
  or link the static one.
* **Windows: the test app cannot find the DLL**: `lzhamtest.exe` loads `lzham_x86.dll` / `lzham_x64.dll` at
  runtime; it must sit next to the executable (the CMake build puts both in `bin/<config>`).
* **`LZHAM_COMP_STATUS_FAILED_OUTPUT_LIMIT`**: `lzham_compress_memory()` keeps the whole compressed stream in
  memory and its buffers are 32-bit sized, so the result must fit in 4 GB. Split the input or use the
  streaming API.
