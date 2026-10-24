# include: browser_ui

*Community 1 | 46 files | cohesion 0.54*

## Definition

This community groups 46 file(s) rooted at `tests` with dominant language c (cohesion 0.54). Central symbols: `ABSENT`, `ALIVE`, `BALANCE_MAX_LINES`, `BB_MAX_PIXELS`, `BUI_CONIC_SLICES`, `DL_ERR_OVERFLOW`, `DL_FALLBACK_NAME`, `DL_MAX_BYTES`. Core file: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c) (607 symbols). Documented purpose: block_flow (bf_) -- vertical margin collapsing for block-level boxes..

## Files

### `tests` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_box_blur.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_box_blur.c) | c | testing | 7 | no |
| [`tests/test_download.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_download.c) | c | testing | 21 | no |
| [`tests/test_form.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_form.c) | c | testing | 20 | no |
| [`tests/test_frame_clock.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_frame_clock.c) | c | testing | 4 | no |
| [`tests/test_freedom.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_freedom.c) | c | testing | 109 | no |
| [`tests/test_hostedit.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/tests/test_hostedit.c) | c | testing | 11 | no |

### `include` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/block_flow.h) | h | utility | 4 | yes |
| [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/box_blur.h) | h | utility | 4 | yes |
| [`include/download.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/download.h) | h | utility | 9 | no |
| [`include/form.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/form.h) | h | utility | 12 | no |
| [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/frame_clock.h) | h | utility | 7 | no |
| [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/hostedit.h) | h | utility | 5 | no |

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/block_flow.c) | c | utility | 4 | yes |
| [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/box_blur.c) | c | utility | 4 | no |
| [`src/download.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/download.c) | c | utility | 12 | no |
| [`src/form.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/form.c) | c | utility | 8 | no |
| [`src/frame_clock.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/frame_clock.c) | c | utility | 4 | no |
| [`src/hostedit.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/hostedit.c) | c | utility | 13 | no |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c) | c | presentation | 607 | no |

*... and 26 more files in this community.*


## Key Symbols

- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:12`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L12)) `#define _GNU_SOURCE`
- `UI_TOOLBAR_H` (macro, [`gui/browser_ui.c:90`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L90)) `#define UI_TOOLBAR_H`
- `UI_TITLEBAR_H` (macro, [`gui/browser_ui.c:91`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L91)) `#define UI_TITLEBAR_H`
- `UI_TABBAR_H` (macro, [`gui/browser_ui.c:92`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L92)) `#define UI_TABBAR_H`
- `UI_TAB_MIN_W` (macro, [`gui/browser_ui.c:93`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L93)) `#define UI_TAB_MIN_W`
- `UI_TAB_MAX_W` (macro, [`gui/browser_ui.c:94`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L94)) `#define UI_TAB_MAX_W`
- `UI_TAB_NEW_W` (macro, [`gui/browser_ui.c:95`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L95)) `#define UI_TAB_NEW_W`
- `UI_TAB_CLOSE_W` (macro, [`gui/browser_ui.c:96`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L96)) `#define UI_TAB_CLOSE_W`
- `UI_BTN_W` (macro, [`gui/browser_ui.c:97`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L97)) `#define UI_BTN_W`
- `UI_WIN_BTN_W` (macro, [`gui/browser_ui.c:98`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L98)) `#define UI_WIN_BTN_W`
- `UI_MARGIN` (macro, [`gui/browser_ui.c:99`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L99)) `#define UI_MARGIN`
- `UI_BTN_LEFT` (macro, [`gui/browser_ui.c:100`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L100)) `#define UI_BTN_LEFT`
- `UI_LIST_INDENT` (macro, [`gui/browser_ui.c:104`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L104)) `#define UI_LIST_INDENT`
- `UI_SCROLLBAR_W` (macro, [`gui/browser_ui.c:109`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L109)) `#define UI_SCROLLBAR_W`
- `UI_SCROLLBAR_MIN` (macro, [`gui/browser_ui.c:110`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L110)) `#define UI_SCROLLBAR_MIN`
- `UI_SCROLLBAR_PAD` (macro, [`gui/browser_ui.c:111`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L111)) `#define UI_SCROLLBAR_PAD`
- `UI_RESIZE_MARGIN` (macro, [`gui/browser_ui.c:115`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L115)) `#define UI_RESIZE_MARGIN`
- `UI_MENU_W` (macro, [`gui/browser_ui.c:120`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L120)) `#define UI_MENU_W`
- `UI_MENU_ITEM_H` (macro, [`gui/browser_ui.c:121`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L121)) `#define UI_MENU_ITEM_H`
- `UI_MENU_PAD` (macro, [`gui/browser_ui.c:122`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L122)) `#define UI_MENU_PAD`
- `UI_CHECK_SZ` (macro, [`gui/browser_ui.c:123`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L123)) `#define UI_CHECK_SZ`
- `UI_MENU_LABEL_H` (macro, [`gui/browser_ui.c:124`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L124)) `#define UI_MENU_LABEL_H`
- `UI_MENU_INPUT_H` (macro, [`gui/browser_ui.c:125`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L125)) `#define UI_MENU_INPUT_H`
- `UI_HAMBURGER_W` (macro, [`gui/browser_ui.c:126`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L126)) `#define UI_HAMBURGER_W`
- `UI_HAMBURGER_GAP` (macro, [`gui/browser_ui.c:127`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L127)) `#define UI_HAMBURGER_GAP`
- `UI_CURSOR_SIZE` (macro, [`gui/browser_ui.c:128`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L128)) `#define UI_CURSOR_SIZE`
- `UI_TOAST_PAD` (macro, [`gui/browser_ui.c:129`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L129)) `#define UI_TOAST_PAD`
- `OMNI_MAX_SUGG` (macro, [`gui/browser_ui.c:130`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L130)) `#define OMNI_MAX_SUGG`
- `UI_OMNI_ROW_H` (macro, [`gui/browser_ui.c:131`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L131)) `#define UI_OMNI_ROW_H`
- `UI_TWO_PI` (macro, [`gui/browser_ui.c:132`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L132)) `#define UI_TWO_PI`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 51
- Cross-boundary resolved imports (EXTRACTED): 44

