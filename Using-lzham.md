# Using lzham

The unified `lzham` front-end (commands `a`, `x`, `t`, `list`, `info`, `bench`, `selftest`,
`--version`, `--help`) is planned for the next release. Until it ships, the repository provides two
tools: `lzhamtest` and `lzham_compress`. This page documents what exists today and the contract the new
front-end will follow.

## `lzhamtest`

`lzhamtest` is the testbed that compresses, decompresses and verifies single files (or whole
directories). On Windows it loads `lzham_x86.dll` / `lzham_x64.dll` at runtime; elsewhere it links the
static API.

```
lzhamtest [options] c  input  output     # compress
lzhamtest [options] d  input  output     # decompress
lzhamtest [options] a  directory         # compress every file under a directory to a temp file
lzhamtest                                # prints the usage and runs the self-test
```

| Option | Meaning |
|---|---|
| `-m[0-4]` | Compression level: 0 fastest, 1 faster, 2 default, 3 better, 4 uber (default 4) |
| `-d[15-29]` | Dictionary size log2. Default 26 (64 MB) on x86, 28 (256 MB) on x64; max 26 on x86, 29 on x64 |
| `-t[0-64]` | Extra compression helper threads (default: CPUs - 1; total threads = 1 + this) |
| `-e` | Deterministic parsing: predictable output, slightly better ratio, less scalability |
| `-x` | Extreme parsing (uber only, much slower) |
| `-o` | Trade decompression speed for a higher ratio |
| `-v` | Decompress and compare immediately after compressing |
| `-c` | Do not compute or verify the Adler-32 during decompression (faster, less safe) |
| `-u` | Unbuffered decompression for files that fit in memory (faster) |
| `-h[0-20]` | Huffman table update rate (higher = faster decompression, lower ratio; 0 = internal default). This is not a help flag: `lzhamtest` has none; run it with no arguments to print the usage. |
| `-aFILE` | Delta compression against a seed file (the same seed must be used to decompress) |
| `-r` | Randomised parameters for each file (testing) |

Examples:

```sh
lzhamtest c file file.lz                        # level 4, default dictionary
lzhamtest -m1 -d20 c file file.lz               # faster, 1 MB dictionary
lzhamtest -e -t0 -m4 c file file.lz             # deterministic, single-threaded
lzhamtest d file.lz restored
lzhamtest -c d file.lz restored                 # skip the Adler-32 check
```

`lzhamtest` writes its own 13-byte container around the stream: the magic `LZH0`, one byte with the
dictionary size log2 and eight bytes of little-endian source size. That container is not part of the
format. It lets `lzhamtest` know the dictionary and the expected size when decompressing.

## `lzham_compress`

A minimal compressor for bare streams. It reads one file, calls `lzham_compress_memory()` with no helper
threads and writes the raw stream, so the output is deterministic:

```sh
lzham_compress input.bin stream.lzham [dict_size_log2] [level]
```

The defaults are dictionary 20 (1 MB) and level 4. Use it (or the library's memory API) when you need a
stream without the `LZH0` header, for example with `tools/lzham_ref.py`.

## Verification and exit status

* `lzhamtest d` verifies the Adler-32 by default; `-c` turns that off. A mismatch fails with status 8
  (`LZHAM_DECOMP_STATUS_FAILED_ADLER32`).
* `-v` compresses, decompresses and compares the result before returning.
* `lzhamtest` exits 0 on success and 1 on any failure, including usage errors.
* `lzham_compress` exits 2 for usage or I/O errors and 1 when compression fails; 0 on success.

## Determinism

With helper threads, the compressed bytes can vary between runs due to thread scheduling (the stream is
always valid). For reproducible output use `-t0`, `-e`, or both. The output still depends on the thread
count when deterministic parsing is on, so pin the parameters you compare.

## Input and output

Both tools work on files. They do not read standard input or write standard output; pipes and `-` are
part of the planned `lzham` front-end. Neither tool writes atomically: an interrupted run can leave a
partial output file. `lzhamtest a` writes `__comp_temp_*.tmp` in the current directory and removes it on
success; an interrupted run can leave that file behind. The new front-end will write to a temporary file
and rename it.

## The planned `lzham` front-end

Pending the next release, the contract is:

| Command | Meaning |
|---|---|
| `lzham a FILE...` | Compress (default output `FILE.lzham`) |
| `lzham x FILE...` | Decompress |
| `lzham t FILE...` | Decompress and verify in memory, write nothing |
| `lzham list FILE...` | One line per file: original size, compressed size, dictionary, Adler present |
| `lzham info FILE...` | Describe a file: `LZH0` header, or "not ours" with exit 0 |
| `lzham bench FILE...` | Measure `a` and `x` on this machine |
| `lzham selftest` | Built-in samples and checks |
| `lzham --version`, `-V` | Build, compiler and system |
| `lzham --help`, `-h` | Usage, also per command (`lzham a --help`) |

It will write `LZH0` by default (so the dictionary and size are self-describing) and accept `--raw`
for bare streams, where `x` and `t` require `--dict=N`. It will reject output = input, write atomically,
exit 0/1/2/3, verify Adler-32 always, and compress with deterministic parsing by default. See
[Safety and robustness](Safety-and-robustness) for the guarantees.
