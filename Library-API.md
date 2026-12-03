# Library API

LZHAM supports streaming or memory-to-memory compression and decompression. `include/lzham.h` is the
reference: it is C-compatible, documents every function, structure and return code, and is includable
from both C and C++.

LZHAM can be linked statically or dynamically; see [Building](Building) for the library names and how to
consume them. On Linux and macOS both the static and the shared library are tested (the test app links
the static one).

LZHAM also implements a usable subset of the zlib API with extensions: include `include/zlib.h`, or define
`LZHAM_DEFINE_ZLIB_API` and use `include/lzham.h`. The `lzham_z_*` functions are not a deflate
implementation, so they cannot read or write standard zlib streams.

## Two entry points per direction

* **Memory API** — `lzham_compress_memory()` / `lzham_decompress_memory()`. Simplest to use; the whole
  compressed stream is held in memory, and a single call is limited to 4 GB of output
  (`FAILED_OUTPUT_LIMIT` otherwise).
* **Streaming API** — `lzham_compress_init()` + `lzham_compress()`/`lzham_compress2()` +
  `lzham_compress_deinit()`, and the decompression equivalents. Use it for large inputs or when the
  caller controls the buffers.

`lzham_compress_reinit()` and `lzham_decompress_reinit()` reset an existing state so it can be reused
without a full init/deinit cycle. `lzham_decompress_reinit()` accepts a different `m_dict_size_log2`.

## Example

```c
#include <lzham.h>

lzham_compress_params cparams;
memset(&cparams, 0, sizeof(cparams));
cparams.m_struct_size = sizeof(cparams);
cparams.m_dict_size_log2 = 20;                 /* 1 MB */
cparams.m_level = LZHAM_COMP_LEVEL_UBER;
cparams.m_max_helper_threads = 0;              /* deterministic */

size_t out_len = out_capacity;
lzham_compress_status_t st =
    lzham_compress_memory(&cparams, out, &out_len, in, in_len, NULL);

lzham_decompress_params dparams;
memset(&dparams, 0, sizeof(dparams));
dparams.m_struct_size = sizeof(dparams);
dparams.m_dict_size_log2 = 20;                 /* must match compression */
dparams.m_decompress_flags = LZHAM_DECOMP_FLAG_COMPUTE_ADLER32;

size_t dec_len = in_len;
lzham_decompress_status_t dst =
    lzham_decompress_memory(&dparams, dec, &dec_len, out, out_len, NULL);
```

The output buffer for decompression must be large enough for the whole source; the stream does not
declare its size. Use the streaming API when it is not known in advance.

## Usage tips

* Use the **smallest dictionary size** that makes sense for the file or block you compress. Do not use a
  128 MB dictionary for a 15 KB file. The codec does not choose for you because, in streaming scenarios,
  it has no idea how large the input will be. `m_dict_size_log2 = 0` selects
  `LZHAM_DEFAULT_DICT_SIZE_LOG2` (26, 64 MB), the largest value every supported target can decode.
* The larger the dictionary, the more RAM is needed during compression and decompression.
* For faster decompression, prefer **unbuffered** decompression and disable Adler-32 checking. Use the
  native LZHAM API rather than the zlib-style one.
* `m_table_update_rate` trades a small amount of ratio for faster decompression. It **must match** between
  compression and decompression, as must the dictionary size and the seed buffer; the stream does not
  store them.
* Avoid LZHAM on small *compressed* blocks (1 KB - 10 KB depending on the platform).
* For the best compression (up to ~4% better), enable the extreme parser
  (`LZHAM_COMP_FLAG_EXTREME_PARSING`). It is much slower and can be very slow on highly repetitive data,
  but it always finishes.
* `m_level` has a large impact on compression speed. Level 0 uses a simple greedy parser; the other levels
  use near-optimal parsing with different heuristic settings.
* LZHAM's compressor is not fast: it is designed for offline compression.
* Incompressible blocks are stored raw, so LZHAM does not expand incompressible data the way LZMA does.

## Threading and determinism

`m_max_helper_threads = -1` uses one thread per CPU (capped to the number of blocks by the memory API);
`0` disables helper threads. When you need reproducible output, use `0` or set
`LZHAM_COMP_FLAG_DETERMINISTIC_PARSING`; otherwise the compressed bytes can vary between runs due to
thread scheduling (the stream is always valid). With deterministic parsing on, the output still depends
on the thread count, so pin it when comparing.

## Memory

* Buffered decompression: `dict_size + ~34 KB`.
* Unbuffered decompression: `~34 KB`.
* Compression: approximately
  `min(512*1024, dict_size/8) * max_probes * 6 + dict_size * 9 + 22020096` bytes, with `max_probes = 128`
  at level 4. For example, a 64 MB dictionary needs about 982 MB.

The full table is in [About LZHAM](About).
