# src: secure_fetch

*Community 4 | 45 files | cohesion 0.71*

## Definition

This community groups 45 file(s) rooted at `src` with dominant language c (cohesion 0.71). Central symbols: `BROWSER_CLOSED_MAX`, `BROWSER_STATUS_DURATION_MS`, `BROWSER_STATUS_MAX`, `BROWSER_URL_MAX`, `CHECK`, `EXCLUDED`, `FP_ACCEPT_LANGUAGE`, `FP_ACCEPT_LANGUAGE_HEADER`. Core file: [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/secure_fetch.c) (91 symbols). Documented purpose: libFuzzer harness for identity (spec/identity.md) and he_cdn_kind (spec/hostedit.md):.

## Files

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/about_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/about_page.c) | c | presentation | 6 | no |
| [`src/anti_fp.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/anti_fp.c) | c | utility | 23 | no |
| [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/browser.c) | c | utility | 51 | no |
| [`src/cached_fetch.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/cached_fetch.c) | c | infrastructure | 14 | no |
| [`src/hostedit.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/hostedit.c) | c | utility | 14 | no |

### `include` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h) | h | presentation | 4 | no |
| [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h) | h | utility | 30 | no |
| [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/browser.h) | h | utility | 28 | no |
| [`include/cached_fetch.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/cached_fetch.h) | h | infrastructure | 4 | no |
| [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/hostedit.h) | h | utility | 7 | no |

### `tests` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/itest_secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/itest_secure_fetch.c) | c | testing | 3 | no |
| [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/test_about_page.c) | c | testing | 5 | yes |
| [`tests/test_anti_fp.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/test_anti_fp.c) | c | testing | 15 | no |
| [`tests/test_browser.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/test_browser.c) | c | testing | 28 | no |
| [`tests/test_cached_fetch.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/test_cached_fetch.c) | c | testing | 14 | no |

### `fuzz` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c) | c | utility | 9 | no |
| [`fuzz/fuzz_identity.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_identity.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_net_guard.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_net_guard.c) | c | utility | 2 | yes |
| [`fuzz/fuzz_settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_settings_page.c) | c | presentation | 1 | yes |
| [`fuzz/fuzz_wire_identity.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_wire_identity.c) | c | utility | 2 | yes |

*... and 25 more files in this community.*


## Key Symbols

