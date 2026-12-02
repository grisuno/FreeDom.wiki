# include: browser_ui

*Community 0 | 77 files | cohesion 0.53*

## Definition

This community groups 77 file(s) rooted at `include` with dominant language c (cohesion 0.53). Central symbols: `AA_QUEUE_MAX`, `ABSENT`, `ALIVE`, `ASCII`, `BALANCE_MAX_LINES`, `BB_BOX_MAX`, `BB_MAX_PIXELS`, `BOX_HIT_MAX`. Core file: [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c) (834 symbols). Documented purpose: libFuzzer harness for box_blur (spec/box_blur.md): a hostile mask, size, stride and sigma.

## Files

### `include` (21 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/block_flow.h) | h | utility | 4 | yes |
| [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/box_blur.h) | h | utility | 5 | yes |
| [`include/box_hit.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/box_hit.h) | h | utility | 3 | no |
| [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/data_url.h) | h | data_access | 7 | no |
| [`include/doc_title.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/doc_title.h) | h | utility | 3 | yes |

### `tests` (21 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_block_flow.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/tests/test_block_flow.c) | c | testing | 8 | no |
| [`tests/test_box_blur.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/tests/test_box_blur.c) | c | testing | 15 | no |
| [`tests/test_box_hit.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/tests/test_box_hit.c) | c | testing | 5 | no |
| [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/tests/test_data_url.c) | c | testing | 26 | no |
| [`tests/test_doc_title.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/tests/test_doc_title.c) | c | testing | 7 | yes |

### `src` (20 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/block_flow.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/block_flow.c) | c | utility | 4 | yes |
| [`src/box_blur.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/box_blur.c) | c | utility | 9 | no |
| [`src/box_hit.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/box_hit.c) | c | utility | 1 | no |
| [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/data_url.c) | c | data_access | 11 | no |
| [`src/doc_title.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/doc_title.c) | c | utility | 12 | yes |

### `fuzz` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_box_blur.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_blur.c) | c | utility | 2 | yes |
| [`fuzz/fuzz_box_hit.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_hit.c) | c | utility | 3 | no |
| [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_data_url.c) | c | data_access | 1 | no |
| [`fuzz/fuzz_doc_title.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_doc_title.c) | c | utility | 1 | yes |

### `gui` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c) | c | presentation | 834 | no |

*... and 57 more files in this community.*


## Key Symbols

