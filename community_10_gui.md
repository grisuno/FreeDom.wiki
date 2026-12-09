# gui

*Community 10 | 23 files | cohesion 0.96*

## Definition

This community groups 23 file(s) rooted at `gui` with dominant language c (cohesion 0.96). Central symbols: `ALIVE`, `BALANCE_MAX_LINES`, `BOX_HIT_MAX`, `BUI_CONIC_SLICES`, `FBW_COPY_BTN_H`, `FBW_COPY_BTN_W`, `FBW_GUTTER`, `FBW_H`. Core file: [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_shared.h) (362 symbols).

## Files

### `gui` (23 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c) | c | presentation | 46 | no |
| [`gui/bui_boxes.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_boxes.c) | c | utility | 24 | no |
| [`gui/bui_container.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_container.c) | c | infrastructure | 18 | no |
| [`gui/bui_docflow.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c) | c | utility | 18 | no |
| [`gui/bui_events.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_events.c) | c | infrastructure | 38 | no |
| [`gui/bui_export.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_export.c) | c | utility | 30 | no |
| [`gui/bui_fetch.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_fetch.c) | c | utility | 48 | no |
| [`gui/bui_flow.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_flow.c) | c | utility | 16 | no |
| [`gui/bui_frame.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_frame.c) | c | utility | 22 | no |
| [`gui/bui_freebug.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_freebug.c) | c | utility | 37 | no |
| [`gui/bui_hit.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_hit.c) | c | utility | 39 | no |
| [`gui/bui_items.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_items.c) | c | utility | 45 | no |
| [`gui/bui_keys.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_keys.c) | c | utility | 43 | no |
| [`gui/bui_layout.h`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_layout.h) | h | presentation | 82 | no |
| [`gui/bui_load.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_load.c) | c | utility | 64 | no |
| [`gui/bui_media.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_media.c) | c | utility | 27 | no |
| [`gui/bui_nav.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_nav.c) | c | utility | 46 | no |
| [`gui/bui_oof.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_oof.c) | c | utility | 33 | no |
| [`gui/bui_paint.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_paint.c) | c | utility | 47 | no |
| [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_shared.h) | h | utility | 362 | no |

*... and 3 more files in this community.*


## Key Symbols

- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:10`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L10)) `#define _GNU_SOURCE`
- `now_ms` (function, [`gui/browser_ui.c:18`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L18)) `uint64_t now_ms(void)` - Owns the window lifecycle: shm buffers, the redraw entry point, the pointer, the seat/registry wirin
- `apply_theme` (function, [`gui/browser_ui.c:24`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L24)) `void apply_theme(browser_window *w)`
- `apply_zoom` (function, [`gui/browser_ui.c:38`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L38)) `void apply_zoom(browser_window *w)` - Applies a new zoom level: rebuild the theme and repaint. The page is laid out fresh from w->theme on
- `buffer_release` (function, [`gui/browser_ui.c:49`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L49)) `static void buffer_release(void *data, struct wl_buffer *wl_buffer)`
- `fb_buffer_release` (function, [`gui/browser_ui.c:60`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L60)) `static void fb_buffer_release(void *data, struct wl_buffer *wl_buffer)` - Freebug's window keeps its single buffer: its user data is the freebug window, not a * browser_windo
- `destroy_buffer` (function, [`gui/browser_ui.c:63`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L63)) `static void destroy_buffer(browser_window *w)`
- `make_slot` (function, [`gui/browser_ui.c:73`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L73)) `static int make_slot(browser_window *w, int i, size_t size, int stride)`
- `ensure_buffer` (function, [`gui/browser_ui.c:98`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L98)) `int ensure_buffer(browser_window *w)` - Selects the slot to paint into and points the legacy aliases (buffer/shm_data/cairo_surface) * at it
- `set_cursor` (function, [`gui/browser_ui.c:119`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L119)) `static void set_cursor(browser_window *w, int cur_kind)` - Applies the appropriate Wayland cursor for the given CSS cursor value. * A no-op when no themed curs
- `element` (function, [`gui/browser_ui.c:149`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L149)) `* cursor:pointer element (a JS-driven button/div, not just an <a>) shows the han`
- `update_hover` (function, [`gui/browser_ui.c:161`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L161)) `void update_hover(browser_window *w)` - The pointer shape: the page's `cursor` when it set one, else a hand over a link or * an actionable c
- `update_hover_inner` (function, [`gui/browser_ui.c:167`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L167)) `static void update_hover_inner(browser_window *w)`
- `ptr_enter` (function, [`gui/browser_ui.c:210`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L210)) `static void ptr_enter(void *d, struct wl_pointer *p, uint32_t s,`
- `ptr_leave` (function, [`gui/browser_ui.c:228`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L228)) `static void ptr_leave(void *d, struct wl_pointer *p, uint32_t s, struct wl_surfa`
- `ptr_motion` (function, [`gui/browser_ui.c:245`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L245)) `static void ptr_motion(void *d, struct wl_pointer *p, uint32_t t, wl_fixed_t x,`
- `stop_loading` (function, [`gui/browser_ui.c:276`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L276)) `int stop_loading(browser_window *w)` - Stop (spec/browser.md 3c): the in-flight navigation is superseded -- its transfer aborts at the next
- `load_current` (function, [`gui/browser_ui.c:288`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L288)) `void load_current(browser_window *w)`
- `go_omnibox` (function, [`gui/browser_ui.c:301`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L301)) `void go_omnibox(browser_window *w)` - Commits the URL bar like a real omnibox: an existing local file is opened as before; otherwise url_o
- `ptr_button` (function, [`gui/browser_ui.c:344`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L344)) `static void ptr_button(void *d, struct wl_pointer *p, uint32_t serial, uint32_t`
- `scroll_line_px` (function, [`gui/browser_ui.c:618`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L618)) `double scroll_line_px(const browser_window *w)` - /* Clicking non-input: dispatch blur on old if any. if (old_nid != DOM_NODE_NONE) dispatch_js_event(
- `scroll_max` (function, [`gui/browser_ui.c:623`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L623)) `double scroll_max(const browser_window *w)` - (void)frag_at_point(w, w->ptr_x, w->ptr_y, &hit_bid); const rd_block *proxy = submit_proxy_for_box(w
- `smooth_scroll_step` (function, [`gui/browser_ui.c:639`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L639)) `static int smooth_scroll_step(browser_window *w)` - Cancel by observation (spec/smooth_scroll.md): a scroll offset the animation did not write means ano
- `scroll_goal` (function, [`gui/browser_ui.c:650`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L650)) `double scroll_goal(browser_window *w)` - Where the page is heading: a running animation's target, else where it is. Steps * accumulate on it,
- `scroll_animate_to_ms` (function, [`gui/browser_ui.c:657`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L657)) `void scroll_animate_to_ms(browser_window *w, double target, double dur_ms)` - Scrolls the page to target (clamped to the document) over dur_ms, animated unless * disabled.
- `scroll_animate_to` (function, [`gui/browser_ui.c:675`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L675)) `void scroll_animate_to(browser_window *w, double target)`
- `ptr_axis` (function, [`gui/browser_ui.c:679`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L679)) `static void ptr_axis(void *data, struct wl_pointer *p, uint32_t time,`
- `ptr_frame` (function, [`gui/browser_ui.c:712`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L712)) `static void ptr_frame(void *d, struct wl_pointer *p)`
- `ptr_axis_source` (function, [`gui/browser_ui.c:718`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L718)) `static void ptr_axis_source(void *d, struct wl_pointer *p, uint32_t source)` - dom_node_id nid = node_at_point(w, w->ptr_x, w->ptr_y); if (nid != DOM_NODE_NONE) { dispatch_mouse_e
- `ptr_axis_stop` (function, [`gui/browser_ui.c:723`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c#L723)) `static void ptr_axis_stop(void *d, struct wl_pointer *p, uint32_t time, uint32_t`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 22
- Cross-boundary resolved imports (EXTRACTED): 1

## Connections

- [EXTRACTED] depends_on community 10 <-> 0 (strength 0.9): Extracted import edge crosses communities: gui/bui_layout.h imports gui/bui_window.h.

## Risks

- [dataflow DEAD_STORE] [`gui/bui_boxes.c:869`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_boxes.c#L869) `reconcile_boxes_below` `n`: `n` assigned at line 869 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_container.c:1024`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_container.c#L1024) `descriptor` `sb`: `sb` assigned at line 1024 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_container.c:1025`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_container.c#L1025) `descriptor` `sr`: `sr` assigned at line 1025 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_container.c:1231`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_container.c#L1231) `own` `ih`: `ih` assigned at line 1231 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_docflow.c:289`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c#L289) `position_boxes` `gx`: `gx` assigned at line 289 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_docflow.c:290`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c#L290) `position_boxes` `gy`: `gy` assigned at line 290 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_docflow.c:292`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c#L292) `position_boxes` `gh`: `gh` assigned at line 292 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_docflow.c:320`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c#L320) `position_boxes` `default_h`: `default_h` assigned at line 320 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_docflow.c:360`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c#L360) `position_boxes` `edges`: `edges` assigned at line 360 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_docflow.c:924`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c#L924) `button_box_width` `cx`: `cx` assigned at line 924 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_flow.c:106`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_flow.c#L106) `flow_text` `space_w`: `space_w` assigned at line 106 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_flow.c:108`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_flow.c#L108) `flow_text` `i`: `i` assigned at line 108 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_flow.c:638`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_flow.c#L638) `emit_replaced_row` `box_w`: `box_w` assigned at line 638 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_frame.c:317`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_frame.c#L317) `paint_screen_inflow` `ov_stack`: `ov_stack` assigned at line 317 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/bui_frame.c:318`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_frame.c#L318) `paint_screen_inflow` `ov_depth`: `ov_depth` assigned at line 318 but never read afterwards.

## Open Questions

- Why do 23 file(s) lack file-level docs (e.g. [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c))? What purpose do they serve?
- What would break if the most connected file in gui changed?
- Should gui be split, given cohesion 0.96?

## Sources

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/browser_ui.c)
- [`gui/bui_boxes.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_boxes.c)
- [`gui/bui_container.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_container.c)
- [`gui/bui_docflow.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_docflow.c)
- [`gui/bui_events.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_events.c)
- [`gui/bui_export.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_export.c)
- [`gui/bui_fetch.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_fetch.c)
- [`gui/bui_flow.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_flow.c)
- [`gui/bui_frame.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_frame.c)
- [`gui/bui_freebug.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_freebug.c)
- [`gui/bui_hit.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_hit.c)
- [`gui/bui_items.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_items.c)
- [`gui/bui_keys.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_keys.c)
- [`gui/bui_layout.h`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_layout.h)
- [`gui/bui_load.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_load.c)
- [`gui/bui_media.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_media.c)
- [`gui/bui_nav.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_nav.c)
- [`gui/bui_oof.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_oof.c)
- [`gui/bui_paint.c`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_paint.c)
- [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/1badaceb0417eb725c0b56648dda86c206bd9ebe/gui/bui_shared.h)
- *... and 3 more*
