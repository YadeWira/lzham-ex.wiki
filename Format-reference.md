# Format reference

LZHAM has no formal bitstream specification; the decoder source is the description. To make the format
testable (and to give third-party decoders something to check against) the repository ships a reference
decoder and its counterpart:

| Tool | Purpose |
|---|---|
| [`tools/lzham_ref.py`](https://github.com/YadeWira/lzham-ex/blob/master/tools/lzham_ref.py) | Self-contained Python decoder for LZHAM 1.0 streams. Doubles as the readable specification. |
| [`tools/lzham_compress.c`](https://github.com/YadeWira/lzham-ex/blob/master/tools/lzham_compress.c) | CLI that produces a bare (deterministic) stream with the memory API. |
| [`tools/test_reference.py`](https://github.com/YadeWira/lzham-ex/blob/master/tools/test_reference.py) | Roundtrips five fixtures x dict 15/20 x levels 0/2/4. Registered with CTest as `lzham_reference_decoder`. |

```sh
./build/bin/Release/lzham_compress input.bin stream.lzham 20 4
python3 tools/lzham_ref.py stream.lzham output.bin --dict 20
```

## Covered by the reference decoder

* Compressed, raw, sync and EOF blocks, including the flush types that reset the table update rates or all
  models.
* The binary arithmetic-coded flags and their 11-bit probability update.
* The quasi-adaptive Huffman tables: implicit, rebuilt from both sides' own frequency counts every update
  cycle, with the codec's cycle growth rule, rescaling and code-length limiting.
* Literals, delta literals, rep0/rep1/rep2/rep3 matches, normal matches, large lengths, the distance LSB
  table and huge match lengths.
* The trailing Adler-32.

## Not covered

Seed/delta dictionaries, buffered streaming and zlib-wrapped streams (skip the 2-byte header first).

## Two headers that are not part of the format

* `lzhamtest` writes a 13-byte container: the magic `LZH0`, the dictionary size log2 and the source size.
* The zlib-compatible API optionally writes a 2-byte `0x0E ...` header.

Neither is part of a bare stream. Use `tools/lzham_compress` when in doubt.

Pre-1.0 alpha streams (`0x1008`, polar codes) use a different format: see
[`docs/legacy-0x1008.md`](https://github.com/YadeWira/lzham-ex/blob/master/docs/legacy-0x1008.md).
