# src: ext_api

*Community 5 | 44 files | cohesion 0.66*

## Definition

This community groups 44 file(s) rooted at `src` with dominant language c (cohesion 0.66). Central symbols: `ACCEPT_DOC`, `ACCEPT_FONT`, `ACCEPT_IMAGE`, `ACCEPT_MEDIA`, `DNR_HOST_MAX`, `DNR_MAX_DOMAIN_ENTRIES`, `DNR_MAX_EXTS`, `DNR_MAX_EXT_PATH`. Core file: [`src/ext_api.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/src/ext_api.c) (73 symbols). Documented purpose: Request metadata (spec/req_meta.md) over two hostile URLs. Oracle: what is written is one header.

## Files

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/dnr.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/src/dnr.c) | c | utility | 58 | yes |
| [`src/dnr_regex.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/src/dnr_regex.c) | c | utility | 50 | no |
| [`src/ext_api.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/src/ext_api.c) | c | presentation | 73 | no |
| [`src/ext_host.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/src/ext_host.c) | c | utility | 14 | no |
| [`src/ext_msg.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/src/ext_msg.c) | c | utility | 23 | no |

### `include` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/dnr.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h) | h | utility | 17 | no |
| [`include/dnr_regex.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr_regex.h) | h | utility | 10 | no |
| [`include/ext_api.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_api.h) | h | presentation | 28 | no |
| [`include/ext_host.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_host.h) | h | utility | 12 | no |
| [`include/ext_msg.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_msg.h) | h | utility | 33 | no |

### `tests` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_dnr.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/tests/test_dnr.c) | c | testing | 10 | no |
| [`tests/test_dnr_regex.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/tests/test_dnr_regex.c) | c | testing | 6 | no |
| [`tests/test_ext_api.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/tests/test_ext_api.c) | c | testing | 12 | no |
| [`tests/test_ext_msg.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/tests/test_ext_msg.c) | c | testing | 8 | no |
| [`tests/test_json_lite.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/tests/test_json_lite.c) | c | testing | 8 | no |

### `fuzz` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_dnr.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c) | c | utility | 4 | no |
| [`fuzz/fuzz_dnr_regex.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr_regex.c) | c | utility | 0 | no |
| [`fuzz/fuzz_ext_api.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_api.c) | c | presentation | 3 | no |
| [`fuzz/fuzz_ext_msg.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c) | c | utility | 8 | no |
| [`fuzz/fuzz_json_lite.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_json_lite.c) | c | utility | 1 | no |

*... and 24 more files in this community.*


## Key Symbols

- `lo` (function, [`fuzz/fuzz_dnr.c:17`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c#L17)) `static unsigned char lo(unsigned char c)`
- `ref_glob` (function, [`fuzz/fuzz_dnr.c:20`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c#L20)) `static int ref_glob(const char *b, size_t m, const char *u, size_t s0, size_t n,` - #include <stddef.h> #include <stdint.h> #include <stdlib.h> #include <string.h> #include "dnr.h" sta
- `ref_match` (function, [`fuzz/fuzz_dnr.c:38`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c#L38)) `static int ref_match(const char *f, const char *u)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_dnr.c:62`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c#L62)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `kv` (struct, [`fuzz/fuzz_ext_api.c:24`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_api.c#L24))
- `run` (function, [`fuzz/fuzz_ext_api.c:28`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_api.c#L28)) `static char *run(xa_state *s, const char *c)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_ext_api.c:45`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_api.c#L45)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `shadow` (struct, [`fuzz/fuzz_ext_msg.c:14`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L14))
- `find` (function, [`fuzz/fuzz_ext_msg.c:18`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L18)) `static shadow *find(uint64_t id)`
- `live` (function, [`fuzz/fuzz_ext_msg.c:23`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L23)) `static size_t live(void)`
- `pshadow` (struct, [`fuzz/fuzz_ext_msg.c:26`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L26)) - #include "ext_msg.h" typedef struct { uint64_t id, local; uint32_t from, to; uint16_t ext; int open;
- `pwin` (function, [`fuzz/fuzz_ext_msg.c:30`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L30)) `static pshadow *pwin(uint32_t uid, uint16_t ext, uint64_t local)`
- `pbg` (function, [`fuzz/fuzz_ext_msg.c:35`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L35)) `static pshadow *pbg(uint16_t ext, uint64_t id)`
- `plive` (function, [`fuzz/fuzz_ext_msg.c:40`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L40)) `static size_t plive(void)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_ext_msg.c:42`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c#L42)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_json_lite.c:28`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_json_lite.c#L28)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `check_value` (function, [`fuzz/fuzz_req_meta.c:10`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_req_meta.c#L10)) `static void check_value(const char *v)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_req_meta.c:19`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_req_meta.c#L19)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `ref_glob` (function, [`fuzz/fuzz_webext.c:18`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_webext.c#L18)) `static int ref_glob(const char *p, const char *s)` - 1 match pattern + URL (the fragment never changes the verdict), 2 glob vs a recursive reference matc
- `cstr` (function, [`fuzz/fuzz_webext.c:32`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_webext.c#L32)) `static char *cstr(const uint8_t *d, size_t n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webext.c:41`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_webext.c#L41)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_DNR_H` (macro, [`include/dnr.h:2`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L2)) `#define FREEDOM_DNR_H`
- `DNR_MAX_RULES` (macro, [`include/dnr.h:16`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L16)) `#define DNR_MAX_RULES`
- `DNR_MAX_FILTER` (macro, [`include/dnr.h:17`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L17)) `#define DNR_MAX_FILTER`
- `DNR_MAX_DOMAIN_ENTRIES` (macro, [`include/dnr.h:18`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L18)) `#define DNR_MAX_DOMAIN_ENTRIES`
- `DNR_MAX_EXT_PATH` (macro, [`include/dnr.h:19`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L19)) `#define DNR_MAX_EXT_PATH`
- `dnr_engine` (type_alias, [`include/dnr.h:28`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L28)) `typedef struct dnr_engine dnr_engine;`
- `dnr_request` (struct, [`include/dnr.h:31`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L31))
- `verdict` (type_alias, [`include/dnr.h:37`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L37)) `typedef struct dnr_result { dnr_verdict verdict;`
- `dnr_result` (struct, [`include/dnr.h:38`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h#L38))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 57
- Cross-boundary resolved imports (EXTRACTED): 29

## Connections

- [EXTRACTED] depends_on community 5 <-> 2 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_ext_api.c imports include/css.h.

## Risks

- [layer strict] [`tests/test_ext_api.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/tests/test_ext_api.c) (testing) -> [`include/ext_api.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_api.h) (presentation)

## Open Questions

- Why do 35 file(s) lack file-level docs (e.g. [`fuzz/fuzz_dnr.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c))? What purpose do they serve?
- What would break if the most connected file in src: ext_api changed?
- Should src: ext_api be split, given cohesion 0.66?

## Sources

- [`fuzz/fuzz_dnr.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr.c)
- [`fuzz/fuzz_dnr_regex.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_dnr_regex.c)
- [`fuzz/fuzz_ext_api.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_api.c)
- [`fuzz/fuzz_ext_msg.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_ext_msg.c)
- [`fuzz/fuzz_json_lite.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_json_lite.c)
- [`fuzz/fuzz_req_meta.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_req_meta.c)
- [`fuzz/fuzz_webext.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_webext.c)
- [`fuzz/fuzz_zip_read.c`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/fuzz/fuzz_zip_read.c)
- [`include/dnr.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr.h)
- [`include/dnr_regex.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/dnr_regex.h)
- [`include/ext_api.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_api.h)
- [`include/ext_host.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_host.h)
- [`include/ext_msg.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/ext_msg.h)
- [`include/js_ext.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/js_ext.h)
- [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/json_lite.h)
- [`include/req_meta.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/req_meta.h)
- [`include/video_pick.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/video_pick.h)
- [`include/video_scan.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/video_scan.h)
- [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/webext.h)
- [`include/webext_store.h`](https://github.com/grisuno/FreeDom/blob/6fdcaacf6a2384e5275c8e0f1ad5ceceda5f9154/include/webext_store.h)
- *... and 24 more*
