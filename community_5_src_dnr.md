# src: dnr

*Community 5 | 44 files | cohesion 0.66*

## Definition

This community groups 44 file(s) rooted at `src` with dominant language c (cohesion 0.66). Central symbols: `ACCEPT_DOC`, `ACCEPT_FONT`, `ACCEPT_IMAGE`, `ACCEPT_MEDIA`, `DNR_HOST_MAX`, `DNR_MAX_DOMAIN_ENTRIES`, `DNR_MAX_EXTS`, `DNR_MAX_EXT_PATH`. Core file: [`src/dnr.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/dnr.c) (57 symbols). Documented purpose: libFuzzer harness for hls (spec/hls.md): hostile playlist text, hostile.

## Files

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/dnr.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/dnr.c) | c | utility | 57 | yes |
| [`src/ext_host.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/ext_host.c) | c | utility | 15 | no |
| [`src/ext_msg.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/ext_msg.c) | c | utility | 17 | no |
| [`src/frame_host.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/frame_host.c) | c | utility | 54 | no |
| [`src/hls.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/hls.c) | c | utility | 20 | no |

### `include` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/dnr.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h) | h | utility | 17 | no |
| [`include/ext_host.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/ext_host.h) | h | utility | 12 | no |
| [`include/ext_msg.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/ext_msg.h) | h | utility | 27 | no |
| [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/hls.h) | h | utility | 11 | no |
| [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/json_lite.h) | h | utility | 21 | no |

### `tests` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_dnr.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/tests/test_dnr.c) | c | testing | 9 | no |
| [`tests/test_ext_msg.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/tests/test_ext_msg.c) | c | testing | 5 | no |
| [`tests/test_hls.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/tests/test_hls.c) | c | testing | 25 | no |
| [`tests/test_json_lite.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/tests/test_json_lite.c) | c | testing | 8 | no |
| [`tests/test_req_meta.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/tests/test_req_meta.c) | c | testing | 8 | yes |

### `fuzz` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_dnr.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c) | c | utility | 4 | no |
| [`fuzz/fuzz_ext_msg.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_ext_msg.c) | c | utility | 4 | no |
| [`fuzz/fuzz_hls.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_hls.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_json_lite.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_json_lite.c) | c | utility | 1 | no |
| [`fuzz/fuzz_req_meta.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_req_meta.c) | c | utility | 2 | yes |

*... and 24 more files in this community.*


## Key Symbols

