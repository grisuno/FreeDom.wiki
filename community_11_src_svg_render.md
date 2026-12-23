# src: svg_render

*Community 11 | 24 files | cohesion 0.47*

## Definition

This community groups 24 file(s) rooted at `src` with dominant language c (cohesion 0.47). Central symbols: `BAR`, `DOT_PAGE`, `DU_MAX_ENCODED_LEN`, `ERR_FILE`, `FF_HEAD`, `FREEDOM_BIN`, `FREEDOM_DATA_URL_H`, `FREEDOM_IMAGE_DECODE_H`. Core file: [`tests/test_freedom.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_freedom.c) (148 symbols). Documented purpose: page_menu (pm_) -- the right-click menu. spec/page_menu.md..

## Files

### `src` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/data_url.c) | c | data_access | 11 | no |
| [`src/image_decode.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/image_decode.c) | c | utility | 27 | no |
| [`src/image_loader.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/image_loader.c) | c | utility | 12 | no |
| [`src/js_canvas.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/js_canvas.c) | c | utility | 43 | no |
| [`src/page_menu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/page_menu.c) | c | presentation | 12 | yes |
| [`src/svg_paint.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/svg_paint.c) | c | utility | 11 | yes |

### `include` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/data_url.h) | h | data_access | 7 | no |
| [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/image_decode.h) | h | utility | 14 | no |
| [`include/page_menu.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/page_menu.h) | h | presentation | 21 | no |
| [`include/svg_paint.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_paint.h) | h | utility | 4 | no |
| [`include/svg_raster.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_raster.h) | h | utility | 6 | no |

### `tests` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_data_url.c) | c | testing | 26 | no |
| [`tests/test_freedom.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_freedom.c) | c | testing | 148 | no |
| [`tests/test_image_decode.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_image_decode.c) | c | testing | 38 | no |
| [`tests/test_page_menu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_page_menu.c) | c | testing | 5 | yes |
| [`tests/test_svg_raster.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_svg_raster.c) | c | testing | 11 | yes |

### `fuzz` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_data_url.c) | c | data_access | 1 | no |
| [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_image_decode.c) | c | utility | 2 | no |
| [`fuzz/fuzz_svg_render.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_svg_render.c) | c | presentation | 1 | no |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/bui_pagemenu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c) | c | presentation | 31 | no |

*... and 4 more files in this community.*


## Key Symbols

