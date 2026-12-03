# lzham-ex

lzham-ex is a maintained line of LZHAM, Richard Geldreich's lossless codec: compression ratios close to
LZMA's, with 1.5x-8x faster decompression. The bitstream and the C ABI are frozen at `0x1010`.

| Set (lzham-ex 1.1.1, dict 2^26) | Original | Compressed | Ratio | Compress | Decompress |
|---|---:|---:|---:|---:|---:|
| Silesia, level 4 | 211,938,580 | 50,715,244 | 23.93% | 0.81 MB/s | 134 MB/s |
| Silesia, level 1 | 211,938,580 | 54,406,865 | 25.67% | 1.29 MB/s | 133 MB/s |

Numbers: Intel Xeon E5-2697A v4 @ 2.60 GHz, Linux x86_64, GCC 14.2.0, single-threaded, deterministic
parsing, measured 2026-12-02. Method and the per-file table: [Benchmarks](Benchmarks).

## What it guarantees

- **Every stream any 1.x version wrote still decodes**, on every supported architecture and by upstream
  LZHAM 1.0. The pre-1.0 alpha format (`0x1008`) is incompatible in both directions.
- **Damaged input is rejected, not trusted.** Match distances are validated and the decoder does not read
  out of bounds; the Adler-32 is checked when the caller enables
  `LZHAM_DECOMP_FLAG_COMPUTE_ADLER32` (`lzhamtest d` does by default). It does not repair or authenticate
  streams.
- **Reproducible with deterministic settings.** `-e` and/or `-t0` fix the output; with helper threads and
  no `-e`, the bytes can vary between runs (the stream is always valid).

## Quick start

```sh
lzhamtest c file file.lz
lzhamtest d file.lz file
```

Build from source with CMake; see [Installing](Installing). The unified `lzham` front-end
(`a`, `x`, `t`, `list`, `info`, `bench`, `selftest`) is planned for the next release.

## The c-ex family

lzham-ex follows the c-ex standard for README, wiki and command line, shared with:

| Project | Upstream | Kind |
|---|---|---|
| [bcm-ex](https://github.com/YadeWira/bcm-ex) | BCM (Ilya Muravyov) | BWT + context mixing |
| heatshrink-ex | heatshrink | LZSS for embedded systems |
| lizard-ex | Lizard | LZ77 + Huffman |
| lz5-ex | LZ5 | LZ77 |
| lzham-ex | LZHAM | LZ77 + adaptive Huffman |
| lzfse-ex | LZFSE (Apple) | LZ77 + finite state entropy |
| ultra-fast-lzma2 | fast-lzma2 | LZMA2 library |
| FreeArc-ex | FreeArc | archiver |

## Pages

| Page | What it covers |
|---|---|
| [Installing](Installing) | release archive, checksums, build and install |
| [Using lzham](Using-lzham) | every option, the `LZH0` container, raw streams, exit codes |
| [Compression levels](Compression-levels) | levels 0-4, dictionary, table rate, memory |
| [Compatibility and format](Compatibility-and-format) | what reads what, and the stream layout |
| [Benchmarks](Benchmarks) | ratio and speed, method, per-file table |
| [Safety and robustness](Safety-and-robustness) | fuzzing, sanitizers, damaged input, limits |
| [Library API](Library-API) | memory and streaming APIs, threading, errors |
| [Platforms](Platforms) | what is built and tested where |
| [Building](Building) | native and cross builds, Windows XP, options, install |
| [Testing](Testing) | the five CTest tests, fuzzers, sanitizers |
| [Source layout](Source-layout) | what each file does |
| [Releases](Releases) | every version in one line, tarballs and hashes |
| [FAQ](FAQ) | short answers, and where to report a bug |

Optional: [About LZHAM](About), [Known problems](Known-problems), [Downstream](Downstream),
[Migrating from upstream](Migrating-from-upstream), [Upstream triage](Upstream-triage).
