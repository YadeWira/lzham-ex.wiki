# Platform support

## Verified environments

Every row below is built and exercised by `.github/workflows/ci.yml`; the Windows rows were also checked on
real virtual machines, including cross-architecture stream compatibility (a stream compressed on x86 is
decompressed on x64 and vice versa).

| OS | Arch | Compiler / runtime | Notes |
|---|---|---|---|
| Linux | x64 | GCC 13/14, Clang 19 | native build, tests, install + consumer check |
| Linux | x86 | GCC multilib (`-m32`) | native build, tests |
| Linux | ARM64 | `aarch64-linux-gnu-gcc` | tests run under `qemu-aarch64` |
| Windows | x64 | MSVC 2022 (`-A x64`) | tests + `dumpbin` export check + CLI/DLL roundtrip |
| Windows | x86 | MSVC 2022 (`-A Win32`) | same, on WOW64 |
| Windows 7 SP1 / 10 | x64 / x86 | MinGW-w64 builds | `lzham_roundtrip_test` and `lzhamtest` pass on both |
| Windows XP SP3 | x86 | MinGW-w64 with `-DLZHAM_TARGET_WINDOWS_XP=ON` | `lzham_roundtrip_test` and `lzhamtest` pass on an XP VM |
| macOS | arm64 | Apple Clang (macos-14) | build + tests |

## Per-platform notes

### Linux

* Threading uses pthreads, atomics use GCC/Clang built-ins.
* The unaligned 32/64-bit loads the codec does on purpose go through `memcpy()` helpers
  (`lzham::load_unaligned_uint32/64`), which compilers turn into a single load. This matters on ARMv7, where
  a `uint64*` dereference becomes `LDRD` and faults (`SIGBUS`) on unaligned addresses.
* ARMv7 and ARM64 get real memory barriers; x86/x64 only needs the compiler barrier.

### Windows

* **Windows 7 or newer** is the target (`_WIN32_WINNT` = 0x0601). The codec only uses `IsDebuggerPresent`,
  `OutputDebugStringA`, `DebugBreak` and the `Interlocked*`/`_beginthreadex` family, all available since
  Windows XP, so the raised target is a declaration, not a new dependency.
* The DLL keeps the historical names because `include/lzham_dynamic_lib.h` hardcodes them:
  `lzham_x86.dll`, `lzham_x64.dll`, and `lzham_x86D.dll` / `lzham_x64D.dll` for Debug builds.
* Exports are `__declspec(dllexport)` on the public API only (the whole `lzham.h` surface, including the
  zlib-style `lzham_z_*` functions).
* MinGW-w64 builds link the static libgcc/libstdc++ runtime: the DLL and tools depend only on
  `KERNEL32.dll` and `msvcrt.dll`.

### Windows XP

* 32-bit only, and only with a toolchain that can target it: the supported route is MinGW-w64 (i686) with
  `-DLZHAM_TARGET_WINDOWS_XP=ON`, which sets `_WIN32_WINNT=0x0501` and rejects 64-bit configurations.
* The codec uses only APIs XP ships (SLIST, `_beginthreadex`, `WaitForSingleObject`, `QueryPerformanceCounter`,
  `IsDebuggerPresent`, `OutputDebugStringA`), and the MinGW build links the static libgcc/libstdc++ runtime, so
  the DLL and the tools import only `KERNEL32.dll` and `msvcrt.dll`.
* CI cross-builds the XP configuration and asserts the PE subsystem version (≤ 5.1) and the imports; the
  runtime test runs on a Windows XP SP3 VM.

### macOS

* `liblzhamdll.dylib` with install name `liblzhamdll.1.dylib`. macOS support is arm64 only; Intel builds are
  not tested.
* `__is_pod` is used instead of libc++'s removed `std::__is_pod`, which is what broke every modern macOS
  build upstream.

### ARM

* ARM64 is a first-class target: multithreaded compression works (upstream silently fell back to the ANSI
  path, which disables threads entirely).
* 32-bit ARM (ARMv7) is not supported. It still compiles, but falls back to the ANSI build.
* On 32-bit targets the dictionary size is limited to 2^26 (64 MB). This is why
  `LZHAM_DEFAULT_DICT_SIZE_LOG2` is 26: a stream created with the default parameters can be decoded on every
  architecture. Explicitly using 2^28/2^29 produces streams that a 32-bit build cannot decode.

## Not supported (yet)

* **Windows on ARM64**: the platform layer would compile, but the MSVC intrinsic paths used by the 64x64
  multiply helper are untested there. Use the x86/x64 builds.
* **Android / iOS**: the codec is portable to them, but neither is in the CI matrix and neither is tested by
  this fork.
* **Big-endian CPUs**: detection exists (`LZHAM_CPU_BIG_ENDIAN`) and the endianness handling is centralized,
  but no big-endian target is tested.
* **FreeBSD / NetBSD**: kept on the ANSI path (as upstream did) until someone can run the tests there.
