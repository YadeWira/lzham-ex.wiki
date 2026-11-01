# Downstream

Projects that ship `lzham-ex` and the verification they run. This is where the compatibility claims in
[[Home]] stop being theoretical.

## zpaq-std 2.1.1

* Project: <https://github.com/YadeWira/zpaq-std> — release
  [v2.1.1](https://github.com/YadeWira/zpaq-std/releases/tag/v2.1.1)
* **lzham-ex version: v1.1.0, commit `3421b10`, tarball sha256 `f0dfc5ae…a80dd6`** (vendored unchanged in
  `compressors/lzham`).

Integration:

* The sources are vendored in-tree (`compressors/lzham`), compiled with `-fno-strict-aliasing`; no library and
  no DLL.
* It uses the memory API only (`lzham_compress_memory()` / `lzham_decompress_memory()`) with
  `m_dict_size_log2 = 20` and `m_max_helper_threads = 0`, so the output does not depend on thread scheduling.
  Levels map 1:1 to `LZHAM_COMP_LEVEL_FASTEST` … `UBER`.
* `-ma:lzh` writes LZHAM 1.0 streams under the block label **`lzh10`**, decoded by **`ZPAQLZHAM10`**, a ZPAQL
  implementation of the format written against `tools/lzham_ref.py` and the decoder sources.
* Archives written by zpaq-std 1.5.1 and older use the pre-1.0 alpha format (`0x1008`); they stay readable
  through the ZPAQL decoder those versions already shipped. The two formats never mix inside one archive.

Verification reported by the zpaq-std maintainer:

* **2.1.1 (lzham-ex 1.1.0)**: `-ma:lzh` levels 1-4 over 8 corpus sets produce archives **byte-identical to
  2.1.0** (lzham-ex 1.0.2) on Linux x64, x86 and arm64 and on Windows x64 and x86, and they extract both
  natively and with zpaq 7.15.
* **1.6.0 (lzham-ex 1.0.2)**: 400 streams from lzham-ex (100 corpus files up to 12 MB × levels 1-4) decode
  identically with `ZPAQLZHAM10`; new archives extract identically with zpaq 7.15, zpaqfranz, zpaq-std 1.5.1
  and 1.6.0, and 1.5.1 archives are read by 1.6.0; full test battery, Windows 7 x64 and x86.
* Compressed size against the old alpha format on the same corpus: **0.07% smaller at level 1, 0.59% larger at
  level 4** (the alpha selected literals with 64 previous-byte contexts; v1.0 uses one literal table). See
  [`docs/legacy-0x1008.md`](https://github.com/YadeWira/lzham-ex/blob/master/docs/legacy-0x1008.md).

## Adding yours

Open an issue with the `lzham-ex` version/commit you ship and what you verify, and it gets listed here.