- `worker` (function, [`fuzz/fuzz_data_url.c:6`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_data_url.c#L6)) `* confined tab worker (OP_DECODE_IMAGE_B64) on bytes the parent only sliced, nev`
- `poke_and_free` (function, [`fuzz/fuzz_image_decode.c:22`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_image_decode.c#L22)) `static void poke_and_free(img_pixels *px)` - Touch every claimed pixel corner so the sanitizer flags an out-of-bounds extent, * then release. Saf
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_image_decode.c:33`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_image_decode.c#L33)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_svg_render.c:24`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_svg_render.c#L24)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `_GNU_SOURCE` (macro, [`gui/bui_pagemenu.c:5`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L5)) `#define _GNU_SOURCE`
- `PMU_FONT` (macro, [`gui/bui_pagemenu.c:14`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L14)) `#define PMU_FONT`
- `PMU_PAD` (macro, [`gui/bui_pagemenu.c:15`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L15)) `#define PMU_PAD`
- `PMU_CHECK_W` (macro, [`gui/bui_pagemenu.c:16`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L16)) `#define PMU_CHECK_W`
- `PMU_INDENT` (macro, [`gui/bui_pagemenu.c:17`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L17)) `#define PMU_INDENT`
- `PMU_MIN_W` (macro, [`gui/bui_pagemenu.c:18`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L18)) `#define PMU_MIN_W`
- `PMU_MAX_W` (macro, [`gui/bui_pagemenu.c:19`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L19)) `#define PMU_MAX_W`
- `PMU_EXT_ROWS` (macro, [`gui/bui_pagemenu.c:20`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L20)) `#define PMU_EXT_ROWS`
- `page_menu` (struct, [`gui/bui_pagemenu.c:22`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L22))
- `pagemenu_close` (function, [`gui/bui_pagemenu.c:34`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L34)) `void pagemenu_close(browser_window *w)`
- `click_of` (function, [`gui/bui_pagemenu.c:45`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L45)) `static xu_ctx click_of(const struct page_menu *m)`
- `fill` (function, [`gui/bui_pagemenu.c:50`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L50)) `static void fill(browser_window *w, struct page_menu *m, pm_ctx *c, size_t only)` - w->pmenu = NULL; if (m == NULL) return; free(m->link); free(m->image); free(m->selection); free(m->p
- `place` (function, [`gui/bui_pagemenu.c:80`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L80)) `static void place(const browser_window *w, const struct page_menu *m, pm_box *b)`
- `link_address` (function, [`gui/bui_pagemenu.c:86`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L86)) `static char *link_address(const browser_window *w, const char *href)` - const pm_row *p = &m->rows[i]; double kw = p->keys[0] != '\0' ? measure_slice(cr, p->keys, strlen(p-
- `image_address` (function, [`gui/bui_pagemenu.c:95`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L95)) `static char *image_address(const browser_window *w, const char *src)`
- `fetchable` (function, [`gui/bui_pagemenu.c:102`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L102)) `static int fetchable(const char *url)`
- `field_focus` (function, [`gui/bui_pagemenu.c:104`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L104)) `void field_focus(browser_window *w, const rd_block *ctl, dom_node_id was)`
- `tell_page` (function, [`gui/bui_pagemenu.c:115`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L115)) `static void tell_page(browser_window *w, dom_node_id node, const char *type, dou` - static int fetchable(const char *url) { return url != NULL && strncmp(url, "https://", 8) == 0; } vo
- `page_hears` (function, [`gui/bui_pagemenu.c:127`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L127)) `static int page_hears(const browser_window *w)`
- `open_chrome` (function, [`gui/bui_pagemenu.c:130`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L130)) `static void open_chrome(browser_window *w, struct page_menu *m)` - double top, h; content_geometry(w, &top, &h); iq_item it; iq_item_init(&it, IQ_MOUSE, (int)node); (v
- `pagemenu_open` (function, [`gui/bui_pagemenu.c:156`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L156)) `void pagemenu_open(browser_window *w, double x, double y, int force)`
- `pagemenu_release` (function, [`gui/bui_pagemenu.c:216`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L216)) `void pagemenu_release(browser_window *w, double x, double y)`
- `pagemenu_allowed` (function, [`gui/bui_pagemenu.c:223`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L223)) `void pagemenu_allowed(browser_window *w, int prevented)`
- `pagemenu_step` (function, [`gui/bui_pagemenu.c:230`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L230)) `int pagemenu_step(browser_window *w, uint64_t now)`
- `search_for` (function, [`gui/bui_pagemenu.c:237`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L237)) `static void search_for(browser_window *w, const char *text)`
- `take` (function, [`gui/bui_pagemenu.c:246`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c#L246)) `static void take(browser_window *w, int row)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 27
- Cross-boundary resolved imports (EXTRACTED): 30

## Connections

- [EXTRACTED] depends_on community 11 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/bui_pagemenu.c imports gui/bui_shared.h.
- [EXTRACTED] depends_on community 1 <-> 11 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/svg_paint.h.

## Risks

- [layer strict] [`gui/bui_pagemenu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/data_url.h) (data_access)
- [layer strict] [`src/ext_action.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/ext_action.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/data_url.h) (data_access)
- [layer strict] [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/data_url.h) (data_access)
- [layer strict] [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/data_url.h) (data_access)
- [layer strict] [`tests/test_page_menu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_page_menu.c) (testing) -> [`include/page_menu.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/page_menu.h) (presentation)
- [layer strict] [`tests/test_page_view.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_page_view.c) (testing) -> [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_render.h) (presentation)
- [layer strict] [`tests/test_svg_render.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_svg_render.c) (testing) -> [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_render.h) (presentation)

## Open Questions

- Why do 17 file(s) lack file-level docs (e.g. [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_data_url.c))? What purpose do they serve?
- What would break if the most connected file in src: svg_render changed?
- Should src: svg_render be split, given cohesion 0.47?

## Sources

- [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_data_url.c)
- [`fuzz/fuzz_image_decode.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_image_decode.c)
- [`fuzz/fuzz_svg_render.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/fuzz/fuzz_svg_render.c)
- [`gui/bui_pagemenu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/gui/bui_pagemenu.c)
- [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/data_url.h)
- [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/image_decode.h)
- [`include/page_menu.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/page_menu.h)
- [`include/svg_paint.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_paint.h)
- [`include/svg_raster.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_raster.h)
- [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/include/svg_render.h)
- [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/data_url.c)
- [`src/image_decode.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/image_decode.c)
- [`src/image_loader.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/image_loader.c)
- [`src/js_canvas.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/js_canvas.c)
- [`src/page_menu.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/page_menu.c)
- [`src/svg_paint.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/svg_paint.c)
- [`src/svg_raster.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/svg_raster.c)
- [`src/svg_render.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/src/svg_render.c)
- [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_data_url.c)
- [`tests/test_freedom.c`](https://github.com/grisuno/FreeDom/blob/74476654583a4aae31b1d0bb8c55c8bf454c6b66/tests/test_freedom.c)
- *... and 4 more*