## Connections

- [EXTRACTED] depends_on community 1 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/browser.h.
- [EXTRACTED] depends_on community 1 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/box_style.h.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/compositor.h.
- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/svg_paint.h.
- [EXTRACTED] depends_on community 1 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/data_url.h.
- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/freebug.h.
- [EXTRACTED] depends_on community 1 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/identity.h.
- [EXTRACTED] depends_on community 1 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefetch.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/data_url.h) (data_access)
- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/web_storage.h) (data_access)
- [dataflow UNCHECKED_ALLOC] [`gui/browser_ui.c:1477`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L1477) `gui_subresource_fetch` `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:1641`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L1641) `first` `dg`: `dg` assigned at line 1641 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4321`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L4321) `flow_text` `space_w`: `space_w` assigned at line 4321 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4323`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L4323) `flow_text` `i`: `i` assigned at line 4323 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5343`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L5343) `table` `parent`: `parent` assigned at line 5343 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5344`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L5344) `table` `seen`: `seen` assigned at line 5344 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5346`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L5346) `table` `j`: `j` assigned at line 5346 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5646`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L5646) `nested_cont_basis` `total`: `total` assigned at line 5646 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5647`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L5647) `nested_cont_basis` `n_items`: `n_items` assigned at line 5647 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6719`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L6719) `builds` `sl`: `sl` assigned at line 6719 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8391`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L8391) `defer_flush` `fw`: `fw` assigned at line 8391 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8392`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L8392) `defer_flush` `ngroups`: `ngroups` assigned at line 8392 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:10504`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c#L10504) `button_box_width` `cx`: `cx` assigned at line 10504 but never read afterwards.

## Open Questions

- Why do 43 file(s) lack file-level docs (e.g. [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c))? What purpose do they serve?
- What would break if the most connected file in include: browser_ui changed?
- Should include: browser_ui be split, given cohesion 0.54?

## Sources

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/gui/browser_ui.c)
- [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/block_flow.h)
- [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/box_blur.h)
- [`include/download.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/download.h)
- [`include/form.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/form.h)
- [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/frame_clock.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/hostedit.h)
- [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/image_decode.h)
- [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/interp.h)
- [`include/js_policy.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/js_policy.h)
- [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/pdf_export.h)
- [`include/prefs.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/prefs.h)
- [`include/profile.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/profile.h)
- [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/textfield.h)
- [`include/webcaps.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/webcaps.h)
- [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/include/zoom.h)
- [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/block_flow.c)
- [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/box_blur.c)
- [`src/download.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/download.c)
- [`src/form.c`](https://github.com/grisuno/FreeDom/blob/690f4b242ed4020b89d31408f1de7fee6bd989ac/src/form.c)
- *... and 26 more*
