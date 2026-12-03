# FAQ

**Is it lossless?**
Yes. LZHAM is a lossless LZ codec; the decompressed bytes are identical to the input.

**What is it good for?**
Offline compression where the data is compressed once and decompressed many times: the ratio is close to
LZMA's and decompression is faster than LZMA's. It is not a good choice for tiny blocks or for
compress-once/decompress-once pipelines.

**Which platforms are supported?**
Linux x86/x64/ARM64, Windows x86/x64 (Windows 7 or newer), Windows XP SP3 x86 and macOS arm64. See
[Platforms](Platforms) for what is tested in CI and on real machines.

**Does it read streams from the old alpha versions?**
No. The pre-1.0 alpha line (`LZHAM_DLL_VERSION` `0x1008`, polar codes) uses a different format and is
incompatible in both directions. All 1.x streams, and upstream LZHAM 1.0 streams, are readable. See
[Compatibility and format](Compatibility-and-format).

**What happens with a corrupt or truncated stream?**
The decoder validates match distances and checks the Adler-32 when enabled; a damaged stream is refused
with a status code. It does not repair or authenticate streams. See
[Safety and robustness](Safety-and-robustness).

**Why do I have to pass the dictionary size (and table rate, and seed) when decompressing?**
The stream does not store them. The decoder must be given the same values used to compress. The exception
is the `LZH0` container written by `lzhamtest` (and the planned `lzham` CLI), which stores the dictionary
size and the original size.

**Is the output reproducible?**
Only if you pin the parameters: use `-t0` (no helper threads) and/or `-e` (deterministic parsing). With
helper threads and no `-e`, the bytes can vary between runs, although the stream is always valid. With
deterministic parsing on, the thread count still affects the output, so pin it too.

**Can it read or write zlib/deflate streams?**
No. The `lzham_z_*` API is a compatibility layer with LZHAM underneath; it is not a deflate
implementation.

**How much memory does it need?**
Decompression: the dictionary size plus ~34 KB (buffered) or ~34 KB (unbuffered). Compression: roughly
`min(512*1024, dict_size/8) * max_probes * 6 + dict_size * 9 + 22020096` bytes; a 64 MB dictionary needs
about 982 MB. See [About LZHAM](About).

**Is there a single command-line tool?**
Not yet. Today the repository ships `lzhamtest` and `lzham_compress`; the unified `lzham` front-end with
`a`, `x`, `t`, `list`, `info`, `bench` and `selftest` is planned for the next release. See
[Using lzham](Using-lzham).

**Where do I report a bug?**
Open an issue at <https://github.com/YadeWira/lzham-ex/issues>. Include the lzham-ex version, the platform
and compiler, the exact command, and a minimal stream or input if it can be shared. Do not attach data
you cannot publish.