- `ref_line` (function, [`fuzz/fuzz_box_blur.c:12`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_blur.c#L12)) `static void ref_line(unsigned char *p, int n, int step, int bw, unsigned char *t`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_box_blur.c:25`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_blur.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `MAXR` (macro, [`fuzz/fuzz_box_hit.c:13`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_hit.c#L13)) `#define MAXR`
- `valid_in` (function, [`fuzz/fuzz_box_hit.c:15`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_hit.c#L15)) `static int valid_in(const bh_rect *b, double px, double py)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_box_hit.c:22`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_hit.c#L22)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `worker` (function, [`fuzz/fuzz_data_url.c:6`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_data_url.c#L6)) `* confined tab worker (OP_DECODE_IMAGE_B64) on bytes the parent only sliced, nev`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_doc_title.c:26`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_doc_title.c#L26)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_exact_key.c:22`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_exact_key.c#L22)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `MAXP` (macro, [`fuzz/fuzz_find_text.c:9`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_find_text.c#L9)) `#define MAXP`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_find_text.c:11`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_find_text.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_group_index.c:9`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_group_index.c#L9)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fr` (function, [`fuzz/fuzz_img_memo.c:12`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_img_memo.c#L12)) `static void fr(void *v)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_img_memo.c:14`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_img_memo.c#L14)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `KEYS` (macro, [`fuzz/fuzz_mask_cache.c:13`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_mask_cache.c#L13)) `#define KEYS`
- `key_for` (function, [`fuzz/fuzz_mask_cache.c:15`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_mask_cache.c#L15)) `static mkc_key key_for(unsigned id, int w, int h)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_mask_cache.c:21`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_mask_cache.c#L21)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `POOL` (macro, [`fuzz/fuzz_nav_token.c:11`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_nav_token.c#L11)) `#define POOL`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_nav_token.c:13`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_nav_token.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `take` (function, [`fuzz/fuzz_smooth_scroll.c:11`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_smooth_scroll.c#L11)) `static double take(const uint8_t **d, size_t *n)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_smooth_scroll.c:18`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_smooth_scroll.c#L18)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_CAP` (macro, [`fuzz/fuzz_text_shape.c:23`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_text_shape.c#L23)) `#define FZ_CAP`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_text_shape.c:25`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_text_shape.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `glyph` (function, [`fuzz/fuzz_text_shape.c:54`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_text_shape.c#L54)) `* one lacks a glyph (spec/text_shape.md 8);`
- `ASCII` (function, [`fuzz/fuzz_text_shape.c:56`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_text_shape.c#L56)) `* printable ASCII (one run, the requested face) the two must agree. */ double m`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont.c:11`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_webfont.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_GLYPHS` (macro, [`fuzz/fuzz_webfont_register.c:24`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_webfont_register.c#L24)) `#define FZ_GLYPHS`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont_register.c:26`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_webfont_register.c#L26)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `_GNU_SOURCE` (macro, [`gui/browser_ui.c:12`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L12)) `#define _GNU_SOURCE`
- `UI_TOOLBAR_H` (macro, [`gui/browser_ui.c:119`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L119)) `#define UI_TOOLBAR_H`
- `UI_MARGIN` (macro, [`gui/browser_ui.c:120`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L120)) `#define UI_MARGIN`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 85
- Cross-boundary resolved imports (EXTRACTED): 75

## Connections

- [EXTRACTED] depends_on community 0 <-> 1 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/anchor.h.
- [EXTRACTED] depends_on community 0 <-> 17 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/scroll_req.h.
- [EXTRACTED] depends_on community 0 <-> 7 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/browser.h.
- [EXTRACTED] depends_on community 0 <-> 14 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/table_layout.h.
- [EXTRACTED] depends_on community 0 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/box_style.h.
- [EXTRACTED] depends_on community 0 <-> 2 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/compositor.h.
- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/svg_paint.h.
- [EXTRACTED] depends_on community 0 <-> 11 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/download.h.
- [EXTRACTED] depends_on community 0 <-> 13 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/fb_panes.h.
- [EXTRACTED] depends_on community 0 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/identity.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/data_url.h) (data_access)
- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/web_storage.h) (data_access)
- [layer strict] [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/data_url.h) (data_access)
- [layer strict] [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/data_url.h) (data_access)
- [dataflow UNCHECKED_ALLOC] [`gui/browser_ui.c:1883`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L1883) `gui_sub_perform` `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:2122`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L2122) `first` `dg`: `dg` assigned at line 2122 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5294`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L5294) `flow_text` `space_w`: `space_w` assigned at line 5294 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:5296`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L5296) `flow_text` `i`: `i` assigned at line 5296 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6397`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6397) `table` `parent`: `parent` assigned at line 6397 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6398`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6398) `table` `seen`: `seen` assigned at line 6398 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6400`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6400) `table` `j`: `j` assigned at line 6400 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6573`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6573) `measure_item_w_at` `atom_line_max`: `atom_line_max` assigned at line 6573 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6604`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6604) `measure_item_w_at` `rw`: `rw` assigned at line 6604 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6824`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6824) `nested_cont_basis` `total`: `total` assigned at line 6824 but never read afterwards.
- [dataflow DEAD_STORE] [`gui/browser_ui.c:6825`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c#L6825) `nested_cont_basis` `n_items`: `n_items` assigned at line 6825 but never read afterwards.

## Open Questions

- Why do 51 file(s) lack file-level docs (e.g. [`fuzz/fuzz_box_hit.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_hit.c))? What purpose do they serve?
- What would break if the most connected file in include: browser_ui changed?
- Should include: browser_ui be split, given cohesion 0.53?

## Sources

- [`fuzz/fuzz_box_blur.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_blur.c)
- [`fuzz/fuzz_box_hit.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_box_hit.c)
- [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_data_url.c)
- [`fuzz/fuzz_doc_title.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_doc_title.c)
- [`fuzz/fuzz_exact_key.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_exact_key.c)
- [`fuzz/fuzz_find_text.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_find_text.c)
- [`fuzz/fuzz_group_index.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_group_index.c)
- [`fuzz/fuzz_img_memo.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_img_memo.c)
- [`fuzz/fuzz_mask_cache.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_mask_cache.c)
- [`fuzz/fuzz_nav_token.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_nav_token.c)
- [`fuzz/fuzz_smooth_scroll.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_smooth_scroll.c)
- [`fuzz/fuzz_text_shape.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_text_shape.c)
- [`fuzz/fuzz_webfont.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_webfont.c)
- [`fuzz/fuzz_webfont_register.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/fuzz/fuzz_webfont_register.c)
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/gui/browser_ui.c)
- [`include/block_flow.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/block_flow.h)
- [`include/box_blur.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/box_blur.h)
- [`include/box_hit.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/box_hit.h)
- [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/data_url.h)
- [`include/doc_title.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/doc_title.h)
- *... and 57 more*
