# src: text_shape

*Community 11 | 21 files | cohesion 0.49*

## Definition

This community groups 21 file(s) rooted at `src` with dominant language c (cohesion 0.49). Central symbols: `ASCII`, `DU_MAX_ENCODED_LEN`, `FREEDOM_DATA_URL_H`, `FREEDOM_LINK_SHEETS_H`, `FREEDOM_TEXT_SHAPE_H`, `FREEDOM_WEBFONT_H`, `FREEDOM_WEBFONT_LOAD_H`, `FZ_CAP`. Core file: [`src/text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/text_shape.c) (82 symbols). Documented purpose: libFuzzer harness for the webfont lookahead scanner (spec/webfont.md). The.

## Files

### `src` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/data_url.c) | c | data_access | 11 | no |
| [`src/image_loader.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/image_loader.c) | c | utility | 12 | no |
| [`src/link_sheets.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/link_sheets.c) | c | utility | 18 | no |
| [`src/tab_child_css.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/tab_child_css.c) | c | utility | 17 | no |
| [`src/text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/text_shape.c) | c | utility | 82 | no |
| [`src/webfont.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/webfont.c) | c | utility | 15 | no |

### `include` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h) | h | data_access | 7 | no |
| [`include/link_sheets.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h) | h | utility | 15 | no |
| [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/text_shape.h) | h | utility | 25 | no |
| [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/webfont.h) | h | utility | 17 | no |
| [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/webfont_load.h) | h | utility | 8 | no |

### `tests` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_data_url.c) | c | testing | 26 | no |
| [`tests/test_link_sheets.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_link_sheets.c) | c | testing | 4 | yes |
| [`tests/test_text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_text_shape.c) | c | testing | 30 | no |
| [`tests/test_webfont.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_webfont.c) | c | testing | 13 | no |
| [`tests/test_webfont_load.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_webfont_load.c) | c | testing | 16 | no |

### `fuzz` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_data_url.c) | c | data_access | 1 | no |
| [`fuzz/fuzz_text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_text_shape.c) | c | utility | 4 | no |
| [`fuzz/fuzz_webfont.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_webfont_register.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont_register.c) | c | utility | 2 | no |

*... and 1 more files in this community.*


## Key Symbols

- `worker` (function, [`fuzz/fuzz_data_url.c:6`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_data_url.c#L6)) `* confined tab worker (OP_DECODE_IMAGE_B64) on bytes the parent only sliced, nev`
- `FZ_CAP` (macro, [`fuzz/fuzz_text_shape.c:23`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_text_shape.c#L23)) `#define FZ_CAP`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_text_shape.c:25`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_text_shape.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `glyph` (function, [`fuzz/fuzz_text_shape.c:54`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_text_shape.c#L54)) `* one lacks a glyph (spec/text_shape.md 8);`
- `ASCII` (function, [`fuzz/fuzz_text_shape.c:56`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_text_shape.c#L56)) `* printable ASCII (one run, the requested face) the two must agree. */ double m`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont.c:11`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_GLYPHS` (macro, [`fuzz/fuzz_webfont_register.c:24`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont_register.c#L24)) `#define FZ_GLYPHS`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont_register.c:26`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont_register.c#L26)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_DATA_URL_H` (macro, [`include/data_url.h:2`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L2)) `#define FREEDOM_DATA_URL_H`
- `allocation` (function, [`include/data_url.h:21`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L21)) `* * du_base64_payload does no allocation (it only slices the caller's url string`
- `du_status` (enum, [`include/data_url.h:27`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L27))
- `DU_MAX_ENCODED_LEN` (macro, [`include/data_url.h:43`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L43)) `#define DU_MAX_ENCODED_LEN`
- `du_is_data_url` (function, [`include/data_url.h:46`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L46)) `int du_is_data_url(const char *url);` - 16 MiB of encoded text (~12 MiB decoded) -- generous for any real inline icon/ logo/image, bounding
- `worker` (function, [`include/data_url.h:59`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L59)) `* the confined worker (du_decode). */ du_status du_shape_ok(const char *url);`
- `closed` (function, [`include/data_url.h:65`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h#L65)) `* 4 fails closed (DU_ERR_BAD_BASE64) -- never decodes a partial prefix. * b64/ou`
- `FREEDOM_LINK_SHEETS_H` (macro, [`include/link_sheets.h:2`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L2)) `#define FREEDOM_LINK_SHEETS_H`
- `LKS_MAX` (macro, [`include/link_sheets.h:16`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L16)) `#define LKS_MAX`
- `lks_item` (struct, [`include/link_sheets.h:25`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L25)) - #include <stddef.h> #include <stdint.h> #define LKS_MAX 256u            /* links tracked per page; l
- `node` (type_alias, [`include/link_sheets.h:25`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L25)) `typedef struct lks_item { uint32_t node;` - #include <stddef.h> #include <stdint.h> #define LKS_MAX 256u            /* links tracked per page; l
- `id` (type_alias, [`include/link_sheets.h:32`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L32)) `typedef struct lks_entry { uint32_t id;`
- `lks_entry` (struct, [`include/link_sheets.h:33`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L33))
- `lks_set` (type_alias, [`include/link_sheets.h:44`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L44)) `typedef struct lks_set lks_set;`
- `lks_new` (function, [`include/link_sheets.h:47`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L47)) `lks_set *lks_new(void);`
- `lks_free` (function, [`include/link_sheets.h:48`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L48)) `void lks_free(lks_set *s);`
- `lks_sync` (function, [`include/link_sheets.h:53`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L53)) `int lks_sync(lks_set *s, const lks_item *items, size_t n);` - Makes the set describe exactly items[0,n), in that order: an entry with the same node, url and kind
- `lks_count` (function, [`include/link_sheets.h:56`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L56)) `size_t lks_count(const lks_set *s);` - Makes the set describe exactly items[0,n), in that order: an entry with the same node, url and kind
- `lks_at` (function, [`include/link_sheets.h:57`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L57)) `const lks_entry *lks_at(const lks_set *s, size_t i);`
- `lks_take_new` (function, [`include/link_sheets.h:60`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L60)) `const lks_entry *lks_take_new(lks_set *s);` - Makes the set describe exactly items[0,n), in that order: an entry with the same node, url and kind
- `lks_deliver` (function, [`include/link_sheets.h:64`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L64)) `int lks_deliver(lks_set *s, uint32_t id, const char *text, size_t len);` - The reply of entry id: text[0,len) copied and READY, or FAILED when text is NULL. Returns 0, or * -1
- `lks_applies` (function, [`include/link_sheets.h:67`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h#L67)) `int lks_applies(const lks_entry *e);` - The reply of entry id: text[0,len) copied and READY, or FAILED when text is NULL. Returns 0, or * -1

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 26
- Cross-boundary resolved imports (EXTRACTED): 27

## Connections

- [EXTRACTED] depends_on community 0 <-> 11 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/data_url.h.

## Risks

- [layer strict] [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h) (data_access)
- [layer strict] [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h) (data_access)

## Open Questions

- Why do 19 file(s) lack file-level docs (e.g. [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_data_url.c))? What purpose do they serve?
- What would break if the most connected file in src: text_shape changed?
- Should src: text_shape be split, given cohesion 0.49?

## Sources

- [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_data_url.c)
- [`fuzz/fuzz_text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_text_shape.c)
- [`fuzz/fuzz_webfont.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont.c)
- [`fuzz/fuzz_webfont_register.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/fuzz/fuzz_webfont_register.c)
- [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/data_url.h)
- [`include/link_sheets.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/link_sheets.h)
- [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/text_shape.h)
- [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/webfont.h)
- [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/include/webfont_load.h)
- [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/data_url.c)
- [`src/image_loader.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/image_loader.c)
- [`src/link_sheets.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/link_sheets.c)
- [`src/tab_child_css.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/tab_child_css.c)
- [`src/text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/text_shape.c)
- [`src/webfont.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/webfont.c)
- [`src/webfont_load.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/src/webfont_load.c)
- [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_data_url.c)
- [`tests/test_link_sheets.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_link_sheets.c)
- [`tests/test_text_shape.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_text_shape.c)
- [`tests/test_webfont.c`](https://github.com/grisuno/FreeDom/blob/f12b48c176da57a29f16218a6e4198e258048450/tests/test_webfont.c)
- *... and 1 more*