- `_POSIX_C_SOURCE` (macro, [`fuzz/fuzz_browser.c:8`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L8)) `#define _POSIX_C_SOURCE`
- `SNAP_MAX` (macro, [`fuzz/fuzz_browser.c:17`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L17)) `#define SNAP_MAX`
- `pos` (type_alias, [`fuzz/fuzz_browser.c:18`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L18)) `typedef struct snap { size_t n, pos;` - define SNAP_MAX 512
- `snap` (struct, [`fuzz/fuzz_browser.c:19`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L19))
- `snap_free` (function, [`fuzz/fuzz_browser.c:25`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L25)) `static void snap_free(snap *s)`
- `snap_take` (function, [`fuzz/fuzz_browser.c:30`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L30)) `static void snap_take(snap *s, const browser_state *bs)`
- `snap_check` (function, [`fuzz/fuzz_browser.c:41`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L41)) `static void snap_check(const snap *s, const browser_state *bs)`
- `invariants` (function, [`fuzz/fuzz_browser.c:48`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L48)) `static void invariants(const browser_state *bs)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_browser.c:53`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c#L53)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_identity.c:13`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_identity.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `private` (function, [`fuzz/fuzz_net_guard.c:3`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_net_guard.c#L3)) `* for text the binary classifier would call private (the two cannot disagree);`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_net_guard.c:15`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_net_guard.c#L15)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_settings_page.c:18`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_settings_page.c#L18)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `MAXH` (macro, [`fuzz/fuzz_wire_identity.c:10`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_wire_identity.c#L10)) `#define MAXH`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_wire_identity.c:12`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_wire_identity.c#L12)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_ABOUT_PAGE_H` (macro, [`include/about_page.h:2`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h#L2)) `#define FREEDOM_ABOUT_PAGE_H`
- `ab_page` (enum, [`include/about_page.h:14`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h#L14))
- `ab_query_len` (function, [`include/about_page.h:28`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h#L28)) `unsigned long ab_query_len(const char *query);` - Classifies url (case-insensitive name). The name may be followed only by the end, "?query" or "#frag
- `ab_canonical` (function, [`include/about_page.h:31`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h#L31)) `const char *ab_canonical(ab_page p);` - Classifies url (case-insensitive name). The name may be followed only by the end, "?query" or "#frag
- `FREEDOM_ANTI_FP_H` (macro, [`include/anti_fp.h:2`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L2)) `#define FREEDOM_ANTI_FP_H`
- `FP_TIMER_RESOLUTION_MS` (macro, [`include/anti_fp.h:22`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L22)) `#define FP_TIMER_RESOLUTION_MS`
- `FP_USER_AGENT` (macro, [`include/anti_fp.h:31`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L31)) `#define FP_USER_AGENT`
- `FP_ACCEPT_LANGUAGE` (macro, [`include/anti_fp.h:33`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L33)) `#define FP_ACCEPT_LANGUAGE`
- `FP_ACCEPT_LANGUAGE_HEADER` (macro, [`include/anti_fp.h:34`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L34)) `#define FP_ACCEPT_LANGUAGE_HEADER`
- `fp_timer_resolution_ms` (function, [`include/anti_fp.h:38`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L38)) `uint64_t fp_timer_resolution_ms(void);`
- `fp_coarsen_time_ms` (function, [`include/anti_fp.h:39`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L39)) `uint64_t fp_coarsen_time_ms(uint64_t raw_ms);`
- `fp_user_agent` (function, [`include/anti_fp.h:43`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L43)) `const char *fp_user_agent(void);`
- `fp_accept_language` (function, [`include/anti_fp.h:44`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L44)) `const char *fp_accept_language(void);`
- `fp_accept_language_header` (function, [`include/anti_fp.h:45`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L45)) `const char *fp_accept_language_header(void);` - #define FP_USER_AGENT \ "Mozilla/5.0 (X11; Linux x86_64; rv:153.0) Gecko/20100101 Firefox/153.0" #de
- `fp_timezone` (function, [`include/anti_fp.h:46`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h#L46)) `const char *fp_timezone(void);` - "Mozilla/5.0 (X11; Linux x86_64; rv:153.0) Gecko/20100101 Firefox/153.0" #define FP_ACCEPT_LANGUAGE

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 46
- Cross-boundary resolved imports (EXTRACTED): 19

## Connections

- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/browser.h.

## Risks

- [layer strict] [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/test_about_page.c) (testing) -> [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h) (presentation)
- [layer strict] [`tests/test_settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/tests/test_settings_page.c) (testing) -> [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/settings_page.h) (presentation)

## Open Questions

- Why do 30 file(s) lack file-level docs (e.g. [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c))? What purpose do they serve?
- What would break if the most connected file in src: secure_fetch changed?
- Should src: secure_fetch be split, given cohesion 0.71?

## Sources

- [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_browser.c)
- [`fuzz/fuzz_identity.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_identity.c)
- [`fuzz/fuzz_net_guard.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_net_guard.c)
- [`fuzz/fuzz_settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_settings_page.c)
- [`fuzz/fuzz_wire_identity.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/fuzz/fuzz_wire_identity.c)
- [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/about_page.h)
- [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/anti_fp.h)
- [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/browser.h)
- [`include/cached_fetch.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/cached_fetch.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/hostedit.h)
- [`include/identity.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/identity.h)
- [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/net_guard.h)
- [`include/secure_fetch.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/secure_fetch.h)
- [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/settings_page.h)
- [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/wire_identity.h)
- [`include/wire_tls.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/wire_tls.h)
- [`include/ws_hub.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/ws_hub.h)
- [`include/xfer_loop.h`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/include/xfer_loop.h)
- [`src/about_page.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/about_page.c)
- [`src/anti_fp.c`](https://github.com/grisuno/FreeDom/blob/4f2d7db1093eaf34b12e30b5201d5071008faf2b/src/anti_fp.c)
- *... and 25 more*
