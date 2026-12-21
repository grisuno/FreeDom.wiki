# include: tab

*Community 1 | 104 files | cohesion 0.57*

## Definition

This community groups 104 file(s) rooted at `include` with dominant language c (cohesion 0.57). Central symbols: `AA_QUEUE_MAX`, `ABSENT`, `BB_BOX_MAX`, `BB_MAX_PIXELS`, `DL_ERR_OVERFLOW`, `DL_FALLBACK_NAME`, `DL_MAX_BYTES`, `DL_NAME_MAX`. Core file: [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) (81 symbols). Documented purpose: libFuzzer harness for box_blur (spec/box_blur.md): a hostile mask, size, stride and sigma.

## Files

### `include` (30 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/block_flow.h) | h | utility | 4 | yes |
| [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/box_blur.h) | h | utility | 5 | yes |
| [`include/box_hit.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/box_hit.h) | h | utility | 3 | no |
| [`include/doc_title.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/doc_title.h) | h | utility | 3 | yes |
| [`include/download.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/download.h) | h | utility | 9 | no |

### `tests` (29 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_box_blur.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_box_blur.c) | c | testing | 15 | no |
| [`tests/test_box_hit.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_box_hit.c) | c | testing | 6 | no |
| [`tests/test_doc_title.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_doc_title.c) | c | testing | 7 | yes |
| [`tests/test_download.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_download.c) | c | testing | 21 | no |

