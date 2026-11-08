# Tools

The build produces three small programs next to the libraries. None of them is meant as an end-user tool: they
exist to test the codec and to work with its streams.

## `lzhamtest`

A command line testbed that compresses and decompresses single files (or whole directories), and verifies the
result. It loads `lzham_x86.dll` / `lzham_x64.dll` at runtime on Windows; on other platforms it links the static
API.

```sh
lzhamtest c source_file compressed_file          # compress
lzhamtest d compressed_file restored_file        # decompress
lzhamtest -v c source_file compressed_file       # compress, then verify by decompressing
lzhamtest -v a /path/to/dir                      # recurse, compress and verify every file

lzhamtest -d20 c source_file compressed_file     # dictionary size 2^20 (valid: 15..26 on x86, 15..29 on x64)
lzhamtest -m0 c ...                              # level 0 (fastest)
lzhamtest -m4 c ...                              # level 4 (uber, the default)
lzhamtest -d29 -x -m4 c ...                      # biggest dictionary + extreme parsing (very slow)
```

Defaults: dictionary 64 MB (2^26) on x86 and 256 MB (2^28) on x64; level 4. Don't use a 512 MB dictionary
unless the machine has more than 4 GB of RAM.

`lzhamtest` writes **its own container** around the stream: the 4-byte magic `LZH0`, one byte with the
dictionary size log2 and eight bytes of little-endian source size. That is not part of the codec format; use
`lzham_compress` (below) or the library's memory API when you need a bare stream.

See the program's help text for the remaining options (threads, extreme/deterministic parsing, table update
rate, reinit testing, ...).

## `lzham_compress`

A minimal compressor for bare LZHAM streams: it reads one file, calls `lzham_compress_memory()` with no helper
threads (deterministic output) and writes the raw stream.

```sh
lzham_compress input.bin stream.lzham [dict_size_log2] [level]
```

## `lzham_ref.py`

A self-contained reference decoder for LZHAM 1.0 streams, and the readable specification of the format. See
[[Format reference]] for what it covers and how it is tested.

## Building and installing the tools

[[Building]] covers the CMake options; the test programs are built when `LZHAM_BUILD_TESTS` is ON (the
default).
