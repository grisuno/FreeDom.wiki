# include: browser_ui

*Community 1 | 47 files | cohesion 0.54*

## Definition

This community groups 47 file(s) rooted at `tests` with dominant language c (cohesion 0.54). Central symbols: `ABSENT`, `ALIVE`, `BROWSER_STATUS_DURATION_MS`, `BROWSER_STATUS_MAX`, `BROWSER_URL_MAX`, `BUI_CONIC_SLICES`, `ERR_FILE`, `FBW_COPY_BTN_H`. Core file: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c) (525 symbols). Documented purpose: libFuzzer harness for the prefetch lookahead scanner (Hito 29). The scanned.

## Files

### `tests` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_browser.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/tests/test_browser.c) | c | testing | 17 | no |
| [`tests/test_form.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/tests/test_form.c) | c | testing | 20 | no |
| [`tests/test_frame_clock.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/tests/test_frame_clock.c) | c | testing | 4 | no |
| [`tests/test_freedom.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/tests/test_freedom.c) | c | testing | 67 | no |
| [`tests/test_hls.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/tests/test_hls.c) | c | testing | 16 | no |

### `include` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/block_flow.h) | h | utility | 4 | yes |
| [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/browser.h) | h | utility | 19 | no |
| [`include/form.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/form.h) | h | utility | 12 | no |
| [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/frame_clock.h) | h | utility | 7 | no |
| [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/hls.h) | h | utility | 8 | no |

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/block_flow.c) | c | utility | 4 | yes |
| [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/browser.c) | c | utility | 41 | no |
| [`src/form.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/form.c) | c | utility | 8 | no |
| [`src/frame_clock.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/frame_clock.c) | c | utility | 4 | no |
| [`src/hls.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/hls.c) | c | utility | 10 | no |

### `fuzz` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_image_decode.c) | c | utility | 2 | no |
| [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_prefetch.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_tls_impersonate.c) | c | utility | 0 | no |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c) | c | presentation | 525 | no |

*... and 27 more files in this community.*


## Key Symbols

