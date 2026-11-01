# include: browser_ui

*Community 1 | 46 files | cohesion 0.51*

## Definition

This community groups 46 file(s) rooted at `include` with dominant language c (cohesion 0.51). Central symbols: `AA_QUEUE_MAX`, `ABSENT`, `ALIVE`, `BALANCE_MAX_LINES`, `BB_MAX_PIXELS`, `BUI_CONIC_SLICES`, `DL_ERR_OVERFLOW`, `DL_FALLBACK_NAME`. Core file: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c) (657 symbols). Documented purpose: block_flow (bf_) -- vertical margin collapsing for block-level boxes..

## Files

### `include` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/block_flow.h) | h | utility | 4 | yes |
| [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/box_blur.h) | h | utility | 5 | yes |
| [`include/download.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/download.h) | h | utility | 9 | no |
| [`include/form.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/form.h) | h | utility | 12 | no |
| [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/frame_clock.h) | h | utility | 7 | no |
| [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/hostedit.h) | h | utility | 7 | no |

### `tests` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_box_blur.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_box_blur.c) | c | testing | 11 | no |
| [`tests/test_download.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_download.c) | c | testing | 21 | no |
| [`tests/test_form.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_form.c) | c | testing | 20 | no |
| [`tests/test_frame_clock.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_frame_clock.c) | c | testing | 4 | no |
| [`tests/test_hostedit.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_hostedit.c) | c | testing | 12 | no |

### `src` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/block_flow.c) | c | utility | 4 | yes |
| [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/box_blur.c) | c | utility | 5 | no |
| [`src/download.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/download.c) | c | utility | 12 | no |
| [`src/form.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/form.c) | c | utility | 8 | no |
| [`src/frame_clock.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/frame_clock.c) | c | utility | 4 | no |
| [`src/hostedit.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/hostedit.c) | c | utility | 14 | no |

### `gui` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c) | c | presentation | 657 | no |
| [`gui/freedom_view.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/freedom_view.c) | c | presentation | 2 | no |

*... and 26 more files in this community.*


## Key Symbols

- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:12`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L12)) `#define _GNU_SOURCE`
- `UI_TOOLBAR_H` (macro, [`gui/browser_ui.c:96`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L96)) `#define UI_TOOLBAR_H`
- `UI_TITLEBAR_H` (macro, [`gui/browser_ui.c:97`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L97)) `#define UI_TITLEBAR_H`
- `UI_TABBAR_H` (macro, [`gui/browser_ui.c:98`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L98)) `#define UI_TABBAR_H`
- `UI_TAB_MIN_W` (macro, [`gui/browser_ui.c:99`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L99)) `#define UI_TAB_MIN_W`
- `UI_TAB_MAX_W` (macro, [`gui/browser_ui.c:100`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L100)) `#define UI_TAB_MAX_W`
- `UI_TAB_NEW_W` (macro, [`gui/browser_ui.c:101`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L101)) `#define UI_TAB_NEW_W`
- `UI_TAB_CLOSE_W` (macro, [`gui/browser_ui.c:102`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L102)) `#define UI_TAB_CLOSE_W`
- `UI_BTN_W` (macro, [`gui/browser_ui.c:103`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L103)) `#define UI_BTN_W`
- `UI_WIN_BTN_W` (macro, [`gui/browser_ui.c:104`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L104)) `#define UI_WIN_BTN_W`
- `UI_MARGIN` (macro, [`gui/browser_ui.c:105`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L105)) `#define UI_MARGIN`
- `UI_BTN_LEFT` (macro, [`gui/browser_ui.c:106`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L106)) `#define UI_BTN_LEFT`
- `UI_LIST_INDENT` (macro, [`gui/browser_ui.c:110`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L110)) `#define UI_LIST_INDENT`
- `UI_SCROLLBAR_W` (macro, [`gui/browser_ui.c:115`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L115)) `#define UI_SCROLLBAR_W`
- `UI_SCROLLBAR_MIN` (macro, [`gui/browser_ui.c:116`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L116)) `#define UI_SCROLLBAR_MIN`
- `UI_SCROLLBAR_PAD` (macro, [`gui/browser_ui.c:117`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L117)) `#define UI_SCROLLBAR_PAD`
- `UI_RESIZE_MARGIN` (macro, [`gui/browser_ui.c:121`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L121)) `#define UI_RESIZE_MARGIN`
- `UI_MENU_W` (macro, [`gui/browser_ui.c:126`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L126)) `#define UI_MENU_W`
- `UI_MENU_ITEM_H` (macro, [`gui/browser_ui.c:127`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L127)) `#define UI_MENU_ITEM_H`
- `UI_MENU_PAD` (macro, [`gui/browser_ui.c:128`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L128)) `#define UI_MENU_PAD`
- `UI_CHECK_SZ` (macro, [`gui/browser_ui.c:129`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L129)) `#define UI_CHECK_SZ`
- `UI_MENU_LABEL_H` (macro, [`gui/browser_ui.c:130`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L130)) `#define UI_MENU_LABEL_H`
- `UI_MENU_INPUT_H` (macro, [`gui/browser_ui.c:131`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L131)) `#define UI_MENU_INPUT_H`
- `UI_HAMBURGER_W` (macro, [`gui/browser_ui.c:132`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L132)) `#define UI_HAMBURGER_W`
- `UI_HAMBURGER_GAP` (macro, [`gui/browser_ui.c:133`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L133)) `#define UI_HAMBURGER_GAP`
- `UI_CURSOR_SIZE` (macro, [`gui/browser_ui.c:134`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L134)) `#define UI_CURSOR_SIZE`
- `UI_TOAST_PAD` (macro, [`gui/browser_ui.c:135`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L135)) `#define UI_TOAST_PAD`
- `OMNI_MAX_SUGG` (macro, [`gui/browser_ui.c:136`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L136)) `#define OMNI_MAX_SUGG`
- `UI_OMNI_ROW_H` (macro, [`gui/browser_ui.c:137`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L137)) `#define UI_OMNI_ROW_H`
- `UI_TWO_PI` (macro, [`gui/browser_ui.c:138`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L138)) `#define UI_TWO_PI`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 52
- Cross-boundary resolved imports (EXTRACTED): 49

