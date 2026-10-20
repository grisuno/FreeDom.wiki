# include: css

*Community 2 | 50 files | cohesion 0.71*

## Definition

This community groups 50 file(s) rooted at `include` with dominant language c (cohesion 0.71). Central symbols: `AUTO_REJECT`, `AUTO_RESET`, `AUTO_RESET_NONE`, `AUTO_VALUE`, `CAR_INLINE_SPEC`, `CAR_LAYER_NAME_MAX`, `CAR_MAX_DEPTH`, `CAR_MAX_LAYERS`. Core file: [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css.c) (352 symbols). Documented purpose: libFuzzer harness for text_case (spec/text_case.md): case mapping and the.

## Files

### `include` (17 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/compositor.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h) | h | utility | 9 | no |
| [`include/css.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h) | h | utility | 140 | no |
| [`include/css_atrule.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_atrule.h) | h | utility | 10 | no |
| [`include/css_box.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_box.h) | h | utility | 26 | no |
| [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_chain.h) | h | utility | 8 | no |
| [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_color.h) | h | utility | 7 | no |

### `src` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/compositor.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/compositor.c) | c | utility | 5 | no |
| [`src/css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css.c) | c | utility | 246 | no |
| [`src/css_atrule.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css_atrule.c) | c | utility | 11 | no |
| [`src/css_box.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css_box.c) | c | utility | 51 | no |
| [`src/css_chain.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css_chain.c) | c | utility | 20 | no |
| [`src/css_color.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css_color.c) | c | utility | 27 | no |

### `tests` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_compositor.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_compositor.c) | c | testing | 21 | no |
| [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css.c) | c | testing | 352 | no |
| [`tests/test_css_atrule.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css_atrule.c) | c | testing | 10 | yes |
| [`tests/test_css_box.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css_box.c) | c | testing | 10 | no |
| [`tests/test_css_color.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css_color.c) | c | testing | 36 | no |
| [`tests/test_css_drops.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css_drops.c) | c | testing | 25 | yes |

