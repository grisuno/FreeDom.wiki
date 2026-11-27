# include: secure_fetch

*Community 6 | 24 files | cohesion 0.64*

## Definition

This community groups 24 file(s) rooted at `tests` with dominant language c (cohesion 0.64). Central symbols: `CHECK`, `EXCLUDED`, `FP_ACCEPT_HEADER_NAV`, `FP_ACCEPT_LANGUAGE`, `FP_ACCEPT_LANGUAGE_HEADER`, `FP_SEC_FETCH_DEST_NAV`, `FP_SEC_FETCH_MODE_NAV`, `FP_SEC_FETCH_SITE_NONE`. Core file: [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/secure_fetch.c) (82 symbols). Documented purpose: libFuzzer harness for identity (spec/identity.md) and he_cdn_kind (spec/hostedit.md):.

## Files

### `tests` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/itest_secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/itest_secure_fetch.c) | c | testing | 3 | no |
| [`tests/test_anti_fp.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_anti_fp.c) | c | testing | 15 | no |
| [`tests/test_cached_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_cached_fetch.c) | c | testing | 14 | no |
| [`tests/test_hostedit.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_hostedit.c) | c | testing | 12 | no |
| [`tests/test_identity.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_identity.c) | c | testing | 12 | no |
| [`tests/test_net_guard.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_net_guard.c) | c | testing | 10 | yes |

### `include` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h) | h | utility | 35 | no |
| [`include/cached_fetch.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/cached_fetch.h) | h | infrastructure | 4 | no |
| [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/hostedit.h) | h | utility | 7 | no |
| [`include/identity.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/identity.h) | h | utility | 24 | no |
| [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/net_guard.h) | h | utility | 9 | no |
| [`include/secure_fetch.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/secure_fetch.h) | h | utility | 48 | no |

### `src` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/anti_fp.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/anti_fp.c) | c | utility | 23 | no |
| [`src/cached_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/cached_fetch.c) | c | infrastructure | 14 | no |
| [`src/hostedit.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/hostedit.c) | c | utility | 14 | no |
| [`src/identity.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/identity.c) | c | utility | 25 | no |
| [`src/net_guard.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/net_guard.c) | c | utility | 14 | yes |
| [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/secure_fetch.c) | c | utility | 82 | no |

### `fuzz` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_identity.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_identity.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_net_guard.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_net_guard.c) | c | utility | 2 | yes |

*... and 4 more files in this community.*


## Key Symbols

- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_identity.c:13`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_identity.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `private` (function, [`fuzz/fuzz_net_guard.c:3`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_net_guard.c#L3)) `* for text the binary classifier would call private (the two cannot disagree);`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_net_guard.c:15`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_net_guard.c#L15)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_ANTI_FP_H` (macro, [`include/anti_fp.h:2`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L2)) `#define FREEDOM_ANTI_FP_H`
- `FP_TIMER_RESOLUTION_MS` (macro, [`include/anti_fp.h:22`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L22)) `#define FP_TIMER_RESOLUTION_MS`
- `FP_USER_AGENT` (macro, [`include/anti_fp.h:31`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L31)) `#define FP_USER_AGENT`
- `FP_ACCEPT_LANGUAGE` (macro, [`include/anti_fp.h:33`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L33)) `#define FP_ACCEPT_LANGUAGE`
- `FP_ACCEPT_LANGUAGE_HEADER` (macro, [`include/anti_fp.h:34`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L34)) `#define FP_ACCEPT_LANGUAGE_HEADER`
- `FP_ACCEPT_HEADER_NAV` (macro, [`include/anti_fp.h:40`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L40)) `#define FP_ACCEPT_HEADER_NAV`
- `FP_SEC_FETCH_DEST_NAV` (macro, [`include/anti_fp.h:45`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L45)) `#define FP_SEC_FETCH_DEST_NAV`
- `FP_SEC_FETCH_MODE_NAV` (macro, [`include/anti_fp.h:46`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L46)) `#define FP_SEC_FETCH_MODE_NAV`
- `FP_SEC_FETCH_SITE_NONE` (macro, [`include/anti_fp.h:47`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L47)) `#define FP_SEC_FETCH_SITE_NONE`
- `FP_SEC_FETCH_USER_ON` (macro, [`include/anti_fp.h:48`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L48)) `#define FP_SEC_FETCH_USER_ON`
- `fp_timer_resolution_ms` (function, [`include/anti_fp.h:52`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L52)) `uint64_t fp_timer_resolution_ms(void);`
- `fp_coarsen_time_ms` (function, [`include/anti_fp.h:53`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L53)) `uint64_t fp_coarsen_time_ms(uint64_t raw_ms);`
- `fp_user_agent` (function, [`include/anti_fp.h:57`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L57)) `const char *fp_user_agent(void);`
- `fp_accept_language` (function, [`include/anti_fp.h:58`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L58)) `const char *fp_accept_language(void);`
- `fp_accept_language_header` (function, [`include/anti_fp.h:59`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L59)) `const char *fp_accept_language_header(void);` - #define FP_SEC_FETCH_DEST_NAV  "document" #define FP_SEC_FETCH_MODE_NAV  "navigate" #define FP_SEC_F
- `fp_timezone` (function, [`include/anti_fp.h:60`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L60)) `const char *fp_timezone(void);` - #define FP_SEC_FETCH_MODE_NAV  "navigate" #define FP_SEC_FETCH_SITE_NONE "none" #define FP_SEC_FETCH
- `fp_platform` (function, [`include/anti_fp.h:61`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L61)) `const char *fp_platform(void);` - #define FP_SEC_FETCH_SITE_NONE "none" #define FP_SEC_FETCH_USER_ON   "?1" /* --- clocks: coarse gran
- `fp_vendor` (function, [`include/anti_fp.h:62`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L62)) `const char *fp_vendor(void);` - #define FP_SEC_FETCH_USER_ON   "?1" /* --- clocks: coarse granularity against high-resolution timing
- `fp_hardware_concurrency` (function, [`include/anti_fp.h:63`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L63)) `int fp_hardware_concurrency(void);` - /* --- clocks: coarse granularity against high-resolution timing --- uint64_t fp_timer_resolution_ms
- `fp_device_memory_gb` (function, [`include/anti_fp.h:64`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L64)) `int fp_device_memory_gb(void);`
- `properties` (function, [`include/anti_fp.h:67`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L67)) `* Legacy navigator properties (Hito 30b): normalized Firefox values shared by *`
- `fp_app_code_name` (function, [`include/anti_fp.h:71`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L71)) `const char *fp_app_code_name(void);` - Legacy navigator properties (Hito 30b): normalized Firefox values shared by js_env and the network l
- `fp_product` (function, [`include/anti_fp.h:72`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L72)) `const char *fp_product(void);` - Legacy navigator properties (Hito 30b): normalized Firefox values shared by js_env and the network l
- `fp_app_name` (function, [`include/anti_fp.h:73`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L73)) `const char *fp_app_name(void);` - Legacy navigator properties (Hito 30b): normalized Firefox values shared by js_env and the network l
- `fp_product_sub` (function, [`include/anti_fp.h:74`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L74)) `const char *fp_product_sub(void);` - Legacy navigator properties (Hito 30b): normalized Firefox values shared by js_env and the network l
- `fp_oscpu` (function, [`include/anti_fp.h:75`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L75)) `const char *fp_oscpu(void);` - Legacy navigator properties (Hito 30b): normalized Firefox values shared by js_env and the network l
- `fp_build_id` (function, [`include/anti_fp.h:76`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h#L76)) `const char *fp_build_id(void);` - Legacy navigator properties (Hito 30b): normalized Firefox values shared by js_env and the network l

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 25
- Cross-boundary resolved imports (EXTRACTED): 14

## Connections

- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/identity.h.
- [EXTRACTED] depends_on community 6 <-> 5 (strength 0.9): Extracted import edge crosses communities: include/cached_fetch.h imports include/http_cache.h.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 20 file(s) lack file-level docs (e.g. [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h))? What purpose do they serve?
- What would break if the most connected file in include: secure_fetch changed?
- Should include: secure_fetch be split, given cohesion 0.64?

## Sources

- [`fuzz/fuzz_identity.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_identity.c)
- [`fuzz/fuzz_net_guard.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/fuzz/fuzz_net_guard.c)
- [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/anti_fp.h)
- [`include/cached_fetch.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/cached_fetch.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/hostedit.h)
- [`include/identity.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/identity.h)
- [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/net_guard.h)
- [`include/secure_fetch.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/secure_fetch.h)
- [`include/ws_hub.h`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/include/ws_hub.h)
- [`src/anti_fp.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/anti_fp.c)
- [`src/cached_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/cached_fetch.c)
- [`src/hostedit.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/hostedit.c)
- [`src/identity.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/identity.c)
- [`src/net_guard.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/net_guard.c)
- [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/secure_fetch.c)
- [`src/ws_hub.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/src/ws_hub.c)
- [`tests/itest_secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/itest_secure_fetch.c)
- [`tests/test_anti_fp.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_anti_fp.c)
- [`tests/test_cached_fetch.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_cached_fetch.c)
- [`tests/test_hostedit.c`](https://github.com/grisuno/FreeDom/blob/f8606f527d45a089db66b928199011da31ada307/tests/test_hostedit.c)
- *... and 4 more*
