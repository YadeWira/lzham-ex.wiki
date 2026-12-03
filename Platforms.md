# Platforms

## Supported

| OS | Architectures | Compiler / runtime | Verification |
|---|---|---|---|
| Linux | x64 | GCC 13/14, Clang 19 | CI: build, 5 tests, install + consumer check |
| Linux | x86 | GCC multilib (`-m32`) | CI: build and tests |
| Linux | ARM64 | `aarch64-linux-gnu-gcc` | CI: tests under `qemu-aarch64` |
| Windows | x64 | MSVC 2022 (`-A x64`) | CI: build, tests, `dumpbin` export check, CLI/DLL roundtrip |
| Windows | x86 | MSVC 2022 (`-A Win32`) | CI: same, on WOW64 |
| Windows 7 SP1 / 10 | x64 / x86 | MSVC and MinGW-w64 | CI builds on `windows-latest`; roundtrip and cross-architecture streams on local Windows 7 SP1 / 10 VMs, re-run before each release |
| Windows XP SP3 | x86 | MinGW-w64 with `-DLZHAM_TARGET_WINDOWS_XP=ON` | CI cross-build + import/subsystem check; roundtrip on the XP VM, re-run before each release |
| macOS | arm64 | Apple Clang, deployment target 11.0 | CI on `macos-15` (Apple Silicon) |

The macOS CI job moved from `macos-14` to `macos-15` when GitHub retired the `macos-14` image on
2026-11-02.

## What CI checks

Every push runs `.github/workflows/ci.yml`:

* Linux x64 with GCC and Clang, Linux x86 (multilib) and Linux ARM64 (QEMU): configure, build, `ctest`.
* Windows x64 and Win32 with MSVC: build, `ctest`, check that the DLL exports the public API, and run
  `lzhamtest` against the DLL on a generated file.
* Windows XP x86: MinGW cross-build; the job asserts the PE subsystem version (≤ 5.1), that the imports
  are only `KERNEL32.dll`, `msvcrt.dll` and the LZHAM DLL, and that `GetThreadId` is not imported.
* macOS arm64: configure with `-DCMAKE_OSX_ARCHITECTURES=arm64`, build, `ctest`.
* On the native Linux x64 job only: install into a prefix and consume the CMake package and the
  pkg-config file.

## Real machines

CI's Windows jobs run on `windows-latest`, not on Windows 7, 10 or XP. Those rows are verified on local
virtual machines: streams compressed on x86 are decompressed on x64 and vice versa, and the tools run on
Windows 7 SP1, Windows 10 and Windows XP SP3. The XP VM runs the roundtrip and exchanges streams with
Linux in both directions. The release checklist re-runs these checks before publishing (standard v0.17);
until that pass, a release is not announced as verified on the old systems.

## Not supported

* **Windows on ARM64**: the platform layer would compile, but the MSVC intrinsic paths used by the 64x64
  multiply helper are untested there. Use the x86/x64 builds.
* **Android / iOS**: portable in principle, but neither is in the CI matrix or tested by this fork.
* **32-bit ARM (ARMv7)**: it compiles but falls back to the ANSI path (no multithreaded compression, no
  atomics). It is not a supported target.
* **Intel macOS**: builds are not tested; macOS support is arm64 only.
* **Big-endian CPUs**: detection exists (`LZHAM_CPU_BIG_ENDIAN`) and the endianness handling is
  centralized, but no big-endian target is tested.
* **FreeBSD / NetBSD**: kept on the ANSI path until someone can run the tests there.

## Dictionary limits by architecture

On 32-bit targets the dictionary size is limited to 2^26 (64 MB). This is why
`LZHAM_DEFAULT_DICT_SIZE_LOG2` is 26: a stream created with the default parameters can be decoded on every
architecture. Explicitly using 2^28 or 2^29 produces streams that a 32-bit build cannot decode.
