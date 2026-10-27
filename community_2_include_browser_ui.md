# include: browser_ui

*Community 2 | 44 files | cohesion 0.47*

## Definition

This community groups 44 file(s) rooted at `include` with dominant language c (cohesion 0.47). Central symbols: `ABSENT`, `ALIVE`, `BALANCE_MAX_LINES`, `BB_MAX_PIXELS`, `BUI_CONIC_SLICES`, `DL_ERR_OVERFLOW`, `DL_FALLBACK_NAME`, `DL_MAX_BYTES`. Core file: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) (642 symbols). Documented purpose: block_flow (bf_) -- vertical margin collapsing for block-level boxes..

## Files

### `include` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/block_flow.h) | h | utility | 4 | yes |
| [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/box_blur.h) | h | utility | 5 | yes |
| [`include/download.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/download.h) | h | utility | 9 | no |
| [`include/form.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/form.h) | h | utility | 12 | no |
| [`include/frame_broker.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/frame_broker.h) | h | utility | 17 | no |
| [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/frame_clock.h) | h | utility | 7 | no |
| [`include/frame_host.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/frame_host.h) | h | utility | 8 | no |

### `tests` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_box_blur.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_box_blur.c) | c | testing | 11 | no |
| [`tests/test_download.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_download.c) | c | testing | 21 | no |
| [`tests/test_form.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_form.c) | c | testing | 20 | no |
| [`tests/test_frame_broker.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_frame_broker.c) | c | testing | 10 | yes |
| [`tests/test_frame_clock.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_frame_clock.c) | c | testing | 4 | no |

### `src` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/block_flow.c) | c | utility | 4 | yes |
| [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/box_blur.c) | c | utility | 5 | no |
| [`src/download.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/download.c) | c | utility | 12 | no |
| [`src/form.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/form.c) | c | utility | 8 | no |
| [`src/frame_broker.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/frame_broker.c) | c | utility | 10 | no |
| [`src/frame_clock.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/frame_clock.c) | c | utility | 4 | no |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) | c | presentation | 642 | no |

*... and 24 more files in this community.*


## Key Symbols

- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:12`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L12)) `#define _GNU_SOURCE`
- `UI_TOOLBAR_H` (macro, [`gui/browser_ui.c:96`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L96)) `#define UI_TOOLBAR_H`
- `UI_TITLEBAR_H` (macro, [`gui/browser_ui.c:97`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L97)) `#define UI_TITLEBAR_H`
- `UI_TABBAR_H` (macro, [`gui/browser_ui.c:98`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L98)) `#define UI_TABBAR_H`
- `UI_TAB_MIN_W` (macro, [`gui/browser_ui.c:99`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L99)) `#define UI_TAB_MIN_W`
- `UI_TAB_MAX_W` (macro, [`gui/browser_ui.c:100`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L100)) `#define UI_TAB_MAX_W`
- `UI_TAB_NEW_W` (macro, [`gui/browser_ui.c:101`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L101)) `#define UI_TAB_NEW_W`
- `UI_TAB_CLOSE_W` (macro, [`gui/browser_ui.c:102`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L102)) `#define UI_TAB_CLOSE_W`
- `UI_BTN_W` (macro, [`gui/browser_ui.c:103`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L103)) `#define UI_BTN_W`
- `UI_WIN_BTN_W` (macro, [`gui/browser_ui.c:104`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L104)) `#define UI_WIN_BTN_W`
- `UI_MARGIN` (macro, [`gui/browser_ui.c:105`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L105)) `#define UI_MARGIN`
- `UI_BTN_LEFT` (macro, [`gui/browser_ui.c:106`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L106)) `#define UI_BTN_LEFT`
- `UI_LIST_INDENT` (macro, [`gui/browser_ui.c:110`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L110)) `#define UI_LIST_INDENT`
- `UI_SCROLLBAR_W` (macro, [`gui/browser_ui.c:115`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L115)) `#define UI_SCROLLBAR_W`
- `UI_SCROLLBAR_MIN` (macro, [`gui/browser_ui.c:116`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L116)) `#define UI_SCROLLBAR_MIN`
- `UI_SCROLLBAR_PAD` (macro, [`gui/browser_ui.c:117`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L117)) `#define UI_SCROLLBAR_PAD`
- `UI_RESIZE_MARGIN` (macro, [`gui/browser_ui.c:121`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L121)) `#define UI_RESIZE_MARGIN`
- `UI_MENU_W` (macro, [`gui/browser_ui.c:126`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L126)) `#define UI_MENU_W`
- `UI_MENU_ITEM_H` (macro, [`gui/browser_ui.c:127`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L127)) `#define UI_MENU_ITEM_H`
- `UI_MENU_PAD` (macro, [`gui/browser_ui.c:128`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L128)) `#define UI_MENU_PAD`
- `UI_CHECK_SZ` (macro, [`gui/browser_ui.c:129`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L129)) `#define UI_CHECK_SZ`
- `UI_MENU_LABEL_H` (macro, [`gui/browser_ui.c:130`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L130)) `#define UI_MENU_LABEL_H`
- `UI_MENU_INPUT_H` (macro, [`gui/browser_ui.c:131`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L131)) `#define UI_MENU_INPUT_H`
- `UI_HAMBURGER_W` (macro, [`gui/browser_ui.c:132`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L132)) `#define UI_HAMBURGER_W`
- `UI_HAMBURGER_GAP` (macro, [`gui/browser_ui.c:133`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L133)) `#define UI_HAMBURGER_GAP`
- `UI_CURSOR_SIZE` (macro, [`gui/browser_ui.c:134`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L134)) `#define UI_CURSOR_SIZE`
- `UI_TOAST_PAD` (macro, [`gui/browser_ui.c:135`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L135)) `#define UI_TOAST_PAD`
- `OMNI_MAX_SUGG` (macro, [`gui/browser_ui.c:136`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L136)) `#define OMNI_MAX_SUGG`
- `UI_OMNI_ROW_H` (macro, [`gui/browser_ui.c:137`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L137)) `#define UI_OMNI_ROW_H`
- `UI_TWO_PI` (macro, [`gui/browser_ui.c:138`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L138)) `#define UI_TWO_PI`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 46
- Cross-boundary resolved imports (EXTRACTED): 52

