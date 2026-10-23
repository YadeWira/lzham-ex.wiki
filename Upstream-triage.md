# Upstream triage

Upstream (`richgel999/lzham_codec`) has 26 open issues and 12 open pull requests, the newest from 2022, and no
maintainer activity since January 2022. This fork does not merge them; it reviews each one and records the
outcome.

The full table lives in the repository: [`docs/upstream.md`](https://github.com/YadeWira/lzham-ex/blob/master/docs/upstream.md).

## Summary

**Pull requests used as reference (none merged verbatim):**

* **#30** - `LZHAM_UINT*_MAX` constants instead of `UINT*_MAX`: adopted, this is what makes the build work with
  current GCC/Clang.
* **#34** / **#33** - the `<stdint.h>` build failure: adopted as a diagnosis, solved at the source instead of
  adding includes to individual files.
* **#35** - CMake modernization, `__builtin_debugtrap`, `snprintf` in the test app: adopted in part. Its ARM
  `yield` hunk is dead code (it sits in a branch that never compiles on ARM) and its `os_unfair_lock` change
  replaces a class that is never instantiated.
* **#31** - `yield` on AArch64: concept adopted, reimplemented through `LZHAM_CPU_*` macros.
* **#8** - macOS fixes: adopted (`__is_pod`, no MSVC inline asm).

**Issues fixed in 1.0.1:** #13, #14, #18, #19, #22 (see [[Release notes 1.0.1]]).

**Not applicable or out of scope:** #11 (AES encryption), #12 (purpose of the zlib API), #15 (directory
compression), #21 (header macro hygiene), #23 (seekability). #32 ("create a new release") is what this fork
does.

**Still open:** nothing blocking; the remaining upstream reports are either fixed, unreproducible on current
toolchains (#5, MinGW 4.8), or feature requests.
