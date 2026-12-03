# About LZHAM

LZHAM is a lossless (LZ based) data compression codec optimized for particularly fast decompression at very
high compression ratios, with a zlib-compatible API. It was developed over a period of three years by Richard
Geldreich, and alpha versions shipped in many products.

LZHAM's decompressor is slower than zlib's but generally much faster than LZMA's, with a compression ratio
typically within a few percent of LZMA's and sometimes better. The compressor is intended for offline use, but
it is tested alongside the decompressor on mobile devices and is usable on the faster settings.

LZHAM's decompressor has a higher initialization cost than LZMA, so the threshold where LZHAM is typically
faster than LZMA is between 1000 and 13,000 *compressed* bytes, depending on the platform. It is not a good
small-block compressor: it likes large (10 KB - 15 KB minimum) blocks.

LZHAM has simple support for patch files (delta compression), but that is a side benefit of its design, not its
primary use case. Internally it supports LZ matches up to ~64 KB and very large dictionaries (up to 0.5 GB).

LZHAM may be valuable to you if you compress data offline and distribute it to many customers, care about
read/download times, and decompression speed / low CPU and power use are important.

## Comparing it to other libraries

There is no single compression algorithm that perfectly suits all use cases. LZ4 and LZHAM are tools at
completely opposite ends of the spectrum:

* **LZ4**: a symmetrical codec with very fast compression and decompression but very low ratios (typically less
  than even zlib's). It trades a large amount of compression ratio for very fast overall throughput.
  Usage example: read LZMA/LZHAM-compressed data from the network, decompress it, then cache it locally on disk
  with LZ4 to reduce disk usage and future loading times.
* **LZHAM**: a very asymmetrical codec with slow compression but a competitive (LZMA-like) ratio and reasonably
  fast decompression (slower than zlib, faster than LZMA). It trades compression throughput for a very high
  ratio and higher decompression throughput relative to other codecs in its ratio class.
  Usage example: compress your product's data once on a build server, distribute it over slow media, and
  decompress it on the end user's device.

## 10 GB benchmark

These are upstream's numbers; the fork's measured Silesia ratio and speed are in [Benchmarks](Benchmarks).

Results with 7zip-LZHAM 9.38 32-bit (64 MB dictionary) on
[Matt Mahoney's 10 GB benchmark](http://mattmahoney.net/dc/10gb.html):

```
LZHAM (-mx=8): 3,577,047,629  Archive Test Time:  70.652 s
LZHAM (-mx=9): 3,573,782,721  Archive Test Time:  71.292 s
LZMA  (-mx=9): 3,560,052,414  Archive Test Time: 223.050 s
7z .ZIP      : 4,681,291,655  Archive Test Time:  73.304 s
```

## How much memory does it need?

Decompression is easy to compute:

* Buffered mode: `decomp_mem = dict_size + ~34 KB` for work tables.
* Unbuffered mode: `decomp_mem = ~34 KB`.

The compressor needs more, depending mostly on the compression level and the dictionary size. It is
approximately (with `max_probes = 128`, as at level `-m4`):

```
comp_mem = min(512*1024, dict_size/8) * max_probes * 6 + dict_size * 9 + 22020096
```

Compression memory usage examples from the Windows `lzhamtest_x64` (the formula is rough for small
dictionaries):

| Dictionary | Memory |
|---|---|
| 32 KB | 11 MB |
| 128 KB | 21 MB |
| 512 KB | 63 MB |
| 1 MB | 118 MB |
| 8 MB | 478 MB |
| 64 MB | 982 MB |
| 128 MB | 1558 MB |
| 256 MB | 2710 MB |
| 512 MB | 5014 MB |

## More reading

* Profiling LZHAM against LZMA: <http://richg42.blogspot.com>
* Independent benchmarks of the alpha versions:
  <http://heartofcomp.altervista.org/MOC/MOCADE.htm>, <http://mattmahoney.net/dc/text.html>
* LZHAM in 7-Zip as a custom codec plugin:
  <http://richg42.blogspot.com/2015/02/lzham-10-integrated-into-7zip-command.html>
* The pre-1.0 alpha: <https://github.com/richgel999/lzham_alpha>
* The experimental upstream branch (better compression, same bitstream):
  <https://github.com/richgel999/lzham_codec_devel>

## Special thanks

Thanks to everyone at the [encode.ru](http://encode.ru) forums: I read them as a lurker before working on
LZHAM and studied every LZ-related post I could find, especially anything about LZ optimal parsing. LZHAM was
my way of learning how to implement optimal parsing.

Also, thanks to Igor Pavlov, the original creator of LZMA and 7-Zip, for advancing the state of the art in LZ
compression.
