# include: browser_ui

*Community 2 | 46 files | cohesion 0.52*

## Definition

This community groups 46 file(s) rooted at `tests` with dominant language c (cohesion 0.52). Central symbols: `ABSENT`, `ALIVE`, `BALANCE_MAX_LINES`, `BB_MAX_PIXELS`, `BROWSER_STATUS_DURATION_MS`, `BROWSER_STATUS_MAX`, `BROWSER_URL_MAX`, `BUI_CONIC_SLICES`. Core file: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c) (584 symbols). Documented purpose: block_flow (bf_) -- vertical margin collapsing for block-level boxes..

## Files

### `tests` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_box_blur.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/tests/test_box_blur.c) | c | testing | 7 | no |
| [`tests/test_browser.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/tests/test_browser.c) | c | testing | 17 | no |
| [`tests/test_form.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/tests/test_form.c) | c | testing | 20 | no |
| [`tests/test_frame_clock.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/tests/test_frame_clock.c) | c | testing | 4 | no |
| [`tests/test_freedom.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/tests/test_freedom.c) | c | testing | 90 | no |

### `include` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/block_flow.h) | h | utility | 4 | yes |
| [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/box_blur.h) | h | utility | 4 | yes |
| [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/browser.h) | h | utility | 19 | no |
| [`include/form.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/form.h) | h | utility | 12 | no |
| [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/frame_clock.h) | h | utility | 7 | no |
| [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/hls.h) | h | utility | 8 | no |

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/block_flow.c) | c | utility | 4 | yes |
| [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/box_blur.c) | c | utility | 4 | no |
| [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/browser.c) | c | utility | 41 | no |
| [`src/form.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/form.c) | c | utility | 8 | no |
| [`src/frame_clock.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/frame_clock.c) | c | utility | 4 | no |

### `fuzz` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_image_decode.c) | c | utility | 2 | no |
| [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_tls_impersonate.c) | c | utility | 0 | no |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c) | c | presentation | 584 | no |

*... and 26 more files in this community.*


## Key Symbols

- `poke_and_free` (function, [`fuzz/fuzz_image_decode.c:21`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_image_decode.c#L21)) `static void poke_and_free(img_pixels *px)` - Touch every claimed pixel corner so the sanitizer flags an out-of-bounds extent, * then release. Saf
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_image_decode.c:32`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_image_decode.c#L32)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:12`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L12)) `#define _GNU_SOURCE`
- `UI_TOOLBAR_H` (macro, [`gui/browser_ui.c:85`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L85)) `#define UI_TOOLBAR_H`
- `UI_TITLEBAR_H` (macro, [`gui/browser_ui.c:86`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L86)) `#define UI_TITLEBAR_H`
- `UI_TABBAR_H` (macro, [`gui/browser_ui.c:87`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L87)) `#define UI_TABBAR_H`
- `UI_TAB_MIN_W` (macro, [`gui/browser_ui.c:88`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L88)) `#define UI_TAB_MIN_W`
- `UI_TAB_MAX_W` (macro, [`gui/browser_ui.c:89`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L89)) `#define UI_TAB_MAX_W`
- `UI_TAB_NEW_W` (macro, [`gui/browser_ui.c:90`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L90)) `#define UI_TAB_NEW_W`
- `UI_TAB_CLOSE_W` (macro, [`gui/browser_ui.c:91`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L91)) `#define UI_TAB_CLOSE_W`
- `UI_BTN_W` (macro, [`gui/browser_ui.c:92`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L92)) `#define UI_BTN_W`
- `UI_WIN_BTN_W` (macro, [`gui/browser_ui.c:93`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L93)) `#define UI_WIN_BTN_W`
- `UI_MARGIN` (macro, [`gui/browser_ui.c:94`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L94)) `#define UI_MARGIN`
- `UI_BTN_LEFT` (macro, [`gui/browser_ui.c:95`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L95)) `#define UI_BTN_LEFT`
- `UI_LIST_INDENT` (macro, [`gui/browser_ui.c:99`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L99)) `#define UI_LIST_INDENT`
- `UI_SCROLLBAR_W` (macro, [`gui/browser_ui.c:104`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L104)) `#define UI_SCROLLBAR_W`
- `UI_SCROLLBAR_MIN` (macro, [`gui/browser_ui.c:105`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L105)) `#define UI_SCROLLBAR_MIN`
- `UI_SCROLLBAR_PAD` (macro, [`gui/browser_ui.c:106`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L106)) `#define UI_SCROLLBAR_PAD`
- `UI_RESIZE_MARGIN` (macro, [`gui/browser_ui.c:110`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L110)) `#define UI_RESIZE_MARGIN`
- `UI_MENU_W` (macro, [`gui/browser_ui.c:115`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L115)) `#define UI_MENU_W`
- `UI_MENU_ITEM_H` (macro, [`gui/browser_ui.c:116`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L116)) `#define UI_MENU_ITEM_H`
- `UI_MENU_PAD` (macro, [`gui/browser_ui.c:117`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L117)) `#define UI_MENU_PAD`
- `UI_CHECK_SZ` (macro, [`gui/browser_ui.c:118`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L118)) `#define UI_CHECK_SZ`
- `UI_MENU_LABEL_H` (macro, [`gui/browser_ui.c:119`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L119)) `#define UI_MENU_LABEL_H`
- `UI_MENU_INPUT_H` (macro, [`gui/browser_ui.c:120`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L120)) `#define UI_MENU_INPUT_H`
- `UI_HAMBURGER_W` (macro, [`gui/browser_ui.c:121`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L121)) `#define UI_HAMBURGER_W`
- `UI_HAMBURGER_GAP` (macro, [`gui/browser_ui.c:122`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L122)) `#define UI_HAMBURGER_GAP`
- `UI_CURSOR_SIZE` (macro, [`gui/browser_ui.c:123`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L123)) `#define UI_CURSOR_SIZE`
- `UI_TOAST_PAD` (macro, [`gui/browser_ui.c:124`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L124)) `#define UI_TOAST_PAD`
- `OMNI_MAX_SUGG` (macro, [`gui/browser_ui.c:125`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L125)) `#define OMNI_MAX_SUGG`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 45
- Cross-boundary resolved imports (EXTRACTED): 42

## Connections

- [EXTRACTED] depends_on community 2 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/box_style.h.
- [EXTRACTED] depends_on community 2 <-> 1 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/compositor.h.
- [EXTRACTED] depends_on community 2 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/svg_paint.h.
- [EXTRACTED] depends_on community 2 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/data_url.h.
- [EXTRACTED] depends_on community 2 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/download.h.
- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/freebug.h.
- [EXTRACTED] depends_on community 2 <-> 9 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefetch.h.
- [EXTRACTED] depends_on community 2 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefs.h.
- [EXTRACTED] depends_on community 2 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/secure_fetch.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/data_url.h) (data_access)
- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/web_storage.h) (data_access)
- [dataflow UNCHECKED_ALLOC] [`gui/browser_ui.c:1569`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L1569) `gui_subresource_fetch` `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:1734`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L1734) `first` `dg`: `dg` assigned at line 1734 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4332`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L4332) `flow_text` `space_w`: `space_w` assigned at line 4332 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4334`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L4334) `flow_text` `i`: `i` assigned at line 4334 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5339`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L5339) `table` `parent`: `parent` assigned at line 5339 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5340`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L5340) `table` `seen`: `seen` assigned at line 5340 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5342`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L5342) `table` `j`: `j` assigned at line 5342 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5642`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L5642) `nested_cont_basis` `total`: `total` assigned at line 5642 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5643`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L5643) `nested_cont_basis` `n_items`: `n_items` assigned at line 5643 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8365`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L8365) `layout_float_band` `base_top`: `base_top` assigned at line 8365 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8572`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L8572) `layout_float_band` `sr`: `sr` assigned at line 8572 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8573`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L8573) `layout_float_band` `sbx`: `sbx` assigned at line 8573 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8675`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c#L8675) `layout_float_band` `flow_w`: `flow_w` assigned at line 8675 but never read afterwards.

## Open Questions

- Why do 43 file(s) lack file-level docs (e.g. [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_image_decode.c))? What purpose do they serve?
- What would break if the most connected file in include: browser_ui changed?
- Should include: browser_ui be split, given cohesion 0.52?

## Sources

- [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_image_decode.c)
- [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/fuzz/fuzz_tls_impersonate.c)
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/gui/browser_ui.c)
- [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/block_flow.h)
- [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/box_blur.h)
- [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/browser.h)
- [`include/form.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/form.h)
- [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/frame_clock.h)
- [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/hls.h)
- [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/hostblock.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/hostedit.h)
- [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/image_decode.h)
- [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/interp.h)
- [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/media_decoder.h)
- [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/net_realm.h)
- [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/textfield.h)
- [`include/tls_impersonate.h`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/include/tls_impersonate.h)
- [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/block_flow.c)
- [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/box_blur.c)
- [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/d9f2c4c336eab63cf7d7a82427a699ec4ded3843/src/browser.c)
- *... and 26 more*
