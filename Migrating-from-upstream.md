# Migrating from upstream LZHAM

The public API and the bitstream did not change. Recompile against these headers and your data stays readable
in both directions. This page lists everything that behaves differently.

## Guaranteed unchanged

* `lzham_get_version()` returns `0x1010`.
* All public structs, enums and calling conventions in `lzham.h` (including the zlib-style API).
* The compressed format: new streams are accepted by old decoders and vice versa. The same input and
  parameters still produce byte-identical streams (verified at levels 0, 2 and 4).
* Header names: `lzham.h`, `lzham_static_lib.h`, `lzham_dynamic_lib.h`, `zlib.h`, `lzham_exports.inc`.

## Build-system differences

| Upstream | This fork |
|---|---|
| `cmake . && make` (Linux only) | `cmake -S . -B build` on Linux, Windows (MSVC and MinGW) and macOS |
| `BUILD_X64=OFF` to get a 32-bit build | `-DCMAKE_C_FLAGS=-m32 -DCMAKE_CXX_FLAGS=-m32` or a toolchain file |
| `liblzhamdecomp.so`, `liblzhamcomp.so`, `liblzhamdll.so` | one public shared library (`liblzhamdll.so`) plus internal static ones |
| no install rules, no package config | `cmake --install`, `find_package(lzham)`, `lzham::lzham`, `lzham::lzham_static`, `lzham.pc` |
| Visual Studio 2010 solution only | CMake; the old solution is untouched but unsupported |

Linking `-llzhamdll` and `-llzhamlib` keeps working, as do the `lzham_x86.dll` / `lzham_x64.dll` names.

## Behaviour changes you may notice

1. **`m_dict_size_log2 = 0` now means 64 MB** (`LZHAM_DEFAULT_DICT_SIZE_LOG2`) instead of returning
   `INVALID_PARAMETER`, on both compression and decompression (upstream issue #14). Explicit values behave as
   before, including the 2^26 limit on 32-bit targets.
2. **`lzham_z_compressBound()` is larger** (input + 0.78% + 4096 bytes instead of + 0.098% + 64). The old
   value was smaller than the real worst case, so `lzham_z_compress2()` failed with `Z_BUF_ERROR` on
   incompressible inputs above ~700 KB (issue #22). Buffers sized with the old formula are simply oversized now.
3. **Raw deflate streams are really raw**: `lzham_z_deflateInit2(..., -window_bits, ...)` no longer writes the
   2-byte LZHAM "zlib" header (issue #13). Note that streams produced by the *old* code with a negative
   `window_bits` are not raw at all: they are complete wrapped streams (header and footer were both written),
   so decode them with `lzham_z_inflateInit()` rather than `inflateInit2(-w)`, or recompress them.
4. **Two new status codes** were appended to `lzham_compress_status_t` (numeric values of existing codes are
   unchanged): `LZHAM_COMP_STATUS_FAILED_OUTPUT_LIMIT` and `LZHAM_COMP_STATUS_FAILED_ALLOC`.
5. **`lzham_compress_memory()` reports the 4 GB limit** instead of crashing when the compressed result cannot
   fit in its internal 32-bit buffers (issue #19). Inputs up to `0xFFFFFFFF` bytes are accepted; the *output*
   must fit in 4 GB.

## Bitstream compatibility

| Writer | Reader 1.0.1 | Notes |
|---|---|---|
| LZHAM v1.x (0x1010) | yes | this fork, upstream 1.0, and every supported architecture |
| pre-1.0 alpha (0x1008, `lzham_polar_codes.cpp`) | **no** | different entropy coder; also the reverse direction fails |
| zlib / deflate | no | LZHAM is not a deflate implementation, despite the `lzham_z_*` API |

The alpha line changed the format before v1.0 and a LZHAM stream carries no version marker
(`send_configuration()` is a no-op, and the wrapper header only encodes method 14 and the dictionary size), so
a decoder cannot detect an alpha stream and fall back: any legacy support would have to be requested
explicitly by the caller. Upstream already warned about this in its v1.0 release notes.

The exact bitstream differences between the two formats (two configuration bits before the first block, the
table update schedule, the model contexts and polar codes) and the cost of a decoder-only legacy mode are
documented in [`docs/legacy-0x1008.md`](https://github.com/YadeWira/lzham-ex/blob/master/docs/legacy-0x1008.md).

## Platform macros

If you have out-of-tree code that sniffs the target, the new supported way is:

* `LZHAM_CPU_X86`, `LZHAM_CPU_X64`, `LZHAM_CPU_ARM`, `LZHAM_CPU_ARM64`
* `LZHAM_CPU_BIG_ENDIAN` (0/1)
* the legacy `LZHAM_PLATFORM_PC`, `LZHAM_PLATFORM_PC_X86`, `LZHAM_PLATFORM_PC_X64`,
  `LZHAM_BIG_ENDIAN_CPU`, `LZHAM_LITTLE_ENDIAN_CPU`, `LZHAM_USE_*_API` macros are still defined

`LZHAM_ANSI_CPLUSPLUS` still forces the portable, single-threaded build; the CMake option
`LZHAM_ENABLE_MULTITHREADING=OFF` sets it for you.
