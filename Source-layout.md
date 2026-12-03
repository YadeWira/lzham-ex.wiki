# Source layout

| Path | What it is |
|---|---|
| `include/` | Public headers: `lzham.h` (the reference API), `zlib.h` (zlib-style include), `lzham_static_lib.h`, `lzham_dynamic_lib.h`, `lzham_exports.inc` |
| `lzhamcomp/` | Compressor: streaming API (`lzham_lzcomp.cpp`), core parser and models (`lzham_lzcomp_internal.*`, `lzham_lzcomp_state.cpp`, `lzham_lzbase.*`), match finder (`lzham_match_accel.*`), thread backends (pthreads, Win32, ANSI) |
| `lzhamdecomp/` | Decompressor: streaming API (`lzham_lzdecomp.cpp`), block/model state (`lzham_lzdecompbase.*`), arithmetic and Huffman codecs (`lzham_symbol_codec.*`, `lzham_prefix_coding.*`, `lzham_huffman_codes.*`), checksum, memory, platform and the Windows XP shim (`lzham_winxp_compat.c`) |
| `lzhamlib/` | Static-library entry point (`lzham_lib.cpp`) |
| `lzhamdll/` | Shared-library entry point, Win32 DLL main and `.def` exports |
| `lzhamtest/` | The `lzhamtest` command-line testbed |
| `tools/` | `lzham_compress` (bare-stream compressor), `lzham_ref.py` (reference decoder), `test_reference.py` |
| `tests/` | The five CTest tests, the two fuzzers, `tests/data/` and `tests/consumer/` (installed-package consumer used by CI) |
| `docs/` | `upstream.md` (triage of upstream PRs and issues) and `legacy-0x1008.md` (the pre-1.0 format) |
| `cmake/` | `lzhamConfig.cmake.in` and `lzham.pc.in` for the CMake package and pkg-config |
| `example1/` … `example4/` | Upstream's Visual Studio examples; kept for reference, not built by CMake |
| `CMakeLists.txt` | The supported build (Linux, Windows, macOS) |
| `lzham.sln`, `*.vcxproj` | Upstream's Visual Studio 2010 solution; kept but unsupported |
| `CHANGELOG.md` | Release history for the fork |
| `LICENSE` | Public-domain declaration |
