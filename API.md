# API

LZHAM supports streaming or memory-to-memory compression and decompression. `include/lzham.h` is the
reference: it is C-compatible, documents every function, structure and return code, and is includable from both
C and C++.

LZHAM can be linked statically or dynamically; see [[Building]] for the library names and how to consume them,
and [[Tools]] for the test application. On Linux and macOS both the static and the shared library are tested
(the test app links the static one).

LZHAM also implements a usable subset of the zlib API with extensions: include `include/zlib.h`, or define
`LZHAM_DEFINE_ZLIB_API` and use `include/lzham.h`. The `lzham_z_*` functions are not a deflate implementation,
so they cannot read or write standard zlib streams.

## Two entry points per direction

* **Memory API** - `lzham_compress_memory()` / `lzham_decompress_memory()`. Simplest to use; the whole
  compressed stream is held in memory, and inputs are limited to 4 GB per call (`FAILED_OUTPUT_LIMIT`
  otherwise).
* **Streaming API** - `lzham_compress_init()` + `lzham_compress()`/`lzham_compress2()` + `lzham_compress_deinit()`,
  and the decompression equivalents. Use it for large inputs or when the caller controls the buffers.

`lzham_compress_reinit()` and `lzham_decompress_reinit()` reset an existing state so it can be reused without
paying for a full init/deinit cycle. `lzham_decompress_reinit()` accepts a different `m_dict_size_log2`.

## Usage tips

* Use the **smallest dictionary size** that makes sense for the file or block you are compressing: don't use a
  128 MB dictionary for a 15 KB file. The codec does not choose for you because, in streaming scenarios, it has
  no idea how large the input will be. `m_dict_size_log2 = 0` selects `LZHAM_DEFAULT_DICT_SIZE_LOG2` (64 MB),
  the largest value every supported target can decode.
* The larger the dictionary, the more RAM is required during compression and decompression.
* For faster decompression, prefer **unbuffered** decompression (no dictionary allocation and no extra
  `memcpy()`s) and disable Adler-32 checking. Also use the built-in LZHAM API rather than the zlib-style one.
* Experiment with `m_table_update_rate`: it trades a small amount of ratio for faster decompression. **It must
  match between compression and decompression**, as must the dictionary size and the seed buffer; the stream
  does not store them.
* Avoid LZHAM on small *compressed* blocks (1 KB - 10 KB depending on the platform): its decompressor only
  beats LZMA beyond that threshold.
* For the best compression (up to ~4% better), enable the compressor's extreme parser
  (`LZHAM_COMP_FLAG_EXTREME_PARSING`, `-x` in `lzhamtest`). It is much slower, and can be *very* slow on files
  with large amounts of repeated data, but it always finishes.
* `m_level` has a large impact on compression speed. Level 0 (`LZHAM_COMP_LEVEL_FASTEST`) uses a simple greedy
  parser; the other levels use near-optimal parsing with different heuristic settings.
* LZHAM's compressor is not fast: it is usually slower than LZMA's, sometimes by ~2x, and much slower in
  extreme mode. The codec is designed for offline compression.
* Incompressible blocks are detected and stored raw, so LZHAM does not expand incompressible data the way LZMA
  does, and its literal decoding is faster than LZMA's.
* As with LZMA: if you compress many assets, sort them by type and compress them as one large solid block
  (or groups of a few hundred KB) rather than one asset at a time. LZHAM is a raw codec and does no
  preprocessing (no EXE filters, audio predictors, etc.).

## Threading and determinism

`m_max_helper_threads = -1` uses one thread per CPU (capped to the number of blocks by the memory API), `0`
disables helper threads. When you need reproducible output, use `0` or set
`LZHAM_COMP_FLAG_DETERMINISTIC_PARSING`; otherwise the compressed bytes can vary between runs due to thread
scheduling (the stream is always valid).
