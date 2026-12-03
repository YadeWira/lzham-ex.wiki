# Releases

Newest first. Every 1.x release keeps the bitstream (`LZHAM_DLL_VERSION` `0x1010`) and the public C ABI;
none of them changed the compressed format.

| Version | Date | What changed |
|---|---|---|
| [1.1.1](Release-notes-1.1.1) | 2026-11-08 | Decompressor hardening for corrupt streams (validated distances, zeroed dictionary, no overlapping `memcpy`); 104 match-finder data races fixed (ThreadSanitizer); libFuzzer targets and a malformed-input regression test. Compressed output byte-identical to 1.1.0. |
| [1.1.0](Release-notes-1.1.0) | 2026-11-01 | Windows XP SP3 (x86) support; streaming/zlib state-machine test; heap overflow in `lzham_decompress_reinit()` fixed; `deflateReset()`/`inflateReset()` reset the counters; `lzham_compress_memory()` no longer over-starts helper threads. ARMv7 and Intel macOS dropped. Byte-identical to 1.0.2 with `m_max_helper_threads = 0`. |
| [1.0.2](Release-notes-1.0.2) | 2026-10-23 | Python reference decoder and bare-stream compressor; UBSan fixes for zero-length `memcpy`/`memset` on empty containers. |
| [1.0.1](Release-notes-1.0.1) | 2026-10-23 | First maintained release: CMake build and install rules, Linux ARM64/ARMv7, macOS, updated upstream issues #13, #14, #18, #19, #22, and the 4 GB output limit reported instead of crashing. |
| upstream 1.0 | — | The upstream project never published a release; its frozen bitstream is `0x1010`. |

Each release attaches a reproducible source tarball (`git archive` of the tag) and a `SHA256SUMS` file:

| Version | Tarball | SHA256 |
|---|---|---|
| 1.1.1 | `lzham-ex-1.1.1.tar.gz` | `033e042d32198524ed99a008e2d7bfbe9ec6c7a9b867bcaa588a53cc977524d3` |
| 1.1.0 | `lzham-ex-1.1.0.tar.gz` | `f0dfc5aeae3cfe8fb1c26b87dc6e04d6f9e147c228cae1d3c99d1e0715a80dd6` |
| 1.0.2 | `lzham-ex-1.0.2.tar.gz` | `61bbf03911e8872d49891f482266ff06bb057a07801186daf187a437ae3abd22` |

The full history is in [`CHANGELOG.md`](https://github.com/YadeWira/lzham-ex/blob/master/CHANGELOG.md).
The release notes pages keep the detailed lists.
