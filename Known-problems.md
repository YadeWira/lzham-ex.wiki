# Known problems

This page collects upstream's known limitations. The fork's format and compatibility guarantees are in
[Compatibility and format](Compatibility-and-format).

LZHAM's decompressor is like a drag racer: it needs time to get up to speed. The codec is not intended or
optimized for "small" blocks of data (less than ~10,000 bytes of *compressed* data on desktops, or around
1,000-5,000 on iOS). If your use case is calling the codec over and over with tiny blocks, LZMA, LZ4 or Deflate
are probably better choices.

The decompressor still takes too long to initialize compared with LZMA. The startup cost was reduced after the
alpha versions, but there is still work to do.

The compressor is slower than we would like and does not scale as well as it could. `lzham_compress_reinit()`
makes repeated use cheaper, but it is not a speed demon: the design focus is ratio and decompression speed.

## Not bugs, but worth knowing

* The stream does not store the dictionary size, the table update rate or the seed buffer, so the decoder has to
  be given the same values that were used to compress. `m_dict_size_log2 = 0` picks the portable default (64 MB).
* The memory API holds the whole compressed stream in memory, so a single call is limited to 4 GB of output
  (`LZHAM_COMP_STATUS_FAILED_OUTPUT_LIMIT`); use the streaming API for more.
* Automatic multi-threaded compression is not deterministic: the bytes can vary between runs. Use
  `m_max_helper_threads = 0` or `LZHAM_COMP_FLAG_DETERMINISTIC_PARSING` for reproducible output.
* Streams from the pre-1.0 alpha line (`LZHAM_DLL_VERSION` 0x1008, the one with polar codes) cannot be read by
  v1.x, and vice versa. See [[Migrating from upstream]].
* The zlib-style API is a compatibility layer over LZHAM: it cannot read or write real deflate/zlib streams.
