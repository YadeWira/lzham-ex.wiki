# Compatibility and format

lzham-ex keeps upstream LZHAM's format and public C ABI. `lzham_get_version()` returns
`LZHAM_DLL_VERSION` = `0x1010`; the symbol names, public structs and calling conventions are unchanged.
This fork only adds.

## The promise

**Every stream any version of lzham-ex, or upstream LZHAM v1.x, wrote still decodes.** The bitstream is
frozen: a stream written by any supported build (x86, x64, ARM64, Windows, macOS) is readable by all the
others, and by upstream LZHAM 1.0.

| Writer | Reader lzham-ex 1.x | Notes |
|---|---|---|
| lzham-ex 1.0.1 – 1.1.1 | yes | all architectures and operating systems |
| upstream LZHAM v1.0 (`0x1010`) | yes | same format |
| pre-1.0 alpha (`0x1008`, polar codes) | **no** | different entropy coder; the reverse direction also fails |
| zlib / deflate | no | LZHAM is not a deflate implementation, despite the `lzham_z_*` API |

The pre-1.0 alpha line changed the format before v1.0, and a LZHAM stream carries no version marker, so a
decoder cannot detect an alpha stream and fall back automatically. The exact differences and the cost of a
decoder-only legacy mode are in
[`docs/legacy-0x1008.md`](https://github.com/YadeWira/lzham-ex/blob/master/docs/legacy-0x1008.md).

## What the stream does and does not carry

* **It carries** the compressed blocks and a trailing Adler-32 of the whole source, always written (also
  without the zlib-style wrapper).
* **It does not carry** the dictionary size log2, the table update rate or the seed buffer. The decoder
  must be given the same values that were used to compress. `m_dict_size_log2 = 0` selects
  `LZHAM_DEFAULT_DICT_SIZE_LOG2` (26, 64 MB), the largest value every supported target can decode.

Two headers exist around the stream and are not part of the format:

| Header | Written by | Contents |
|---|---|---|
| `LZH0` | `lzhamtest` and the planned `lzham` CLI | 4-byte magic, dictionary size log2, 8-byte little-endian source size |
| zlib-style | the `lzham_z_*` API with a wrapper | 2 bytes: CMF/FLG, method `0x0E`, check modulo 31 |

A bare stream has neither. `tools/lzham_compress` writes bare streams.

## Corrupt input

The decompressor validates match distances against the dictionary size and against the bytes produced so
far, and checks the Adler-32 when `LZHAM_DECOMP_FLAG_COMPUTE_ADLER32` is set. A damaged stream is refused
with a status code; it is not repaired and it is not trusted. See
[Safety and robustness](Safety-and-robustness).

## Format reference

LZHAM has no formal bitstream specification; the decoder source is the description. `tools/lzham_ref.py`
is a self-contained Python decoder for 1.0 streams and doubles as the readable specification. It covers
compressed, raw, sync and EOF blocks, the arithmetic-coded flags, the quasi-adaptive Huffman tables,
literals and delta literals, rep and normal matches, huge lengths and the trailing Adler-32. It does not
cover seed/delta dictionaries, buffered streaming or zlib-wrapped streams.

```sh
./build/bin/Release/lzham_compress input.bin stream.lzham 20 4
python3 tools/lzham_ref.py stream.lzham output.bin --dict 20
```

`tools/test_reference.py` runs the pair over five fixtures × dictionary 15/20 × levels 0/2/4 and is
registered with CTest as `lzham_reference_decoder`. See
[`tools/README.md`](https://github.com/YadeWira/lzham-ex/blob/master/tools/README.md).

## Migrating from upstream

The API and format did not change, but several behaviours did: `m_dict_size_log2 = 0`, the zlib bound,
raw deflate streams, two new status codes and the 4 GB output limit. The complete list is in
[Migrating from upstream](Migrating-from-upstream).