### `fuzz` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_css.c) | c | utility | 2 | no |
| [`fuzz/fuzz_text_case.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_text_case.c) | c | utility | 1 | yes |

*... and 30 more files in this community.*


## Key Symbols

- `fuzz_root_match` (function, [`fuzz/fuzz_css.c:76`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_css.c#L76)) `static int fuzz_root_match(void *ctx, const css_sel *sel)` - Root matcher for the attribute-scoped custom-property path: a fixed <html class="theme-dark" data-co
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_css.c:90`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_css.c#L90)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_text_case.c:13`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_text_case.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_COMPOSITOR_H` (macro, [`include/compositor.h:2`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L2)) `#define FREEDOM_COMPOSITOR_H`
- `cx_layer` (enum, [`include/compositor.h:27`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L27)) - allocation: given a box's already-resolved style scalars it decides (a) whether the box establishes
- `cx_style` (struct, [`include/compositor.h:46`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L46)) - A box's resolved style, in the SAME value-spaces as css.h: position uses css_position (CSS_POS_STATI
- `position` (type_alias, [`include/compositor.h:46`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L46)) `typedef struct cx_style { int position;` - A box's resolved style, in the SAME value-spaces as css.h: position uses css_position (CSS_POS_STATI
- `cx_forms_stacking_context` (function, [`include/compositor.h:60`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L60)) `int cx_forms_stacking_context(const cx_style *s);` - Does this box establish a stacking context? (The root context is the caller's.) * NULL-safe: returns
- `cx_item` (struct, [`include/compositor.h:69`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L69)) - One box to order for painting: its layer, z-index (z_auto treated as 0 within the ZERO_Z layer), doc
- `layer` (type_alias, [`include/compositor.h:69`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L69)) `typedef struct cx_item { cx_layer layer;` - One box to order for painting: its layer, z-index (z_auto treated as 0 within the ZERO_Z layer), doc
- `cx_item_compare` (function, [`include/compositor.h:80`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L80)) `int cx_item_compare(const cx_item *a, const cx_item *b);` - Total paint order: layer ascending, then z-index ascending (auto == 0), then document order ascendin
- `cx_sort` (function, [`include/compositor.h:84`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h#L84)) `void cx_sort(cx_item *items, size_t n);` - Stable in-place sort of `items` into paint order (uses cx_item_compare). Stable: * equal keys keep t
- `FREEDOM_CSS_H` (macro, [`include/css.h:2`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L2)) `#define FREEDOM_CSS_H`
- `css_status` (enum, [`include/css.h:28`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L28))
- `css_align` (enum, [`include/css.h:34`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L34))
- `css_display` (enum, [`include/css.h:42`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L42))
- `css_justify` (enum, [`include/css.h:69`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L69))
- `CSS_GAP_MAX` (macro, [`include/css.h:80`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L80)) `#define CSS_GAP_MAX`
- `CSS_GRID_COLS_MAX` (macro, [`include/css.h:81`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L81)) `#define CSS_GRID_COLS_MAX`
- `CSS_GRID_TRACKS_MAX` (macro, [`include/css.h:82`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L82)) `#define CSS_GRID_TRACKS_MAX`
- `verbatim` (function, [`include/css.h:84`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L84)) `* the quoted row strings verbatim (flex_layout parses them);`
- `CSS_GRID_AREAS_MAX` (macro, [`include/css.h:88`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L88)) `#define CSS_GRID_AREAS_MAX`
- `CSS_GRAD_STOPS_MAX` (macro, [`include/css.h:89`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L89)) `#define CSS_GRAD_STOPS_MAX`
- `CSS_LINE_MIN` (macro, [`include/css.h:90`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L90)) `#define CSS_LINE_MIN`
- `CSS_LINE_MAX` (macro, [`include/css.h:91`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L91)) `#define CSS_LINE_MAX`
- `CSS_LINE_ABS_BASE` (macro, [`include/css.h:96`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L96)) `#define CSS_LINE_ABS_BASE`
- `CSS_LINE_ABS_MAX_PX` (macro, [`include/css.h:97`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L97)) `#define CSS_LINE_ABS_MAX_PX`
- `CSS_SVG_PAINT_NONE` (macro, [`include/css.h:98`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L98)) `#define CSS_SVG_PAINT_NONE`
- `CSS_FONT_LIST_MAX` (macro, [`include/css.h:99`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L99)) `#define CSS_FONT_LIST_MAX`
- `CSS_URL_MAX` (macro, [`include/css.h:100`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h#L100)) `#define CSS_URL_MAX`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 100
- Cross-boundary resolved imports (EXTRACTED): 40

## Connections

- [EXTRACTED] depends_on community 2 <-> 3 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_css.c imports include/flex_layout.h.
- [EXTRACTED] depends_on community 1 <-> 2 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/compositor.h.
- [EXTRACTED] depends_on community 6 <-> 2 (strength 0.9): Extracted import edge crosses communities: gui/bui_theme.c imports include/css.h.
- [EXTRACTED] depends_on community 2 <-> 4 (strength 0.9): Extracted import edge crosses communities: src/css.c imports include/webfont.h.
- [EXTRACTED] depends_on community 0 <-> 2 (strength 0.9): Extracted import edge crosses communities: src/dom.c imports include/css_chain.h.

## Risks

- [layer strict] [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/flex_layout.h) (presentation)
- [dataflow DEAD_STORE] [`src/css.c:5438`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css.c#L5438) `page_view` `had_winner`: `had_winner` assigned at line 5438 but never read afterwards.
- [dataflow DEAD_STORE] [`src/css_color.c:155`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css_color.c#L155) `parse_hex` `r`: `r` assigned at line 155 but never read afterwards.
- [dataflow DEAD_STORE] [`src/css_color.c:156`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/css_color.c#L156) `parse_hex` `g`: `g` assigned at line 156 but never read afterwards.

## Open Questions

- Why do 37 file(s) lack file-level docs (e.g. [`fuzz/fuzz_css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_css.c))? What purpose do they serve?
- What would break if the most connected file in include: css changed?
- Should include: css be split, given cohesion 0.71?

## Sources

- [`fuzz/fuzz_css.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_css.c)
- [`fuzz/fuzz_text_case.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/fuzz/fuzz_text_case.c)
- [`include/compositor.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/compositor.h)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css.h)
- [`include/css_atrule.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_atrule.h)
- [`include/css_box.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_box.h)
- [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_chain.h)
- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_color.h)
- [`include/css_decl.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_decl.h)
- [`include/css_gradient.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_gradient.h)
- [`include/css_index.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_index.h)
- [`include/css_length.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_length.h)
- [`include/css_mask.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_mask.h)
- [`include/css_mq.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_mq.h)
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_select.h)
- [`include/css_text.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_text.h)
- [`include/css_values.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_values.h)
- [`include/css_vars.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/css_vars.h)
- [`include/text_case.h`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/include/text_case.h)
- [`src/compositor.c`](https://github.com/grisuno/FreeDom/blob/aa6bae7aa56d423083abf0e979d086c193dd6e3a/src/compositor.c)
- *... and 30 more*
