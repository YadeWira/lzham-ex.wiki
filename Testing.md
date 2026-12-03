# Testing

## The CTest suite

`ctest --test-dir build --output-on-failure` runs five tests:

| Test | What it covers |
|---|---|
| `lzham_roundtrip` | The public memory API over six buffer sizes, four data patterns and three levels, plus the zlib-style API, raw deflate streams and the default dictionary size. Verifies the payload and the Adler-32. |
| `lzham_streaming` | The streaming and zlib-style state machines with 1-byte and irregular buffers; `lzham_decompress_reinit()` switching to a larger dictionary. |
| `lzham_malformed` | The input that crashed the old decoder (`tests/data/malformed1.lz`) and synthetic garbage; they must be rejected cleanly, without crashing. |
| `lzham_output_limit` | Links a copy of the library with the internal 4 GB limit lowered to 8 MB and checks that an impossible stream returns `LZHAM_COMP_STATUS_FAILED_OUTPUT_LIMIT` instead of corrupting memory. |
| `lzham_reference_decoder` | Runs `tools/test_reference.py`: the Python reference decoder over five fixtures × dictionary 15/20 × levels 0/2/4. |

What counts as passed: all five green, with no sanitizer report in the configurations below. The CI matrix
runs them on Linux x64/x86/ARM64, Windows x64/x86 and macOS arm64; the XP cross-build checks the binary
shape and the runtime roundtrip runs on an XP VM.

## Sanitizers

AddressSanitizer + UndefinedBehaviorSanitizer:

```sh
cmake -S . -B b-asan -DCMAKE_BUILD_TYPE=RelWithDebInfo -DLZHAM_BUILD_SHARED=OFF \
      -DCMAKE_C_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer" \
      -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer"
cmake --build b-asan -j
(cd b-asan && ASAN_OPTIONS=detect_leaks=0 ctest)
```

ThreadSanitizer (the compressor is multithreaded):

```sh
cmake -S . -B b-tsan -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ \
      -DCMAKE_C_FLAGS=-fsanitize=thread -DCMAKE_CXX_FLAGS=-fsanitize=thread \
      -DLZHAM_BUILD_SHARED=OFF
cmake --build b-tsan -j
(cd b-tsan && TSAN_OPTIONS="halt_on_error=0" ctest)
```

These are the runs that found the 1.1.1 bugs: AddressSanitizer found the overlapping `memcpy()` on corrupt
input, and ThreadSanitizer reported 104 races in the match finder. Both are clean now.

Valgrind is also clean on the test suite.

## Fuzzers

The libFuzzer targets are opt-in and need Clang:

```sh
cmake -S . -B b-fuzz -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ \
      -DLZHAM_BUILD_FUZZERS=ON -DLZHAM_BUILD_SHARED=OFF -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build b-fuzz -j
./b-fuzz/bin/RelWithDebInfo/fuzz_decompress tests/data -max_total_time=300
./b-fuzz/bin/RelWithDebInfo/fuzz_roundtrip tests/data -max_total_time=300
```

For 1.1.1: 80,000+ decompressor inputs and 1,200+ roundtrip inputs after the fixes, no crashes.

## Reference decoder

`tools/test_reference.py` is the independent check of the format: it compresses fixtures with
`lzham_compress` and decodes them with `tools/lzham_ref.py`. It covers what the Python decoder implements
(see [Compatibility and format](Compatibility-and-format)); seed/delta dictionaries, buffered streaming
and zlib-wrapped streams are outside it.

## Command-line tests

The unified `lzham` front-end is planned for the next release. Its tests will cover the command-line
contract: output = input refusal (path, symlink, hardlink), atomic writes, exit codes, `-`/`--stdout`,
and the presentation matrix (TTY, pipes, `NO_COLOR`, `TERM=dumb`, `--json`, Windows XP/7). They do not
exist yet; the current tools are tested through CTest.