## Connections

- [EXTRACTED] depends_on community 2 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/browser.h.
- [EXTRACTED] depends_on community 2 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/box_style.h.
- [EXTRACTED] depends_on community 2 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/compositor.h.
- [EXTRACTED] depends_on community 2 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/svg_paint.h.
- [EXTRACTED] depends_on community 2 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/data_url.h.
- [EXTRACTED] depends_on community 2 <-> 1 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/freebug.h.
- [EXTRACTED] depends_on community 2 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/identity.h.
- [EXTRACTED] depends_on community 2 <-> 9 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefetch.h.
- [EXTRACTED] depends_on community 2 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefs.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/data_url.h) (data_access)
- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/web_storage.h) (data_access)
- [dataflow UNCHECKED_ALLOC] [`gui/browser_ui.c:1587`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L1587) `gui_subresource_fetch` `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:1753`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L1753) `first` `dg`: `dg` assigned at line 1753 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4464`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L4464) `flow_text` `space_w`: `space_w` assigned at line 4464 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4466`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L4466) `flow_text` `i`: `i` assigned at line 4466 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5500`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5500) `table` `parent`: `parent` assigned at line 5500 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5501`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5501) `table` `seen`: `seen` assigned at line 5501 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5503`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5503) `table` `j`: `j` assigned at line 5503 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5803`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5803) `nested_cont_basis` `total`: `total` assigned at line 5803 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5804`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5804) `nested_cont_basis` `n_items`: `n_items` assigned at line 5804 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6876`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L6876) `builds` `sl`: `sl` assigned at line 6876 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8548`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L8548) `defer_flush` `fw`: `fw` assigned at line 8548 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8549`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L8549) `defer_flush` `ngroups`: `ngroups` assigned at line 8549 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:10663`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L10663) `button_box_width` `cx`: `cx` assigned at line 10663 but never read afterwards.

## Open Questions

- Why do 40 file(s) lack file-level docs (e.g. [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c))? What purpose do they serve?
- What would break if the most connected file in include: browser_ui changed?
- Should include: browser_ui be split, given cohesion 0.47?

## Sources

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c)
- [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/block_flow.h)
- [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/box_blur.h)
- [`include/download.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/download.h)
- [`include/form.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/form.h)
- [`include/frame_broker.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/frame_broker.h)
- [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/frame_clock.h)
- [`include/frame_host.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/frame_host.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/hostedit.h)
- [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/image_decode.h)
- [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/interp.h)
- [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/pdf_export.h)
- [`include/shm_slots.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/shm_slots.h)
- [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/tab.h)
- [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/textfield.h)
- [`include/wl_guard.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/wl_guard.h)
- [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/block_flow.c)
- [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/box_blur.c)
- [`src/download.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/download.c)
- [`src/form.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/form.c)
- *... and 24 more*
