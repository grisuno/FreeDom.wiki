# src: tab_internal

*Community 0 | 84 files | cohesion 0.70*

## Definition

This community groups 84 file(s) rooted at `src` with dominant language c (cohesion 0.70). Central symbols: `ANC_MAX_FRAGMENT`, `ANC_MAX_HANDLES`, `CHANGE`, `CHECK`, `CI_COND_MAX`, `CI_LM_ALL`, `CI_LM_SKIP`, `CI_LM_WRAP`. Core file: [`tests/test_js_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_js_dom.c) (310 symbols). Documented purpose: Fuzzer for anchor (spec/anchor.md) and url_split_location: a hostile document x a.

## Files

### `src` (34 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/anchor.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/anchor.c) | c | utility | 11 | yes |
| [`src/css_import.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/css_import.c) | c | utility | 19 | yes |
| [`src/html_parse.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/html_parse.c) | c | utility | 31 | no |
| [`src/js_custom_elements.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/js_custom_elements.c) | c | utility | 1 | no |
| [`src/js_custom_elements.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/js_custom_elements.h) | h | utility | 2 | yes |

### `include` (25 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/anchor.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/anchor.h) | h | utility | 9 | no |
| [`include/css_import.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/css_import.h) | h | utility | 17 | no |
| [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/dom.h) | h | utility | 35 | no |
| [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/html_parse.h) | h | utility | 26 | no |
| [`include/js_canvas.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_canvas.h) | h | utility | 3 | no |

### `tests` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_anchor.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_anchor.c) | c | testing | 16 | yes |
| [`tests/test_css_import.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_css_import.c) | c | testing | 23 | yes |
| [`tests/test_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_dom.c) | c | testing | 48 | no |
| [`tests/test_html_parse.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_html_parse.c) | c | testing | 26 | no |
| [`tests/test_js_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_js_dom.c) | c | testing | 310 | no |

### `fuzz` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_anchor.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_anchor.c) | c | utility | 3 | yes |
| [`fuzz/fuzz_css_import.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_css_import.c) | c | utility | 4 | yes |
| [`fuzz/fuzz_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_dom.c) | c | utility | 2 | no |
| [`fuzz/fuzz_html_parse.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_html_parse.c) | c | utility | 0 | no |
| [`fuzz/fuzz_js_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_dom.c) | c | utility | 3 | no |

*... and 64 more files in this community.*


## Key Symbols

- `check_decode` (function, [`fuzz/fuzz_anchor.c:15`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_anchor.c#L15)) `static void check_decode(const char *frag)`
- `check_location` (function, [`fuzz/fuzz_anchor.c:23`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_anchor.c#L23)) `static void check_location(const char *frag)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_anchor.c:37`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_anchor.c#L37)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fz_out` (struct, [`fuzz/fuzz_css_import.c:13`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_css_import.c#L13))
- `fz_emit` (function, [`fuzz/fuzz_css_import.c:15`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_css_import.c#L15)) `static int fz_emit(void *ctx, const char *s, size_t n)`
- `fz_resolve` (function, [`fuzz/fuzz_css_import.c:25`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_css_import.c#L25)) `static int fz_resolve(void *ctx, const char *base, const char *ref, char *out, s` - ctx != NULL: fail. Otherwise a hostile resolver: joins with braces and comment * openers, the worst
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_css_import.c:50`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_css_import.c#L50)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `ensure_built` (function, [`fuzz/fuzz_dom.c:41`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_dom.c#L41)) `static void ensure_built(void)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_dom.c:48`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_dom.c#L48)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fz_dom_parent` (function, [`fuzz/fuzz_js_dom.c:34`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_dom.c#L34)) `static dom_node_id fz_dom_parent(void *ctx, dom_node_id n)`
- `FUZZ_JSDOM_MAX_NODES` (macro, [`fuzz/fuzz_js_dom.c:39`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_dom.c#L39)) `#define FUZZ_JSDOM_MAX_NODES`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_js_dom.c:41`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_dom.c#L41)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fz_parent` (struct, [`fuzz/fuzz_js_geom.c:17`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_geom.c#L17))
- `fz_parent_of` (function, [`fuzz/fuzz_js_geom.c:20`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_geom.c#L20)) `static dom_node_id fz_parent_of(void *ctx, dom_node_id n)` - trigger UB, and a decoded table must re-encode to a table that decodes again.  Build & run: make fuz
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_js_geom.c:27`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_geom.c#L27)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `js_sandbox` (function, [`fuzz/fuzz_js_sandbox.c:2`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_sandbox.c#L2)) `* libFuzzer harness for js_sandbox (Hito 3). * * Goal: arbitrary bytes treated a`
- `fz_mod` (struct, [`fuzz/fuzz_js_sandbox.c:22`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_sandbox.c#L22)) - Module host for the fuzzer: every "./" specifier resolves, and "./self.js" loads the input itself (s
- `fz_resolve` (function, [`fuzz/fuzz_js_sandbox.c:24`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_sandbox.c#L24)) `static int fz_resolve(void *host, const char *base, const char *spec, char *out,`
- `fz_fetch` (function, [`fuzz/fuzz_js_sandbox.c:34`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_sandbox.c#L34)) `static char *fz_fetch(void *host, const char *url, size_t *len)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_js_sandbox.c:49`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_sandbox.c#L49)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `src` (struct, [`fuzz/fuzz_media_frames.c:12`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_media_frames.c#L12))
- `rd` (function, [`fuzz/fuzz_media_frames.c:13`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_media_frames.c#L13)) `static int rd(void *c, void *buf, size_t n)`
- `sink` (struct, [`fuzz/fuzz_media_frames.c:20`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_media_frames.c#L20))
- `wr` (function, [`fuzz/fuzz_media_frames.c:21`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_media_frames.c#L21)) `static int wr(void *c, void *buf, size_t n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_media_frames.c:34`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_media_frames.c#L34)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `stable` (function, [`fuzz/fuzz_url_whatwg.c:9`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_url_whatwg.c#L9)) `static void stable(const uw_url *u)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_url_whatwg.c:21`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_url_whatwg.c#L21)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_ANCHOR_H` (macro, [`include/anchor.h:2`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/anchor.h#L2)) `#define FREEDOM_ANCHOR_H`
- `ANC_MAX_FRAGMENT` (macro, [`include/anchor.h:23`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/anchor.h#L23)) `#define ANC_MAX_FRAGMENT`
- `ANC_MAX_HANDLES` (macro, [`include/anchor.h:24`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/anchor.h#L24)) `#define ANC_MAX_HANDLES`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 199
- Cross-boundary resolved imports (EXTRACTED): 86

## Connections

- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_dom_debug.c imports include/html_parse.h.
- [EXTRACTED] depends_on community 10 <-> 0 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_page_view.c imports include/html_parse.h.
- [EXTRACTED] depends_on community 6 <-> 0 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_url.c imports include/url.h.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/anchor.h.

## Risks

- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/tab.h) -> [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_geom.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/tab.h) -> [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/html_parse.h) via `input` (2 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/tab.h) -> [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/dom.h) via `input` (2 hops)
- [cycle] [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_dom.h)

## Open Questions

- Why do 65 file(s) lack file-level docs (e.g. [`fuzz/fuzz_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_dom.c))? What purpose do they serve?
- Can the cycle [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_location.h) be broken with an interface?
- What would break if the most connected file in src: tab_internal changed?
- Should src: tab_internal be split, given cohesion 0.70?

## Sources

- [`fuzz/fuzz_anchor.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_anchor.c)
- [`fuzz/fuzz_css_import.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_css_import.c)
- [`fuzz/fuzz_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_dom.c)
- [`fuzz/fuzz_html_parse.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_html_parse.c)
- [`fuzz/fuzz_js_dom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_dom.c)
- [`fuzz/fuzz_js_geom.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_geom.c)
- [`fuzz/fuzz_js_sandbox.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_js_sandbox.c)
- [`fuzz/fuzz_media_frames.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_media_frames.c)
- [`fuzz/fuzz_url_whatwg.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_url_whatwg.c)
- [`fuzz/fuzz_web_storage.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_web_storage.c)
- [`include/anchor.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/anchor.h)
- [`include/css_import.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/css_import.h)
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/dom.h)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/html_parse.h)
- [`include/js_canvas.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_canvas.h)
- [`include/js_doc_all.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_doc_all.h)
- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_dom.h)
- [`include/js_env.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_env.h)
- [`include/js_event_model.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_event_model.h)
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/js_geom.h)
- *... and 64 more*
