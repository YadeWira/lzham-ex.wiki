# Benchmarks

## Silesia, single-threaded

| File | Original | Level 1 | Ratio | Compress | Decompress | Level 4 | Ratio | Compress | Decompress |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| dickens | 10,192,446 | 3,172,733 | 31.13% | 11.6 s | 99 ms | 2,845,722 | 27.92% | 16.6 s | 109 ms |
| mozilla | 51,220,480 | 14,749,328 | 28.80% | 45.1 s | 389 ms | 14,347,543 | 28.01% | 58.4 s | 343 ms |
| mr | 9,970,564 | 2,985,087 | 29.94% | 6.6 s | 83 ms | 2,866,375 | 28.75% | 11.0 s | 70 ms |
| nci | 33,553,445 | 2,135,893 | 6.37% | 14.6 s | 99 ms | 1,688,190 | 5.03% | 43.5 s | 80 ms |
| ooffice | 6,152,192 | 2,578,121 | 41.91% | 5.2 s | 67 ms | 2,546,861 | 41.40% | 5.2 s | 89 ms |
| osdb | 10,085,684 | 3,152,121 | 31.25% | 9.4 s | 82 ms | 2,987,100 | 29.62% | 10.7 s | 106 ms |
| reymont | 6,627,202 | 1,544,784 | 23.31% | 5.0 s | 41 ms | 1,349,644 | 20.37% | 9.6 s | 42 ms |
| samba | 21,606,400 | 4,282,977 | 19.82% | 11.0 s | 101 ms | 3,975,375 | 18.40% | 20.4 s | 95 ms |
| sao | 7,251,944 | 4,734,207 | 65.28% | 7.9 s | 117 ms | 4,664,512 | 64.32% | 8.4 s | 82 ms |
| webster | 41,458,703 | 9,988,922 | 24.09% | 33.3 s | 347 ms | 8,417,424 | 20.30% | 63.3 s | 415 ms |
| xml | 5,345,280 | 533,753 | 9.99% | 2.9 s | 18 ms | 493,985 | 9.24% | 3.4 s | 14 ms |
| x-ray | 8,474,240 | 4,549,095 | 53.68% | 11.7 s | 152 ms | 4,532,669 | 53.49% | 12.3 s | 137 ms |
| **Total** | 211,938,580 | 54,406,865 | 25.67% | 164.1 s (1.29 MB/s) | 1.60 s (133 MB/s) | 50,715,244 | 23.93% | 262.9 s (0.81 MB/s) | 1.58 s (134 MB/s) |

lzham-ex 1.1.1, Intel Xeon E5-2697A v4 @ 2.60 GHz (64 logical CPUs), Linux x86_64, GCC 14.2.0,
measured 2026-12-02. Dictionary 2^26 (64 MB), `lzhamtest -e -t0 -d26 -m{1,4} -v c`, one file at a time.
Compressed sizes exclude the 13-byte `LZH0` header.

## How it was measured

* `-e` (deterministic parsing) and `-t0` (no helper threads) fix the output, so the numbers are
  reproducible: the same input and parameters give the same bytes.
* Compression time is the program's "Compression-only time"; decompression time is "decompression only"
  (no init or I/O), both printed by `lzhamtest -v`.
* The input is the 12-file [Silesia corpus](http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia),
  211,938,580 bytes.
* The ratio is `compressed / original` after removing the 13-byte header; lower is better.
* This machine is shared with other work, so the numbers are a single run, not a best-of-N; treat
  differences under a few percent as noise.

## Upstream 10 GB benchmark

Upstream's own numbers, for context on the ratio/speed class. 7-Zip LZHAM 9.38, 32-bit, 64 MB dictionary,
Matt Mahoney's [10 GB benchmark](http://mattmahoney.net/dc/10gb.html):

```
LZHAM (-mx=8): 3,577,047,629  Archive Test Time:  70.652 s
LZHAM (-mx=9): 3,573,782,721  Archive Test Time:  71.292 s
LZMA  (-mx=9): 3,560,052,414  Archive Test Time: 223.050 s
7z .ZIP      : 4,681,291,655  Archive Test Time:  73.304 s
```

The LZHAM 1.0 format is identical, so the ratio class carries over; the exact numbers depend on the
input, the dictionary and the machine.

## Memory

* Decompression, buffered: `dict_size + ~34 KB`.
* Decompression, unbuffered: `~34 KB`.
* Compression, approximately
  `min(512*1024, dict_size/8) * max_probes * 6 + dict_size * 9 + 22020096` bytes, with
  `max_probes = 128` at level 4. A 64 MB dictionary needs about 982 MB.

The table of measured memory for several dictionary sizes is in [About LZHAM](About).
