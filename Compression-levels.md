# Compression levels

LZHAM has five compression levels. They change the parser and the match search; the format and the
decoder are the same for all of them.

| Level | Name (`lzhamtest -m`) | Parser | Notes |
|---|---|---|---|
| 0 | fastest | greedy | Fastest compression, largest output |
| 1 | faster | near-optimal | |
| 2 | default | near-optimal | |
| 3 | better | near-optimal | |
| 4 | uber | near-optimal | Slowest, smallest output; also the default of `lzhamtest` |

The level affects compression only. A stream compressed at level 0 decodes with the same decoder and the
same parameters as one compressed at level 4.

## Dictionary size

The dictionary is set with `-d[15-29]` (`m_dict_size_log2` in the API). The defaults are 26 (64 MB) on
x86 and 28 (256 MB) on x64 in `lzhamtest`; the API uses 26 when `m_dict_size_log2 = 0`. On 32-bit targets
the maximum is 26, which is why 26 is the portable default: a stream written with it can be decoded
everywhere.

A larger dictionary usually improves the ratio on large files, at the cost of memory and initialization
time. Use the smallest dictionary that makes sense for the data; do not use 128 MB for a 15 KB file.

## Other knobs

| Option | `lzhamtest` | Effect |
|---|---|---|
| Extreme parsing | `-x` | Up to ~4% better ratio, much slower; uber only |
| Tradeoff decompression rate | `-o` | Higher ratio, decompression up to ~30% slower |
| Table update rate | `-h[0-N]` | Higher = faster decompression, lower ratio; must match on decompression |
| Deterministic parsing | `-e` | Reproducible bytes, slightly better ratio, less scalability |
| Helper threads | `-t[0-64]` | More threads = faster compression; output can vary unless `-e` |

## Measured

Silesia, dictionary 26, single-threaded, deterministic parsing, lzham-ex 1.1.1 (level 0, 2 and 3 were not
measured):

| Level | Ratio | Compress | Decompress |
|---|---:|---:|---:|
| 1 | 25.67% | 1.29 MB/s | 133 MB/s |
| 4 | 23.93% | 0.81 MB/s | 134 MB/s |

Level 1 is about 1.6x faster than level 4 for an output about 7% larger; level 4 is the choice when ratio
matters more than compression time. The per-file table and the method are in [Benchmarks](Benchmarks).

## Memory

Compression memory grows with the dictionary and the level. The formula and a table are in
[About LZHAM](About). Decompression needs the dictionary plus about 34 KB (buffered) or about 34 KB
(unbuffered).