- `lo` (function, [`fuzz/fuzz_dnr.c:17`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c#L17)) `static unsigned char lo(unsigned char c)`
- `ref_glob` (function, [`fuzz/fuzz_dnr.c:20`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c#L20)) `static int ref_glob(const char *b, size_t m, const char *u, size_t s0, size_t n,` - #include <stddef.h> #include <stdint.h> #include <stdlib.h> #include <string.h> #include "dnr.h" sta
- `ref_match` (function, [`fuzz/fuzz_dnr.c:38`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c#L38)) `static int ref_match(const char *f, const char *u)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_dnr.c:62`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c#L62)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `shadow` (struct, [`fuzz/fuzz_ext_msg.c:14`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_ext_msg.c#L14))
- `find` (function, [`fuzz/fuzz_ext_msg.c:18`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_ext_msg.c#L18)) `static shadow *find(uint64_t id)`
- `live` (function, [`fuzz/fuzz_ext_msg.c:23`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_ext_msg.c#L23)) `static size_t live(void)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_ext_msg.c:25`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_ext_msg.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_hls.c:13`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_hls.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_json_lite.c:28`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_json_lite.c#L28)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `check_value` (function, [`fuzz/fuzz_req_meta.c:10`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_req_meta.c#L10)) `static void check_value(const char *v)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_req_meta.c:19`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_req_meta.c#L19)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `ref_glob` (function, [`fuzz/fuzz_webext.c:17`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_webext.c#L17)) `static int ref_glob(const char *p, const char *s)` - 0 manifest (every kept path is safe, lists are bounded), 1 match pattern + URL (the fragment never c
- `cstr` (function, [`fuzz/fuzz_webext.c:31`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_webext.c#L31)) `static char *cstr(const uint8_t *d, size_t n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webext.c:40`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_webext.c#L40)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_DNR_H` (macro, [`include/dnr.h:2`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L2)) `#define FREEDOM_DNR_H`
- `DNR_MAX_RULES` (macro, [`include/dnr.h:16`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L16)) `#define DNR_MAX_RULES`
- `DNR_MAX_FILTER` (macro, [`include/dnr.h:17`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L17)) `#define DNR_MAX_FILTER`
- `DNR_MAX_DOMAIN_ENTRIES` (macro, [`include/dnr.h:18`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L18)) `#define DNR_MAX_DOMAIN_ENTRIES`
- `DNR_MAX_EXT_PATH` (macro, [`include/dnr.h:19`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L19)) `#define DNR_MAX_EXT_PATH`
- `dnr_engine` (type_alias, [`include/dnr.h:28`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L28)) `typedef struct dnr_engine dnr_engine;`
- `dnr_request` (struct, [`include/dnr.h:31`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L31))
- `verdict` (type_alias, [`include/dnr.h:37`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L37)) `typedef struct dnr_result { dnr_verdict verdict;`
- `dnr_result` (struct, [`include/dnr.h:38`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L38))
- `dnr_new` (function, [`include/dnr.h:45`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L45)) `dnr_engine *dnr_new(void);`
- `exceeded` (function, [`include/dnr.h:50`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L50)) `* file is not a JSON array or a bound would be exceeded (nothing of it is kept t`
- `dnr_finish` (function, [`include/dnr.h:54`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L54)) `int dnr_finish(dnr_engine *e);` - Adds one rule-resource file (a JSON array of rules) of extension ext (0-based, the load order). Rule
- `dnr_rule_count` (function, [`include/dnr.h:56`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L56)) `size_t dnr_rule_count(const dnr_engine *e);`
- `dnr_redirect_paths` (function, [`include/dnr.h:64`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L64)) `size_t dnr_redirect_paths(const dnr_engine *e, int ext, const char **out, size_t` - The distinct redirect paths of extension ext, at most cap of them, into out (pointers into * the eng
- `dnr_url_filter_match` (function, [`include/dnr.h:70`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h#L70)) `int dnr_url_filter_match(const char *filter, int case_sensitive, const char *url` - The distinct redirect paths of extension ext, at most cap of them, into out (pointers into * the eng

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 53
- Cross-boundary resolved imports (EXTRACTED): 27

## Connections

- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/webext_store.h.

## Risks

- [layer strict] [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/data_url.h) (data_access)

## Open Questions

- Why do 34 file(s) lack file-level docs (e.g. [`fuzz/fuzz_dnr.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c))? What purpose do they serve?
- What would break if the most connected file in src: dnr changed?
- Should src: dnr be split, given cohesion 0.66?

## Sources

- [`fuzz/fuzz_dnr.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_dnr.c)
- [`fuzz/fuzz_ext_msg.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_ext_msg.c)
- [`fuzz/fuzz_hls.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_hls.c)
- [`fuzz/fuzz_json_lite.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_json_lite.c)
- [`fuzz/fuzz_req_meta.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_req_meta.c)
- [`fuzz/fuzz_request_headers.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_request_headers.c)
- [`fuzz/fuzz_webext.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_webext.c)
- [`fuzz/fuzz_zip_read.c`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/fuzz/fuzz_zip_read.c)
- [`include/dnr.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/dnr.h)
- [`include/ext_host.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/ext_host.h)
- [`include/ext_msg.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/ext_msg.h)
- [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/hls.h)
- [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/json_lite.h)
- [`include/psl_data.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/psl_data.h)
- [`include/req_meta.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/req_meta.h)
- [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/request_policy.h)
- [`include/video_pick.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/video_pick.h)
- [`include/video_scan.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/video_scan.h)
- [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/webext.h)
- [`include/webext_store.h`](https://github.com/grisuno/FreeDom/blob/d1ef0d2788ec377f0ac89a7ad880aa4628c0f512/include/webext_store.h)
- *... and 24 more*