## Connections

- [EXTRACTED] depends_on community 1 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/browser.h.
- [EXTRACTED] depends_on community 1 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/box_style.h.
- [EXTRACTED] depends_on community 1 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/svg_paint.h.
- [EXTRACTED] depends_on community 1 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/css_color.h.
- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/data_url.h.
- [EXTRACTED] depends_on community 1 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/freebug.h.
- [EXTRACTED] depends_on community 1 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/identity.h.
- [EXTRACTED] depends_on community 1 <-> 10 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/prefetch.h.
- [EXTRACTED] depends_on community 1 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/cached_fetch.h.
- [EXTRACTED] depends_on community 1 <-> 9 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/tab.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/data_url.h) (data_access)
- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/web_storage.h) (data_access)
- [layer strict] [`tests/test_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/tests/test_ui.c) (testing) -> [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/ui.h) (presentation)
- [dataflow UNCHECKED_ALLOC] [`gui/browser_ui.c:1687`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L1687) `gui_subresource_fetch` `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:1853`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L1853) `first` `dg`: `dg` assigned at line 1853 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4660`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L4660) `flow_text` `space_w`: `space_w` assigned at line 4660 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:4662`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L4662) `flow_text` `i`: `i` assigned at line 4662 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5699`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L5699) `table` `parent`: `parent` assigned at line 5699 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5700`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L5700) `table` `seen`: `seen` assigned at line 5700 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5702`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L5702) `table` `j`: `j` assigned at line 5702 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6002`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L6002) `nested_cont_basis` `total`: `total` assigned at line 6002 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6003`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L6003) `nested_cont_basis` `n_items`: `n_items` assigned at line 6003 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:7087`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L7087) `builds` `sl`: `sl` assigned at line 7087 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8810`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L8810) `defer_flush` `fw`: `fw` assigned at line 8810 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:8811`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c#L8811) `defer_flush` `ngroups`: `ngroups` assigned at line 8811 but never read afterwards.

## Open Questions

- Why do 43 file(s) lack file-level docs (e.g. [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c))? What purpose do they serve?
- What would break if the most connected file in include: browser_ui changed?
- Should include: browser_ui be split, given cohesion 0.51?

## Sources

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/browser_ui.c)
- [`gui/freedom_view.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/gui/freedom_view.c)
- [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/block_flow.h)
- [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/box_blur.h)
- [`include/download.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/download.h)
- [`include/form.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/form.h)
- [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/frame_clock.h)
- [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/hostedit.h)
- [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/interp.h)
- [`include/lazy_load.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/lazy_load.h)
- [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/pdf_export.h)
- [`include/prefs.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/prefs.h)
- [`include/profile.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/profile.h)
- [`include/shm_slots.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/shm_slots.h)
- [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/textfield.h)
- [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/ui.h)
- [`include/wl_guard.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/wl_guard.h)
- [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/include/zoom.h)
- [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/block_flow.c)
- [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/c014c9ea66348925b42ad966d9d2f26b896a8468/src/box_blur.c)
- *... and 26 more*