- `poke_and_free` (function, [`fuzz/fuzz_image_decode.c:21`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_image_decode.c#L21)) `static void poke_and_free(img_pixels *px)` - Touch every claimed pixel corner so the sanitizer flags an out-of-bounds extent, * then release. Saf
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_image_decode.c:32`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_image_decode.c#L32)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_prefetch.c:10`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_prefetch.c#L10)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:12`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L12)) `#define _GNU_SOURCE`
- `UI_TOOLBAR_H` (macro, [`gui/browser_ui.c:81`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L81)) `#define UI_TOOLBAR_H`
- `UI_TITLEBAR_H` (macro, [`gui/browser_ui.c:82`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L82)) `#define UI_TITLEBAR_H`
- `UI_TABBAR_H` (macro, [`gui/browser_ui.c:83`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L83)) `#define UI_TABBAR_H`
- `UI_TAB_MIN_W` (macro, [`gui/browser_ui.c:84`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L84)) `#define UI_TAB_MIN_W`
- `UI_TAB_MAX_W` (macro, [`gui/browser_ui.c:85`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L85)) `#define UI_TAB_MAX_W`
- `UI_TAB_NEW_W` (macro, [`gui/browser_ui.c:86`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L86)) `#define UI_TAB_NEW_W`
- `UI_TAB_CLOSE_W` (macro, [`gui/browser_ui.c:87`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L87)) `#define UI_TAB_CLOSE_W`
- `UI_BTN_W` (macro, [`gui/browser_ui.c:88`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L88)) `#define UI_BTN_W`
- `UI_WIN_BTN_W` (macro, [`gui/browser_ui.c:89`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L89)) `#define UI_WIN_BTN_W`
- `UI_MARGIN` (macro, [`gui/browser_ui.c:90`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L90)) `#define UI_MARGIN`
- `UI_BTN_LEFT` (macro, [`gui/browser_ui.c:91`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L91)) `#define UI_BTN_LEFT`
- `UI_LIST_INDENT` (macro, [`gui/browser_ui.c:95`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L95)) `#define UI_LIST_INDENT`
- `UI_SCROLLBAR_W` (macro, [`gui/browser_ui.c:100`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L100)) `#define UI_SCROLLBAR_W`
- `UI_SCROLLBAR_MIN` (macro, [`gui/browser_ui.c:101`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L101)) `#define UI_SCROLLBAR_MIN`
- `UI_SCROLLBAR_PAD` (macro, [`gui/browser_ui.c:102`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L102)) `#define UI_SCROLLBAR_PAD`
- `UI_RESIZE_MARGIN` (macro, [`gui/browser_ui.c:106`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L106)) `#define UI_RESIZE_MARGIN`
- `UI_MENU_W` (macro, [`gui/browser_ui.c:111`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L111)) `#define UI_MENU_W`
- `UI_MENU_ITEM_H` (macro, [`gui/browser_ui.c:112`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L112)) `#define UI_MENU_ITEM_H`
- `UI_MENU_PAD` (macro, [`gui/browser_ui.c:113`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L113)) `#define UI_MENU_PAD`
- `UI_CHECK_SZ` (macro, [`gui/browser_ui.c:114`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L114)) `#define UI_CHECK_SZ`
- `UI_MENU_LABEL_H` (macro, [`gui/browser_ui.c:115`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L115)) `#define UI_MENU_LABEL_H`
- `UI_MENU_INPUT_H` (macro, [`gui/browser_ui.c:116`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L116)) `#define UI_MENU_INPUT_H`
- `UI_HAMBURGER_W` (macro, [`gui/browser_ui.c:117`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L117)) `#define UI_HAMBURGER_W`
- `UI_HAMBURGER_GAP` (macro, [`gui/browser_ui.c:118`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L118)) `#define UI_HAMBURGER_GAP`
- `UI_CURSOR_SIZE` (macro, [`gui/browser_ui.c:119`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L119)) `#define UI_CURSOR_SIZE`
- `UI_TOAST_PAD` (macro, [`gui/browser_ui.c:120`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L120)) `#define UI_TOAST_PAD`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 46
- Cross-boundary resolved imports (EXTRACTED): 39

## Connections

- [EXTRACTED] depends_on community 1 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/box_style.h.
- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/compositor.h.
- [EXTRACTED] depends_on community 1 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/svg_paint.h.
- [EXTRACTED] depends_on community 1 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/data_url.h.
- [EXTRACTED] depends_on community 1 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/download.h.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/freebug.h.
- [EXTRACTED] depends_on community 1 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefs.h.
- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/secure_fetch.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/data_url.h) (data_access)
- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/web_storage.h) (data_access)
- [dataflow UNCHECKED_ALLOC] [`gui/browser_ui.c:1435`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L1435) `gui_subresource_fetch` `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:3894`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L3894) `flow_text` `space_w`: `space_w` assigned at line 3894 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:3896`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L3896) `flow_text` `i`: `i` assigned at line 3896 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:7066`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L7066) `layout_float_band` `base_top`: `base_top` assigned at line 7066 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8556`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L8556) `button_box_width` `cx`: `cx` assigned at line 8556 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9595`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9595) `paint_box_decoration` `bt`: `bt` assigned at line 9595 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9596`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9596) `paint_box_decoration` `bb`: `bb` assigned at line 9596 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9755`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9755) `layer` `on`: `on` assigned at line 9755 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9798`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9798) `cairo_set_dash` `on`: `on` assigned at line 9798 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9833`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9833) `convention` `nr`: `nr` assigned at line 9833 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9834`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9834) `convention` `ng`: `ng` assigned at line 9834 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9835`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9835) `convention` `nb`: `nb` assigned at line 9835 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:9859`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c#L9859) `set_rgb` `on`: `on` assigned at line 9859 but never read afterwards.

## Open Questions

- Why do 43 file(s) lack file-level docs (e.g. [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_image_decode.c))? What purpose do they serve?
- What would break if the most connected file in include: browser_ui changed?
- Should include: browser_ui be split, given cohesion 0.54?

## Sources

- [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_image_decode.c)
- [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_prefetch.c)
- [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/fuzz/fuzz_tls_impersonate.c)
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/gui/browser_ui.c)
- [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/block_flow.h)
- [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/browser.h)
- [`include/form.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/form.h)
- [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/frame_clock.h)
- [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/hls.h)
- [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/hostblock.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/hostedit.h)
- [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/image_decode.h)
- [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/interp.h)
- [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/media_decoder.h)
- [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/net_realm.h)
- [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/prefetch.h)
- [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/textfield.h)
- [`include/tls_impersonate.h`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/include/tls_impersonate.h)
- [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/block_flow.c)
- [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/50e8303faef3b97f6883f0e34bde735fd2d7002c/src/browser.c)
- *... and 27 more*