### `src` (25 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/block_flow.c) | c | utility | 4 | yes |
| [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/box_blur.c) | c | utility | 9 | no |
| [`src/box_hit.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/box_hit.c) | c | utility | 5 | no |
| [`src/doc_title.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/doc_title.c) | c | utility | 12 | yes |
| [`src/download.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/download.c) | c | utility | 12 | no |

### `fuzz` (19 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_box_blur.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_blur.c) | c | utility | 2 | yes |
| [`fuzz/fuzz_box_hit.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_hit.c) | c | utility | 3 | no |
| [`fuzz/fuzz_doc_title.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_doc_title.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_download.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_download.c) | c | utility | 1 | no |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_window.h) | h | utility | 78 | no |

*... and 84 more files in this community.*


## Key Symbols

- `ref_line` (function, [`fuzz/fuzz_box_blur.c:12`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_blur.c#L12)) `static void ref_line(unsigned char *p, int n, int step, int bw, unsigned char *t`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_box_blur.c:25`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_blur.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `MAXR` (macro, [`fuzz/fuzz_box_hit.c:13`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_hit.c#L13)) `#define MAXR`
- `valid_in` (function, [`fuzz/fuzz_box_hit.c:15`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_hit.c#L15)) `static int valid_in(const bh_rect *b, double px, double py)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_box_hit.c:22`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_hit.c#L22)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_doc_title.c:26`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_doc_title.c#L26)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_download.c:31`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_download.c#L31)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_exact_key.c:22`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_exact_key.c#L22)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `MAXP` (macro, [`fuzz/fuzz_find_text.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_find_text.c#L9)) `#define MAXP`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_find_text.c:11`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_find_text.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_group_index.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_group_index.c#L9)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fr` (function, [`fuzz/fuzz_img_memo.c:12`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_img_memo.c#L12)) `static void fr(void *v)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_img_memo.c:14`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_img_memo.c#L14)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_input_queue.c:12`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_input_queue.c#L12)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `KEYS` (macro, [`fuzz/fuzz_mask_cache.c:13`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_mask_cache.c#L13)) `#define KEYS`
- `key_for` (function, [`fuzz/fuzz_mask_cache.c:15`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_mask_cache.c#L15)) `static mkc_key key_for(unsigned id, int w, int h)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_mask_cache.c:21`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_mask_cache.c#L21)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `mch` (struct, [`fuzz/fuzz_msg_port.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_msg_port.c#L9))
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_msg_port.c:11`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_msg_port.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `POOL` (macro, [`fuzz/fuzz_nav_token.c:11`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_nav_token.c#L11)) `#define POOL`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_nav_token.c:13`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_nav_token.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_pdf_export.c:30`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_pdf_export.c#L30)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `mlink` (struct, [`fuzz/fuzz_popup_link.c:10`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_popup_link.c#L10))
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_popup_link.c:12`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_popup_link.c#L12)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_scroll_req.c:11`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_scroll_req.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `take` (function, [`fuzz/fuzz_smooth_scroll.c:11`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_smooth_scroll.c#L11)) `static double take(const uint8_t **d, size_t *n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_smooth_scroll.c:18`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_smooth_scroll.c#L18)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `attr_src` (struct, [`fuzz/fuzz_table_layout.c:15`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_table_layout.c#L15))
- `attr_get` (function, [`fuzz/fuzz_table_layout.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_table_layout.c#L17)) `static const char *attr_get(void *ctx, const char *name, size_t *len)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_table_layout.c:24`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_table_layout.c#L24)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 115
- Cross-boundary resolved imports (EXTRACTED): 86

## Connections

- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_table_layout.c imports include/pres_hints.h.
- [EXTRACTED] depends_on community 8 <-> 1 (strength 0.9): Extracted import edge crosses communities: gui/bui_layout.h imports gui/bui_window.h.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/anchor.h.
- [EXTRACTED] depends_on community 1 <-> 12 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/browser.h.
- [EXTRACTED] depends_on community 1 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/box_style.h.
- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/svg_paint.h.
- [EXTRACTED] depends_on community 1 <-> 14 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/fb_panes.h.
- [EXTRACTED] depends_on community 1 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/identity.h.
- [EXTRACTED] depends_on community 1 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/app_menu.h.
- [EXTRACTED] depends_on community 1 <-> 10 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/media_decoder.h.

## Risks

- [taint medium] [`fuzz/fuzz_input_queue.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_input_queue.c) -> [`fuzz/fuzz_input_queue.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_input_queue.c) via `input` (0 hops)
- [taint medium] [`fuzz/fuzz_input_queue.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_input_queue.c) -> [`include/input_queue.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/input_queue.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) via `input` (0 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/js_geom.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/page_view.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/input_queue.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/input_queue.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/scroll_req.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/scroll_req.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/mse_wire.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/mse_wire.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/freebug.h) via `input` (1 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/dom.h) via `input` (2 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/css.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/css.h) via `input` (2 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/html_parse.h) via `input` (2 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/mse_store.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/mse_store.h) via `input` (2 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/css_counter.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/css_counter.h) via `input` (3 hops)
- [taint medium] [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/tab.h) -> [`include/css_mq.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/css_mq.h) via `input` (3 hops)

## Open Questions

- Why do 66 file(s) lack file-level docs (e.g. [`fuzz/fuzz_box_hit.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_hit.c))? What purpose do they serve?
- Is the dangerous import `input` in [`fuzz/fuzz_input_queue.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_input_queue.c) still required, or can it be isolated?
- What would break if the most connected file in include: tab changed?
- Should include: tab be split, given cohesion 0.57?

## Sources

- [`fuzz/fuzz_box_blur.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_blur.c)
- [`fuzz/fuzz_box_hit.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_box_hit.c)
- [`fuzz/fuzz_doc_title.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_doc_title.c)
- [`fuzz/fuzz_download.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_download.c)
- [`fuzz/fuzz_exact_key.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_exact_key.c)
- [`fuzz/fuzz_find_text.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_find_text.c)
- [`fuzz/fuzz_frame_broker.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_frame_broker.c)
- [`fuzz/fuzz_group_index.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_group_index.c)
- [`fuzz/fuzz_img_memo.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_img_memo.c)
- [`fuzz/fuzz_input_queue.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_input_queue.c)
- [`fuzz/fuzz_mask_cache.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_mask_cache.c)
- [`fuzz/fuzz_msg_port.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_msg_port.c)
- [`fuzz/fuzz_nav_token.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_nav_token.c)
- [`fuzz/fuzz_pdf_export.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_pdf_export.c)
- [`fuzz/fuzz_popup_link.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_popup_link.c)
- [`fuzz/fuzz_scroll_req.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_scroll_req.c)
- [`fuzz/fuzz_smooth_scroll.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_smooth_scroll.c)
- [`fuzz/fuzz_table_layout.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_table_layout.c)
- [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_tls_impersonate.c)
- [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_window.h)
- *... and 84 more*
