# Safety and robustness

## Damaged input

The decompressor is expected to reject damaged streams, not trust them. Since 1.1.1:

* Match distances are validated against the dictionary size and against the number of bytes produced so
  far. A distance of zero, one outside the dictionary, or one reaching back before the output started is
  refused instead of being masked into the ring buffer.
* The dictionary is zeroed at init and reinit, so a bug of that kind cannot copy uninitialised heap memory
  to the output.
* The decoder no longer calls `memcpy()` with overlapping source and destination for such distances.
* The trailing Adler-32 is checked when `LZHAM_DECOMP_FLAG_COMPUTE_ADLER32` is set; a mismatch returns
  `LZHAM_DECOMP_STATUS_FAILED_ADLER32` (status 8). `lzhamtest d` sets the flag by default and its `-c`
  disables it.

A damaged stream is refused with a status code. lzham-ex does not repair streams and does not
authenticate them: the Adler-32 detects accidental corruption, not a forged stream.

## Fuzzing and sanitizers

The 1.1.1 fixes came from these runs:

| Tool | Result |
|---|---|
| libFuzzer, decompressor | 80,000+ inputs, no crashes after the fixes |
| libFuzzer, roundtrip | 1,200+ inputs, no crashes |
| ThreadSanitizer | clean; it reported 104 races before the match-finder fix |
| AddressSanitizer + UndefinedBehaviorSanitizer | clean |
| Valgrind | clean |

`tests/test_malformed.c` keeps the input that crashed and synthetic garbage as a regression test
(`lzham_malformed`). The fuzzers are opt-in (Clang only); see [Testing](Testing) for the commands.

## Limits and failure modes

* `lzham_compress_memory()` keeps the whole compressed stream in memory, so a single call is limited to
  4 GB of output. A stream that cannot fit returns `LZHAM_COMP_STATUS_FAILED_OUTPUT_LIMIT`; it does not
  crash or call `exit()`.
* Allocation failures return `LZHAM_COMP_STATUS_FAILED_ALLOC`.
* The stream does not declare the dictionary size, the table update rate or the seed. A decoder given
  different values can produce garbage; the Adler-32 catches most of it when the caller enables the
  check.

## Writes

The current tools (`lzhamtest`, `lzham_compress`) write their output directly. An interrupted run or a
full disk can leave a partial file under the final name. `lzhamtest a` also writes `__comp_temp_*.tmp` in
the current directory and removes it on success; an interrupted run can leave it behind.

The planned `lzham` front-end will write to a temporary file in the same directory, `fsync` it, rename it
into place and `fsync` the directory; a cut run will leave at most a temporary file, never a truncated
final file. It will also refuse output = input, including through symlinks and hardlinks, and remove its
temporary on Ctrl+C.

## What it does not do

* It does not repair damaged streams.
* It does not encrypt or authenticate data.
* It does not provide random access or seeking.
* It does not compress directories as a container; `lzhamtest a` only tests the files under a directory.

## Reporting a bug

Open an issue at <https://github.com/YadeWira/lzham-ex/issues> with the lzham-ex version, platform and
compiler, the exact command, and a sample stream if it can be shared. Do not attach proprietary data you
cannot publish; a minimal reproducer is better. See [FAQ](FAQ).
