# API (page 10 of 12)
Previous: [API_p9.md](Agent-API_p9)

## src/page_view.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/box_style.h), [`include/box_tree.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/box_tree.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css.h), [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css_chain.h), [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css_color.h), [`include/css_decl.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css_decl.h), [`include/css_length.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css_length.h), [`include/css_vars.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css_vars.h), [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/dom.h), [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/flex_layout.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/freedom_config.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/html_parse.h), [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/page_view.h), [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/svg_render.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/util.h)
- `cp1252_to_ucs` (function) [`src/page_view.c:91`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L91) `static unsigned int cp1252_to_ucs(unsigned char c)` -- Unicode scalar for a Windows-1252 byte (only meaningful for c >= 0x80).
- `utf8_encode` (function) [`src/page_view.c:105`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L105) `static size_t utf8_encode(unsigned int cp, char *out)` -- Encodes a BMP scalar (<= 0xFFFF, which covers all Windows-1252 targets) as * UTF-8 into out (up to 3 bytes); returns...
- `utf8_sanitized_dup` (function) [`src/page_view.c:118`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L118) `static char *utf8_sanitized_dup(const char *s)`
- `positions` (function) [`src/page_view.c:141`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L141) `* positions (cp == 0) keep the legacy '?' fallback. */ unsigned int cp = cp1252_to_ucs(c);`
- `dup_n` (function) [`src/page_view.c:152`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L152) `static char *dup_n(const char *s, size_t n)`
- `run_init_common` (function) [`src/page_view.c:166`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L166) `static void run_init_common(pv_run *r)` -- Common field initialization shared by all append helpers.
- `pv_ptrmap_slot` (function) [`src/page_view.c:302`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L302) `static size_t pv_ptrmap_slot(const pv_ptrmap *m, const void *k)`
- `pv_ptrmap_get` (function) [`src/page_view.c:312`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L312) `static int pv_ptrmap_get(const pv_ptrmap *m, const void *k, int *out)`
- `pv_ptrmap_put` (function) [`src/page_view.c:320`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L320) `static void pv_ptrmap_put(pv_ptrmap *m, const void *k, int v)`
- `pv_ptrmap_free` (function) [`src/page_view.c:342`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L342) `static void pv_ptrmap_free(pv_ptrmap *m)`
- `pv_node_map_init` (function) [`src/page_view.c:357`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L357) `static int pv_node_map_init(pv_node_map *m)`
- `pv_node_map_free` (function) [`src/page_view.c:366`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L366) `static void pv_node_map_free(pv_node_map *m)`
- `pv_node_map_build` (function) [`src/page_view.c:408`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L408) `static int pv_node_map_build(pv_node_map *m, const lxb_dom_node_t *root)` -- Builds a document-order map of all element nodes under root.
- `pv_new` (function) [`src/page_view.c:417`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L417) `pv_view *pv_new(void)`
- `pv_append` (function) [`src/page_view.c:421`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L421) `pv_status pv_append(pv_view *v, pv_kind kind, int heading, int block_break,
                    c...`
- `pv_append_image` (function) [`src/page_view.c:456`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L456) `pv_status pv_append_image(pv_view *v, int heading, int block_break,
                          con...`
- `pv_append_input` (function) [`src/page_view.c:486`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L486) `pv_status pv_append_input(pv_view *v, int heading, int block_break,
                          pv_...`
- `pv_append_video` (function) [`src/page_view.c:526`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L526) `pv_status pv_append_video(pv_view *v, int heading, int block_break,
                          con...`
- `pv_append_svg` (function) [`src/page_view.c:562`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L562) `pv_status pv_append_svg(pv_view *v, int heading, int block_break,
                        const c...`
- `pv_set_emphasis` (function) [`src/page_view.c:591`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L591) `void pv_set_emphasis(pv_view *v, int bold, int italic)`
- `pv_set_indent` (function) [`src/page_view.c:598`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L598) `void pv_set_indent(pv_view *v, int indent)`
- `pv_set_color` (function) [`src/page_view.c:603`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L603) `void pv_set_color(pv_view *v, int fg_rgb)`
- `pv_set_bgcolor` (function) [`src/page_view.c:608`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L608) `void pv_set_bgcolor(pv_view *v, int bg_rgb)`
- `pv_set_text_style` (function) [`src/page_view.c:613`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L613) `void pv_set_text_style(pv_view *v, int text_align, int font_scale, int font_abs,
                ...`
- `pv_set_grad_text` (function) [`src/page_view.c:624`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L624) `void pv_set_grad_text(pv_view *v, int n, int angle, const int *c4)`
- `pv_set_text_ext` (function) [`src/page_view.c:632`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L632) `void pv_set_text_ext(pv_view *v, const pv_text_ext *e)`
- `ignored` (function) [`src/page_view.c:673`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L673) `* source is ignored (fail-visible: never invisible text from half a
     * pattern). A real text-...`
- `pv_set_container` (function) [`src/page_view.c:688`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L688) `void pv_set_container(pv_view *v, int cont_id, int cont_display,
                      int cont_g...`
- `pv_set_row_span` (function) [`src/page_view.c:703`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L703) `void pv_set_row_span(pv_view *v, int row_span)`
- `pv_set_grid_area` (function) [`src/page_view.c:707`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L707) `void pv_set_grid_area(pv_view *v, int row_start, int col_start)`
- `pv_set_grid` (function) [`src/page_view.c:714`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L714) `void pv_set_grid(pv_view *v, const int *col_w, int n, int col_span)`
- `pv_set_grid_rows` (function) [`src/page_view.c:724`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L724) `void pv_set_grid_rows(pv_view *v, int grid_rows)`
- `pv_set_cont_box` (function) [`src/page_view.c:728`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L728) `void pv_set_cont_box(pv_view *v, int cont_box_id)`
- `pv_set_flex` (function) [`src/page_view.c:732`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L732) `void pv_set_flex(pv_view *v, int flex_grow, int flex_shrink, int flex_basis,
                 int...`
- `pv_set_flex_mauto` (function) [`src/page_view.c:744`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L744) `void pv_set_flex_mauto(pv_view *v, int mauto)`
- `pv_set_cont_item` (function) [`src/page_view.c:750`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L750) `void pv_set_cont_item(pv_view *v, int cont_item)`
- `pv_set_float_w` (function) [`src/page_view.c:755`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L755) `void pv_set_float_w(pv_view *v, int float_w, int float_w_pct, int float_box,
                    ...`
- `pv_set_float` (function) [`src/page_view.c:766`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L766) `void pv_set_float(pv_view *v, int float_side, int float_id, int float_clear,
                int ...`
- `pv_set_box` (function) [`src/page_view.c:788`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L788) `void pv_set_box(pv_view *v, int box_l, int box_r, int box_w,
                int box_center, int ...`
- `pv_set_box_pct` (function) [`src/page_view.c:800`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L800) `void pv_set_box_pct(pv_view *v, int box_w_pct, int box_l_pct, int box_r_pct,
                    ...`
- `pv_set_box_maxw` (function) [`src/page_view.c:811`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L811) `void pv_set_box_maxw(pv_view *v, int box_mw, int box_mw_pct)`
- `pv_set_ua_tag` (function) [`src/page_view.c:818`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L818) `void pv_set_ua_tag(pv_view *v, int ua_tag)`
- `pv_set_node_id` (function) [`src/page_view.c:824`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L824) `void pv_set_node_id(pv_view *v, dom_node_id node_id)`
- `pv_set_block_id` (function) [`src/page_view.c:829`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L829) `void pv_set_block_id(pv_view *v, int block_id)`
- `pv_set_own_box` (function) [`src/page_view.c:834`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L834) `void pv_set_own_box(pv_view *v, int box_id)`
- `pv_set_oof` (function) [`src/page_view.c:839`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L839) `void pv_set_oof(pv_view *v, int oof)`
- `pv_set_justify_self` (function) [`src/page_view.c:844`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L844) `void pv_set_justify_self(pv_view *v, int justify_self)`
- `pv_set_block_node` (function) [`src/page_view.c:849`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L849) `void pv_set_block_node(pv_view *v, dom_node_id id)`
- `pv_set_br_line` (function) [`src/page_view.c:854`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L854) `void pv_set_br_line(pv_view *v, int br_line)`
- `pv_set_input_checked` (function) [`src/page_view.c:859`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L859) `void pv_set_input_checked(pv_view *v, int checked)`
- `pv_set_input_placeholder` (function) [`src/page_view.c:864`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L864) `void pv_set_input_placeholder(pv_view *v, int ph_color)`
- `pv_svg_append_root_attrs` (function) [`src/page_view.c:869`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L869) `char *pv_svg_append_root_attrs(const char *markup, size_t len, const char *attrs,
               ...`
- `pv_placeholder_color` (function) [`src/page_view.c:898`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L898) `int pv_placeholder_color(const css_style *ph)`
- `pv_set_input_select_opts` (function) [`src/page_view.c:906`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L906) `void pv_set_input_select_opts(pv_view *v, const char *select_opts)`
- `pv_add_cont_def` (function) [`src/page_view.c:914`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L914) `pv_status pv_add_cont_def(pv_view *v, const pv_cont_def *d)`
- `pv_cont_count` (function) [`src/page_view.c:927`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L927) `size_t pv_cont_count(const pv_view *v)`
- `pv_cont_at` (function) [`src/page_view.c:931`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L931) `const pv_cont_def *pv_cont_at(const pv_view *v, size_t i)`
- `pv_add_box_def` (function) [`src/page_view.c:936`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L936) `pv_status pv_add_box_def(pv_view *v, const pv_box_def *d)`
- `pv_free` (function) [`src/page_view.c:949`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L949) `void pv_free(pv_view *v)`
- `pv_count` (function) [`src/page_view.c:967`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L967) `size_t pv_count(const pv_view *v)`
- `pv_at` (function) [`src/page_view.c:971`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L971) `const pv_run *pv_at(const pv_view *v, size_t i)`
- `pv_box_count` (function) [`src/page_view.c:976`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L976) `size_t pv_box_count(const pv_view *v)`
- `pv_box_at` (function) [`src/page_view.c:980`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L980) `const pv_box_def *pv_box_at(const pv_view *v, size_t i)`
- `node_next` (function) [`src/page_view.c:988`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L988) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- } size_t pv_box_count(const pv_view *v) { return (v != NULL) ? v->nbox : 0; } const pv_box_def *pv_box_at(const...
- `is_block_tag` (function) [`src/page_view.c:998`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L998) `static int is_block_tag(lxb_tag_id_t t)`
- `is_block_like` (function) [`src/page_view.c:1023`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1023) `static int is_block_like(lxb_tag_id_t t, css_display display)` -- An element should be treated as block-like (eligible for box registration, hbox, float) when its CSS display...
- `resolves` (function) [`src/page_view.c:1052`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1052) `* box_tree already resolves (R4/R8) had nothing to place -- every badge/close
 * button/tooltip w...`
- `is_block_like_style` (function) [`src/page_view.c:1062`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1062) `static int is_block_like_style(lxb_tag_id_t t, const css_style *cs)` -- is_block_like with the out-of-flow coercion applied.
- `generates_box` (function) [`src/page_view.c:1074`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1074) `static int generates_box(lxb_tag_id_t t, css_display display)`
- `generates_box_style` (function) [`src/page_view.c:1086`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1086) `static int generates_box_style(lxb_tag_id_t t, const css_style *cs)` -- Form controls (input/select/textarea/button) are inline-block by default but can carry author CSS like...
- `causes_block_break` (function) [`src/page_view.c:1093`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1093) `static int causes_block_break(lxb_tag_id_t t, css_display display)` -- Returns 1 when the element should cause a block break (start a new line). display:inline-block and display:inline do...
- `paints` (function) [`src/page_view.c:1106`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1106) `* for it so its box reserves space and paints (spec/page_view.md §4 "Cajas
 * vacías"). Comment a...`
- `ua_tag_of` (function) [`src/page_view.c:1131`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1131) `static bx_ua_tag ua_tag_of(lxb_tag_id_t t)` -- User-agent box identity of a block-level element, from its lexbor tag id.
- `heading_level` (function) [`src/page_view.c:1153`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1153) `static int heading_level(lxb_tag_id_t t)`
- `is_skipped_tag` (function) [`src/page_view.c:1165`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1165) `static int is_skipped_tag(lxb_tag_id_t t)`
- `node_tag` (function) [`src/page_view.c:1186`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1186) `static lxb_tag_id_t node_tag(const lxb_dom_node_t *n)`
- `content` (function) [`src/page_view.c:1191`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1191) `* a <noscript> ancestor also suppresses content (the script would run, so the * fallback is hidden);`
- `in_skipped_subtree` (function) [`src/page_view.c:1194`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1194) `static int in_skipped_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
              ...` -- Nonzero if any ancestor up to base is a non-rendered container.
- `font_color_attr` (function) [`src/page_view.c:1231`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1231) `static int font_color_attr(lxb_dom_element_t *el)`
- `bgcolor_attr` (function) [`src/page_view.c:1237`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1237) `static int bgcolor_attr(lxb_dom_element_t *el)` -- Legacy bgcolor attribute (body/table/tr/td), the background twin of <font * color>: pre-CSS sites (Hacker News'...
- `address` (function) [`src/page_view.c:1259`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1259) `* registry accepts must be one the solver can address (include/box_tree.h). */ _Static_assert(PV_MAX_BOXES <=...`
- `child` (function) [`src/page_view.c:1267`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1267) `* child (NULL = anonymous item: text directly inside the container);`
- `id` (function) [`src/page_view.c:1291`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1291) `* group id (-1 = the nearest IS the outermost: single-level float, the * painter's old path);`
- `item_ordinal` (function) [`src/page_view.c:1359`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1359) `static int item_ordinal(pv_item_track *tr, int cid, const lxb_dom_node_t *item)` -- Ordinal for a run of container `cid` whose direct-child item is `item` (NULL = * anonymous: every such run is its...
- `it` (function) [`src/page_view.c:1388`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1388) `* it (they inherit in CSS). list_style drives the <li> marker (structural);`
- `pv_content_hidden` (function) [`src/page_view.c:1392`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1392) `int pv_content_hidden(int box_hidden, int run_visibility)` -- The author text-presentation extensions struct (pv_text_ext) is public now (include/page_view.h): each field...
- `pv_text_ext_reset` (function) [`src/page_view.c:1398`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1398) `void pv_text_ext_reset(pv_text_ext *e)`
- `pv_text_ext_merge` (function) [`src/page_view.c:1424`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1424) `static void pv_text_ext_merge(pv_text_ext *e, const css_style *cs)` -- Merges one ancestor's resolved css_style into ext, nearest ancestor first (a field * already set is not overwritten...
- `css_has_hbox` (function) [`src/page_view.c:1486`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1486) `static int css_has_hbox(const css_style *cs)` -- True if the resolved style declares any HORIZONTAL box property, in either half of the <length-percentage>: `width...
- `pv_mauto_of` (function) [`src/page_view.c:1500`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1500) `static int pv_mauto_of(const css_style *cs)` -- Pre-resolves the horizontal box (px) into a run's wire fields: l/r insets = padding + non-auto margin of each side...
- `css_hbox_resolve` (function) [`src/page_view.c:1507`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1507) `static void css_hbox_resolve(const css_style *cs, pv_box_info *out)`
- `css_has_position` (function) [`src/page_view.c:1560`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1560) `static int css_has_position(const css_style *cs)` -- A real (non-static) position makes a block box-carrying too, so its position/insets/ * z-index ride the box-def tree...
- `border_side_cleared` (function) [`src/page_view.c:1567`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1567) `static int border_side_cleared(int width, int style)` -- A side whose border the author zeroed (`border:0`, `border-width:0`) or switched off * (`border:none`); an unset...
- `pv_control_frame_cleared` (function) [`src/page_view.c:1573`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1573) `static int pv_control_frame_cleared(const css_style *cs)` -- The author cleared the control's frame on all four sides (pure): Firefox then paints * no native field chrome at all.
- `css_has_boxdeco` (function) [`src/page_view.c:1581`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1581) `static int css_has_boxdeco(const css_style *cs)`
- `cont_def_reset` (function) [`src/page_view.c:1725`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1725) `static void cont_def_reset(pv_cont_def *d)` -- Per-container parameters + parent linkage (2026-07-31).
- `container_id` (function) [`src/page_view.c:1744`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1744) `static int container_id(pv_container_reg *reg, const lxb_dom_node_t *node)` -- d->box_id = -1; d->item_grow = -1; d->item_shrink = -1; d->item_basis = CSS_LEN_UNSET; d->item_order =...
- `annotate_flow_run` (function) [`src/page_view.c:1832`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1832) `static void annotate_flow_run(pv_view *v, pv_container_reg *reg, pv_item_track *items,
          ...` -- Stamps the last run with its element's layout annotation: container membership and item slot, flex/grid item...
- `after_pending_emit` (function) [`src/page_view.c:1880`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1880) `static pv_status after_pending_emit(pv_view *v, pv_container_reg *reg, pv_item_track *items,
    ...`
- `trying` (function) [`src/page_view.c:1918`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1918) `* a real page passes without trying (slashdot's front page saturates it), and past
 * it box_reg_...`
- `box_reg_free` (function) [`src/page_view.c:1947`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1947) `static void box_reg_free(pv_box_reg *r)`
- `boxdef_from_style` (function) [`src/page_view.c:1956`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L1956) `static void boxdef_from_style(pv_box_def *d, const css_style *cs)` -- Fills *d (decoration + hbox + bg; parent_id defaults to -1) from a resolved style.
- `here` (function) [`src/page_view.c:2058`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2058) `* always 0 here (the engine sizes boxes by their content). An intrinsic * keyword on the block axis (CSS Sizing 3...`
- `glyphs` (function) [`src/page_view.c:2106`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2106) `* glyphs (the runs carry it as their fill source);`
- `box_reg_id` (function) [`src/page_view.c:2204`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2204) `static int box_reg_id(pv_box_reg *r, const lxb_dom_node_t *node, const css_style *cs,
           ...` -- Registers (or finds) the box for `node`. font_px is the element's COMPUTED font-size, needed because the user-agent...
- `pseudo_box_reg` (function) [`src/page_view.c:2233`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2233) `static int pseudo_box_reg(pv_box_reg *r, const lxb_dom_node_t *el, int which,
                   ...` -- Registers (or finds) the GENERATED box of el's ::before / ::after (which = CSS_PSEUDO_BEFORE / CSS_PSEUDO_AFTER)...
- `pseudo_generates_box` (function) [`src/page_view.c:2254`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2254) `static int pseudo_generates_box(const css_style *ps)` -- True iff a generated box paints or sizes something of its own: the same gate as any element's box, plus a declared...
- `pseudo_is_oof` (function) [`src/page_view.c:2267`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2267) `static int pseudo_is_oof(const css_style *ps)`
- `pseudo_is_block` (function) [`src/page_view.c:2271`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2271) `static int pseudo_is_block(const css_style *ps)`
- `pseudo_key` (function) [`src/page_view.c:2277`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2277) `static const void *pseudo_key(const lxb_dom_node_t *el, int which)` -- return css_has_boxdeco(ps) || ps->width > 0 || ps->pct[CSS_PCT_WIDTH] > 0 || ps->background >= 0 ||...
- `pv_ptr_hash` (function) [`src/page_view.c:2344`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2344) `static size_t pv_ptr_hash(const void *p)`
- `pv_cache_reindex` (function) [`src/page_view.c:2352`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2352) `static void pv_cache_reindex(pv_style_cache *c)`
- `pv_style_cache_free` (function) [`src/page_view.c:2388`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2388) `static void pv_style_cache_free(pv_style_cache *c)`
- `pv_style_cache_reserve` (function) [`src/page_view.c:2407`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2407) `static void pv_style_cache_reserve(pv_style_cache *c, size_t n)` -- Sizes an EMPTY cache for n elements up front.
- `pv_cache_find` (function) [`src/page_view.c:2432`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2432) `static long pv_cache_find(const pv_style_cache *cache, const lxb_dom_node_t *node)` -- cch_element_style(el, sheet), memoized in *cache.
- `pv_cached_font_px` (function) [`src/page_view.c:2447`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2447) `static double pv_cached_font_px(const pv_style_cache *cache, const lxb_dom_node_t *node)` -- The COMPUTED font-size memoized for `node`, or 0 when it is not in the cache (no cache, or the element's style was...
- `pv_cache_put` (function) [`src/page_view.c:2452`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2452) `static void pv_cache_put(pv_style_cache *cache, const lxb_dom_node_t *node,
                     ...`
- `pv_var_push` (function) [`src/page_view.c:2502`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2502) `static const cvr_chain *pv_var_push(pv_style_cache *cache, cvr_table *own,
                      ...` -- Takes ownership of *own (left zeroed) as a new chain node over `parent`. * Returns the node's chain, or `parent`...
- `pv_parent_element` (function) [`src/page_view.c:2523`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2523) `static lxb_dom_element_t *pv_parent_element(lxb_dom_element_t *el)` -- cache->vn = g; cache->vncap = nc; } pv_var_node *n = (pv_var_node *)calloc(1, sizeof *n); if (n == NULL) {...
- `cached_element_style_ref` (function) [`src/page_view.c:2600`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2600) `static const css_style *cached_element_style_ref(lxb_dom_element_t *el, const css_sheet *sheet,
 ...` -- The same, returning a pointer to the memoized entry instead of a copy: css_style is ~7 KB, and the ancestor/subtree...
- `cached_element_style` (function) [`src/page_view.c:2683`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2683) `static css_style cached_element_style(lxb_dom_element_t *el, const css_sheet *sheet,
            ...`
- `col_free_share` (function) [`src/page_view.c:2744`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2744) `static int col_free_share(const lxb_dom_node_t *el, const css_style *cs, const css_sheet *sheet, pv_style_cache...` -- box_reg_id plus the line alignment an inline-level box needs (see * pv_box_def.line_align).
- `inherited_text_color` (function) [`src/page_view.c:2750`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2750) `static int inherited_text_color(const lxb_dom_node_t *node, const css_sheet *sheet,
             ...` -- The computed `color` of an element: its own declaration, else its nearest ancestor's (`color` inherits). -1 when no...
- `box_reg_id_ex` (function) [`src/page_view.c:2761`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2761) `static int box_reg_id_ex(pv_box_reg *r, const lxb_dom_node_t *node, const css_style *cs,
        ...`
- `none` (function) [`src/page_view.c:2766`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2766) `* inherited when it declares none (every hamburger bar and divider drawn as * a coloured empty box). A box cannot...`
- `cached_pseudo_style` (function) [`src/page_view.c:2799`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2799) `static css_style cached_pseudo_style(lxb_dom_element_t *el, const css_sheet *sheet,
             ...` -- The ::before/::after generated box's style of el (spec/page_view.md "Cajas generadas"): resolved against el's...
- `subtree_is_oof` (function) [`src/page_view.c:2817`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2817) `static int subtree_is_oof(const lxb_dom_node_t *el, const css_sheet *sheet,
                     ...` -- True iff the element itself is out of flow (position:absolute/fixed) or descends from one.
- `size` (function) [`src/page_view.c:2837`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2837) `* viewBox natural size (~100px) instead of the CSS 40px, blowing up flex rows. */
static void app...`
- `css_replaced_h_fixed` (function) [`src/page_view.c:2846`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2846) `static int css_replaced_h_fixed(lxb_dom_element_t *el, const css_sheet *sheet,
                  ...` -- flat model, and auto keeps the intrinsic/attribute size (so the common `img{max-width:100%;height:auto}` rule does...
- `builder` (function) [`src/page_view.c:2864`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2864) `* unresolvable in this flat builder (no containing width in hand). box-sizing:border-box
 * (the ...`
- `css_to_fx_justify` (function) [`src/page_view.c:2893`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2893) `static int css_to_fx_justify(css_justify j)` -- Maps a css_justify (resolved by the css cascade) to a flex_layout fx_justify. * Unset / start / unknown all fall to...
- `is_bold_tag` (function) [`src/page_view.c:2912`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2912) `static int is_bold_tag(lxb_tag_id_t t)` -- Tags the user-agent sheet renders bold.
- `is_italic_tag` (function) [`src/page_view.c:2917`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2917) `static int is_italic_tag(lxb_tag_id_t t)`
- `is_inline_level_style` (function) [`src/page_view.c:2954`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2954) `static int is_inline_level_style(lxb_tag_id_t t, const css_style *cs)` -- Inline-level box (CSS 2.1 9.2.2): display inline or inline-block, or a tag the UA * sheet makes inline, and not...
- `in_mixed_line` (function) [`src/page_view.c:2962`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2962) `static int in_mixed_line(const lxb_dom_node_t *p, const css_sheet *sheet,
                       ...` -- True when `p` shares a line with inline content: a sibling that is non-blank text * or an inline-level element.
- `children_all_inline_block` (function) [`src/page_view.c:2978`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L2978) `static int children_all_inline_block(const lxb_dom_node_t *p, const css_sheet *sheet,
           ...`
- `col_has_free_space` (function) [`src/page_view.c:3003`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3003) `static int col_has_free_space(const css_style *cs)` -- True iff a column can have FREE space on its main axis: a px height or a px min-height floor.
- `flex_column_flows_as_block` (function) [`src/page_view.c:3017`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3017) `static int flex_column_flows_as_block(const lxb_dom_node_t *el, const css_style *cs,
            ...`
- `flex_column_flows_as_block_uncached` (function) [`src/page_view.c:3026`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3026) `static int flex_column_flows_as_block_uncached(const lxb_dom_node_t *el, const css_style *cs,
   ...`
- `fold_column_gap` (function) [`src/page_view.c:3094`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3094) `static void fold_column_gap(const lxb_dom_node_t *el, css_style *cs,
                            ...` -- The gap of a column that flows as block (above) is the space BETWEEN its items (Flexbox 8.1), so every item but the...
- `column_gap_candidate` (function) [`src/page_view.c:3119`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3119) `static int column_gap_candidate(const lxb_dom_node_t *el, const css_sheet *sheet,
               ...` -- Cheap prefilter: could fold_column_gap change this element's style?
- `is_layout_container` (function) [`src/page_view.c:3129`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3129) `static int is_layout_container(const lxb_dom_node_t *el, const css_style *cs,
                   ...` -- Cheap prefilter: could fold_column_gap change this element's style?
- `css_has_hmargin` (function) [`src/page_view.c:3155`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3155) `static int css_has_hmargin(const css_style *cs)` -- A flex/grid ITEM: its parent element is a layout container.
- `item_sizes_itself` (function) [`src/page_view.c:3184`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3184) `static int item_sizes_itself(const lxb_dom_node_t *el, const css_style *cs,
                     ...`
- `li_is_list_item` (function) [`src/page_view.c:3200`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3200) `static int li_is_list_item(const lxb_dom_node_t *li, const css_sheet *sheet,
                    ...` -- A marker is generated by a `display:list-item` box (CSS Lists 3 3.1), which is what the UA sheet makes an <li>; an...
- `pv_element_has_before` (function) [`src/page_view.c:3277`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3277) `static int pv_element_has_before(lxb_dom_node_t *n, const css_sheet *sheet,
                     ...` -- True when the element's resolved style carries ::before generated content (spec/css.md ::before/::after: only...
- `subtree_has_own_text` (function) [`src/page_view.c:3309`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3309) `static int subtree_has_own_text(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
            ...` -- True when the subtree holds no non-blank text of its own outside skipped / hidden / closed-details subtrees...
- `is_plain_wrapper` (function) [`src/page_view.c:3331`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3331) `static int is_plain_wrapper(const lxb_dom_node_t *c, const css_style *cs)` -- A plain wrapper: a generic container with no decoration and no size of its own, so * it adds nothing to its parent's...
- `element_is_content_leaf_d` (function) [`src/page_view.c:3343`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3343) `static int element_is_content_leaf_d(const lxb_dom_node_t *n, const css_sheet *sheet,
           ...`
- `media_has_source` (function) [`src/page_view.c:3369`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3369) `static int media_has_source(const lxb_dom_node_t *n)` -- Whether a <video>/<audio> names anything to play: its own `src`, or a <source> child with one.
- `element_is_content_leaf` (function) [`src/page_view.c:3383`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3383) `static int element_is_content_leaf(const lxb_dom_node_t *n, const css_sheet *sheet,
             ...`
- `resolve_context` (function) [`src/page_view.c:3397`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3397) `static void resolve_context(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
                ...`
- `outermost` (function) [`src/page_view.c:3661`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3661) `* nearest IS the outermost (single-level float, old path). */ cont->float_oid = container_id(float_reg, p);`
- `opens` (function) [`src/page_view.c:3718`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3718) `* painter applies it when the box opens (band/shared context) — seeding
             * it onto ru...`
- `css_inline_boxdeco` (function) [`src/page_view.c:3758`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3758) `css_inline_boxdeco(cs) &&
                           !is_layout_item(p, sheet, style_cache))`
- `margins` (function) [`src/page_view.c:3798`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3798) `* margins (boxdef_from_style) and the painter applies them when
                         * it ope...`
- `container` (function) [`src/page_view.c:3921`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L3921) `* membership in this container (and none in any container further out,
                 * since i...`
- `walk` (function) [`src/page_view.c:4019`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4019) `* far on this walk (they are all inside this element). */

                        /* The innermo...`
- `float` (function) [`src/page_view.c:4144`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4144) `* genuinely nested float (oid != id) takes the deferred-column path. */
    if (cont->float_oid =...`
- `sz_count` (function) [`src/page_view.c:4190`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4190) `static lxb_status_t sz_count(const lxb_char_t *data, size_t len, void *ctx)` -- Serialises an element subtree (the element itself included) into a fresh NUL-terminated buffer.
- `sz_write` (function) [`src/page_view.c:4204`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4204) `static lxb_status_t sz_write(const lxb_char_t *data, size_t len, void *ctx)`
- `serialize_subtree` (function) [`src/page_view.c:4212`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4212) `static char *serialize_subtree(const lxb_dom_node_t *n, size_t *out_len)`
- `collapse_ws` (function) [`src/page_view.c:4231`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4231) `static char *collapse_ws(const char *s, size_t n)` -- if (total == 0 || total > SV_MAX_INPUT) return NULL; char *buf = (char *)calloc(1, total + 1u); if (buf == NULL)...
- `pv_frame_marked` (function) [`src/page_view.c:4261`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4261) `static int pv_frame_marked(const lxb_dom_node_t *n)`
- `parse_dim` (function) [`src/page_view.c:4270`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4270) `static int parse_dim(const lxb_char_t *s, size_t len)`
- `present` (function) [`src/page_view.c:4287`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4287) `* when no width descriptors are present (density-only or bare URLs). */
static void srcset_best_u...`
- `srcset_slot_width` (function) [`src/page_view.c:4382`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4382) `static int srcset_slot_width(const lxb_char_t *sizes, size_t slen,
                              ...` -- Parses a sizes attribute ("(max-width: 600px) 100vw, 50vw") and returns the effective slot width in px for the given...
- `dimensions` (function) [`src/page_view.c:4428`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4428) `* viewport dimensions (data: inline detection, <picture> <source> scanning). */
static void srcse...`
- `find_body` (function) [`src/page_view.c:4460`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4460) `static lxb_dom_node_t *find_body(lxb_dom_node_t *root)`
- `find_root_els` (function) [`src/page_view.c:4473`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4473) `static pv_root_els find_root_els(lxb_dom_node_t *root)`
- `attributes` (function) [`src/page_view.c:4487`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4487) `* carries those attributes (spec/css.md, "Root matcher"). */
static int root_els_match(void *ctx,...`
- `string` (function) [`src/page_view.c:4498`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4498) `* Returns a heap string (caller frees) or NULL when neither carries a class —
 * NULL simply mean...`
- `forms_free` (function) [`src/page_view.c:4546`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4546) `static void forms_free(form_table *ft)`
- `ascii_ieq` (function) [`src/page_view.c:4553`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4553) `static int ascii_ieq(const char *s, const char *lit)` -- } form_rec; typedef struct form_table { form_rec *recs; size_t    count, cap; } form_table; static void...
- `attr_dup` (function) [`src/page_view.c:4565`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4565) `static char *attr_dup(lxb_dom_element_t *el, const char *name, size_t namelen)` -- Owned NUL-terminated copy of an attribute value, or NULL when the attribute is * absent.
- `forms_add` (function) [`src/page_view.c:4574`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4574) `static int forms_add(form_table *ft, const lxb_dom_node_t *node)` -- Owned NUL-terminated copy of an attribute value, or NULL when the attribute is * absent.
- `form_for` (function) [`src/page_view.c:4594`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4594) `static int form_for(const form_table *ft, const lxb_dom_node_t *n,
                    const lxb_...` -- } lxb_dom_element_t *el = lxb_dom_interface_element((lxb_dom_node_t *)node); char *method = attr_dup(el, "method"...
- `under_unrendered` (function) [`src/page_view.c:4610`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4610) `static int under_unrendered(const lxb_dom_node_t *n, const lxb_dom_node_t *el)` -- Nonzero if a descendant text node sits under a non-rendered element (a <style> or <script> nested in the collected...
- `collect_text` (function) [`src/page_view.c:4623`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4623) `static char *collect_text(const lxb_dom_node_t *el)` -- Concatenates the descendant text of el into an owned NUL-terminated string (the value of a <textarea> / the label of...
- `classify_input` (function) [`src/page_view.c:4647`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4647) `static pv_input_type classify_input(const char *type)`
- `li_ordinal` (function) [`src/page_view.c:4819`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4819) `static int li_ordinal(const lxb_dom_node_t *li)` -- 1-based position of an <li> among its <li> siblings (an <ol> counter, basic: the `start`/`value` attributes are out...
- `roman_marker` (function) [`src/page_view.c:4845`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4845) `static void roman_marker(int n, int upper, char *out, size_t cap)` -- int k = 0; if (n < 1) n = 1; while (n > 0 && k < (int)sizeof buf) { int r = (n - 1) % 26; buf[k++] = (char)((upper ?...
- `list_marker` (function) [`src/page_view.c:4870`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4870) `static void list_marker(int ordered, const lxb_dom_node_t *li, int list_style,
                  ...` -- Builds the list marker for the first run of an <li>.
- `node_table_role` (function) [`src/page_view.c:4911`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4911) `static bx_table_role node_table_role(const lxb_dom_node_t *n, const pv_flow_reg *fr)` -- The table role of an element: its computed `display` when that names one, else the role the HTML user-agent sheet...
- `nearest_table` (function) [`src/page_view.c:4929`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4929) `static const lxb_dom_node_t *nearest_table(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
 ...` -- const lxb_char_t *nm = lxb_dom_element_local_name(el, &nl); char tag[BX_TAG_NAME_MAX]; const char *tagp = NULL; if...
- `parent_is_table_internal` (function) [`src/page_view.c:4968`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4968) `static int parent_is_table_internal(const lxb_dom_node_t *n, const pv_flow_reg *fr)` -- Nonzero when n's DIRECT parent is table structure that is not a cell -- a table, a row group, a row or a column group.
- `nearest_cell` (function) [`src/page_view.c:4995`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L4995) `static const lxb_dom_node_t *nearest_cell(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
  ...` -- if (s->type == LXB_DOM_NODE_TYPE_TEXT && text_node_is_blank(s)) continue; if (s->type == LXB_DOM_NODE_TYPE_ELEMENT...
- `cell_has_nested_table` (function) [`src/page_view.c:5010`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5010) `static int cell_has_nested_table(const lxb_dom_node_t *cell, const pv_flow_reg *fr)` -- Nonzero if cell has a descendant table box: it is then a structural CONTAINER, not a leaf cell.
- `next_skip` (function) [`src/page_view.c:5019`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5019) `static lxb_dom_node_t *next_skip(lxb_dom_node_t *n, const lxb_dom_node_t *root)` -- Pre-order successor that does NOT descend into n's children (used to skip an * already-decided subtree during the...
- `cell_anchors` (function) [`src/page_view.c:5030`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5030) `static const lxb_dom_node_t *cell_anchors(const lxb_dom_node_t *cell, int *count)` -- First <a href> element in the cell's subtree, with *count receiving how many * such anchors exist, capped at 2 (only...
- `links` (function) [`src/page_view.c:5048`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5048) `* its links (the Hacker News case: every story link lives inside a <td>), so the
 * caller flows ...`
- `flow_table` (function) [`src/page_view.c:5069`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5069) `static int flow_table(pv_flow_reg *fr, const lxb_dom_node_t *table)`
- `in_flow_table_cell` (function) [`src/page_view.c:5081`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5081) `static int in_flow_table_cell(const lxb_dom_node_t *cell, const lxb_dom_node_t *base,
           ...`
- `table` (function) [`src/page_view.c:5090`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5090) `* FLOW table (multi-link: walked so its links survive) do NOT suppress their
 * content -- their ...`
- `table_columns` (function) [`src/page_view.c:5108`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5108) `static int table_columns(const lxb_dom_node_t *table, const pv_flow_reg *fr)` -- Grid column count of a table: the maximum number of logical columns across all its rows, computed by summing each...
- `in_hidden_subtree` (function) [`src/page_view.c:5182`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5182) `static int in_hidden_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
               ...` -- Nonzero if n or any ancestor up to base has display:none (from the <style> sheet or its inline style=). display:none...
- `in_boilerplate_subtree` (function) [`src/page_view.c:5209`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5209) `static int in_boilerplate_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base)` -- Nonzero if n or any ancestor up to base is page boilerplate (<nav>/<header>/ <footer>/<aside>).
- `in_closed_details_subtree` (function) [`src/page_view.c:5224`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5224) `static int in_closed_details_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base)` -- Nonzero if n or any ancestor up to base is inside a <details> without an `open` attribute and n is NOT inside its...
- `pv_build` (function) [`src/page_view.c:5244`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5244) `pv_status pv_build(const hp_document *doc, pv_view **out)`
- `pv_build_ex` (function) [`src/page_view.c:5248`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5248) `pv_status pv_build_ex(const hp_document *doc, int js_enabled, pv_view **out)`
- `pv_build_full` (function) [`src/page_view.c:5252`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5252) `pv_status pv_build_full(const hp_document *doc, int js_enabled, int reader,
                     ...`
- `annotate_replaced_run` (function) [`src/page_view.c:5274`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5274) `static void annotate_replaced_run(pv_view *v, pv_container_reg *reg,
                            ...` -- Attaches the layout membership a replaced run needs to take part in its surroundings: flex/grid container identity...
- `pv_root_insets` (function) [`src/page_view.c:5349`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5349) `void pv_root_insets(const css_style *body, int out[4])`
- `collect_page_css` (function) [`src/page_view.c:5359`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5359) `static char *collect_page_css(lxb_dom_node_t *root, const char *extern_css,
                     ...`
- `pv_build_styled` (function) [`src/page_view.c:5388`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5388) `pv_status pv_build_styled(const hp_document *doc, int js_enabled, int reader,
                   ...`
- `inside` (function) [`src/page_view.c:5505`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5505) `* page inside (the top one collapses with the first child's margin), so a * margin-only body stays box-less. */...`
- `control` (function) [`src/page_view.c:5814`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5814) `* caret_color tints the caret of the focused control (2026-07-10). */ pv_set_text_ext(v, &ctl_ext);`
- `px` (function) [`src/page_view.c:5992`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L5992) `* the viewBox extent for intrinsic px (slashdot social-icon balloon). */
                if (iw <...`
- `band` (function) [`src/page_view.c:6058`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6058) `* run: without its float annotation it cut the band (the icon row of a * `float:right` social list became one float...`
- `height` (function) [`src/page_view.c:6085`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6085) `* times its height (jkanime's donghuas/ovas panes). */ lxb_dom_element_t *el = lxb_dom_interface_element(n);`
- `block_id` (function) [`src/page_view.c:6243`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6243) `* box block_id (spec/float.md §7d, slashdot rail): without an * anchor the layout layer cannot position it and it...`
- `URL` (function) [`src/page_view.c:6384`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6384) `* path resolves it against the page URL (ln_resolve). */ lxb_dom_element_t *el = lxb_dom_interface_element(n);`
- `block` (function) [`src/page_view.c:6672`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6672) `* block (Gecko): it never resolves as its own block here. */ int opens_line = block != n && (pending_break || block...`
- `flow` (function) [`src/page_view.c:6850`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6850) `* it is removed from flow (CSS 2.1 9.7), so neither a block change nor * a pending break may flush the band through...`
- `engine` (function) [`src/page_view.c:6956`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6956) `* layout engine (contiguous item gather) drops every cell onto its own row and
         * a 2-col...`
- `line` (function) [`src/page_view.c:6965`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L6965) `* to paint an empty line (Wikipedia: 412 such runs = ~11000px of blank page);`
- `pv_css_drops` (function) [`src/page_view.c:7098`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L7098) `pv_status pv_css_drops(const hp_document *doc, int prefers_dark,
                       const cha...` -- Diagnostic counterpart to pv_build_styled: same document, same collected CSS text, same @media/root-scope context...
- `pv_computed_new` (function) [`src/page_view.c:7132`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L7132) `pv_computed *pv_computed_new(const hp_document *doc, int prefers_dark, const char *extern_css,
  ...`
- `pv_computed_get` (function) [`src/page_view.c:7151`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L7151) `int pv_computed_get(pv_computed *pc, const void *native_el, css_style *st,
                    do...`
- `pv_computed_free` (function) [`src/page_view.c:7173`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/page_view.c#L7173) `void pv_computed_free(pv_computed *pc)`

## src/pdf_export.c
Depends on: [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/pdf_export.h)
- `pe_safe_basename` (function) [`src/pdf_export.c:25`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pdf_export.c#L25) `pe_status pe_safe_basename(const char *title, char *out, size_t outsz)`
- `pe_build_path_ext` (function) [`src/pdf_export.c:66`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pdf_export.c#L66) `pe_status pe_build_path_ext(const char *dir, const char *title, const char *ext,
                ...`
- `pe_build_path` (function) [`src/pdf_export.c:91`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pdf_export.c#L91) `pe_status pe_build_path(const char *dir, const char *title, char *out, size_t outsz)`
- `pe_paginate` (function) [`src/pdf_export.c:95`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pdf_export.c#L95) `size_t pe_paginate(const double *tops, const double *heights, size_t n,
                   double...`

## src/perf_trace.c
Depends on: [`include/perf_trace.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/perf_trace.h)
- `pt_init` (function) [`src/perf_trace.c:16`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L16) `void pt_init(pt_trace *t)`
- `pt_elapsed_us` (function) [`src/perf_trace.c:21`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L21) `uint64_t pt_elapsed_us(uint64_t start_us, uint64_t end_us)`
- `pt_record` (function) [`src/perf_trace.c:26`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L26) `void pt_record(pt_trace *t, pt_stage stage, uint64_t elapsed_us)`
- `pt_count` (function) [`src/perf_trace.c:35`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L35) `size_t pt_count(const pt_trace *t, pt_stage stage)`
- `pt_last_us` (function) [`src/perf_trace.c:40`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L40) `uint64_t pt_last_us(const pt_trace *t, pt_stage stage)`
- `pt_min_us` (function) [`src/perf_trace.c:49`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L49) `uint64_t pt_min_us(const pt_trace *t, pt_stage stage)`
- `pt_max_us` (function) [`src/perf_trace.c:60`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L60) `uint64_t pt_max_us(const pt_trace *t, pt_stage stage)`
- `cmp_u64` (function) [`src/perf_trace.c:71`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L71) `static int cmp_u64(const void *a, const void *b)`
- `pt_median_us` (function) [`src/perf_trace.c:79`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L79) `uint64_t pt_median_us(const pt_trace *t, pt_stage stage)`
- `pt_stage_name` (function) [`src/perf_trace.c:89`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L89) `const char *pt_stage_name(pt_stage stage)`
- `pt_format` (function) [`src/perf_trace.c:109`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/perf_trace.c#L109) `size_t pt_format(const pt_trace *t, char *buf, size_t cap)`

## src/pq_seal.c
Depends on: [`include/pq_seal.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/pq_seal.h)
- `pqs_buf_free` (function) [`src/pq_seal.c:23`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L23) `void pqs_buf_free(uint8_t *buf, size_t len)`
- `pqs_free` (function) [`src/pq_seal.c:29`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L29) `void pqs_free(pqs_keys *k)`
- `keys_wrap` (function) [`src/pq_seal.c:35`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L35) `static pqs_keys *keys_wrap(EVP_PKEY *pkey)`
- `pqs_generate` (function) [`src/pq_seal.c:42`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L42) `pqs_status pqs_generate(pqs_keys **out)`
- `pqs_export` (function) [`src/pq_seal.c:55`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L55) `pqs_status pqs_export(const pqs_keys *k, uint8_t **der, size_t *len)`
- `pqs_import` (function) [`src/pq_seal.c:68`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L68) `pqs_status pqs_import(const uint8_t *der, size_t len, pqs_keys **out)`
- `derive_key` (function) [`src/pq_seal.c:81`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L81) `static int derive_key(const uint8_t ss[PQS_SS_LEN], const uint8_t wrap[LS_KEY_LEN],
             ...` -- pqs_status pqs_import(const uint8_t *der, size_t len, pqs_keys **out) { if (der == NULL || out == NULL) return...
- `pqs_seal` (function) [`src/pq_seal.c:106`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L106) `pqs_status pqs_seal(const pqs_keys *k, const uint8_t wrap[LS_KEY_LEN],
                    const ...`
- `pqs_open` (function) [`src/pq_seal.c:147`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/pq_seal.c#L147) `pqs_status pqs_open(const pqs_keys *k, const uint8_t wrap[LS_KEY_LEN],
                    const ...`

## src/prefetch.c
Depends on: [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/import_map.h), [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/prefetch.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/url.h)
- `is_ws` (function) [`src/prefetch.c:26`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L26) `static int is_ws(char c)`
- `is_name_char` (function) [`src/prefetch.c:30`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L30) `static int is_name_char(char c)`
- `lower` (function) [`src/prefetch.c:35`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L35) `static int lower(int c)`
- `ci_starts` (function) [`src/prefetch.c:40`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L40) `static int ci_starts(const char *p, const char *end, const char *kw)` -- static int is_ws(char c) { return c == ' ' || c == '\t' || c == '\n' || c == '\r' || c == '\f'; } static int...
- `ci_find` (function) [`src/prefetch.c:49`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L49) `static const char *ci_find(const char *p, const char *end, const char *kw)` -- static int lower(int c) { return (c >= 'A' && c <= 'Z') ? c + ('a' - 'A') : c; } /* Case-insensitive: [p,end) starts...
- `ci_eq_span` (function) [`src/prefetch.c:58`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L58) `static int ci_eq_span(const char *s, size_t n, const char *kw)`
- `emit` (function) [`src/prefetch.c:120`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L120) `static void emit(pf_list *out, pf_kind kind, const char *val, size_t vlen)`
- `pf_scan` (function) [`src/prefetch.c:133`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L133) `int pf_scan(const char *html, size_t len, pf_list *out)`
- `pf_list_free` (function) [`src/prefetch.c:196`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L196) `void pf_list_free(pf_list *l)`
- `js_ident_ch` (function) [`src/prefetch.c:207`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L207) `static int js_ident_ch(char c)`
- `js_skip_ws` (function) [`src/prefetch.c:212`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L212) `static size_t js_skip_ws(const char *s, size_t i, size_t n)`
- `js_skip_string` (function) [`src/prefetch.c:219`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L219) `static size_t js_skip_string(const char *s, size_t i, size_t n)` -- /* --- ES module graph (spec/prefetch.md section 8) --- static int js_ident_ch(char c) { return (c >= 'a' && c <=...
- `js_take_spec` (function) [`src/prefetch.c:226`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L226) `static void js_take_spec(const char *s, size_t i, size_t n,
                         char (*out)[...` -- static size_t js_skip_ws(const char *s, size_t i, size_t n) { while (i < n && (s[i] == ' ' || s[i] == '\t' || s[i]...
- `pf_scan_imports` (function) [`src/prefetch.c:241`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L241) `size_t pf_scan_imports(const char *js, size_t len, char (*out)[PF_SPEC_MAX], size_t cap)`
- `pf_pool_add` (function) [`src/prefetch.c:288`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L288) `int pf_pool_add(pf_pool *p, const char *url)`
- `pf_is_js` (function) [`src/prefetch.c:311`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L311) `static int pf_is_js(const char *url, const char *ctype)`
- `pf_url_cb` (function) [`src/prefetch.c:319`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L319) `static int pf_url_cb(void *ctx, const char *base, const char *ref, char *out, size_t outsz)`
- `pf_url_shaped` (function) [`src/prefetch.c:324`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L324) `static int pf_url_shaped(const char *sp)`
- `pf_follow_imports` (function) [`src/prefetch.c:333`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L333) `static void pf_follow_imports(pf_pool *p, const char *base, const char *body, size_t len)` -- Queues the static imports of a fetched module body, resolved the way the module loader resolves them: through the...
- `pf_worker` (function) [`src/prefetch.c:349`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L349) `static void *pf_worker(void *arg)`
- `pf_pool_start` (function) [`src/prefetch.c:387`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L387) `int pf_pool_start(pf_pool *p, const char *const *urls, size_t nurls,
                  pf_fetch_f...`
- `pool_start` (function) [`src/prefetch.c:394`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L394) `static int pool_start(pf_pool *p, const char *const *urls, size_t nurls,
                      pf...` -- map (owned on success) is set BEFORE the threads start: they read it after a * fetch, unlocked, and it never changes...
- `pf_pool_take` (function) [`src/prefetch.c:444`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L444) `int pf_pool_take(pf_pool *p, const char *url, int *rc, int *status,
                 char **body,...`
- `pf_find_importmap` (function) [`src/prefetch.c:483`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L483) `int pf_find_importmap(const char *html, size_t len, size_t *start, size_t *n)`
- `pf_pool_start_page` (function) [`src/prefetch.c:504`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L504) `int pf_pool_start_page(pf_pool *p, const char *html, size_t len, const char *page_url,
          ...`
- `pf_pool_finish` (function) [`src/prefetch.c:540`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L540) `void pf_pool_finish(pf_pool *p)`
- `pf_pooled_fetch` (function) [`src/prefetch.c:561`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefetch.c#L561) `int pf_pooled_fetch(void *vctx, const char *method, const char *url,
                    const ch...`

## src/prefs.c
Depends on: [`include/prefs.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/prefs.h), [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/zoom.h)
- `url_valid` (function) [`src/prefs.c:26`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L26) `static int url_valid(const char *url)` -- A representable URL: 1..PREFS_MAX_URL-1 bytes, no control bytes, no DEL. * Space is allowed (local paths may carry...
- `title_clean` (function) [`src/prefs.c:39`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L39) `static char *title_clean(const char *src)` -- Copies src into a fresh buffer, mapping control bytes/DEL to ' ' and truncating to PREFS_MAX_TITLE bytes on a UTF-8...
- `prefs_init` (function) [`src/prefs.c:66`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L66) `void prefs_init(prefs_state *p)`
- `prefs_free` (function) [`src/prefs.c:74`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L74) `void prefs_free(prefs_state *p)`
- `bookmark_push` (function) [`src/prefs.c:91`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L91) `static prefs_status bookmark_push(prefs_state *p, const char *url, const char *title)` -- Appends a cleaned bookmark.
- `history_push_back` (function) [`src/prefs.c:109`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L109) `static prefs_status history_push_back(prefs_state *p, const char *url)` -- Appends a history entry at the BACK preserving document order (parser path; * the API path inserts at the front).
- `prefs_bookmark_index` (function) [`src/prefs.c:125`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L125) `int prefs_bookmark_index(const prefs_state *p, const char *url)`
- `prefs_bookmark_toggle` (function) [`src/prefs.c:132`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L132) `prefs_status prefs_bookmark_toggle(prefs_state *p, const char *url,
                             ...`
- `prefs_history_add` (function) [`src/prefs.c:152`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L152) `prefs_status prefs_history_add(prefs_state *p, const char *url)`
- `prefs_format` (function) [`src/prefs.c:183`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L183) `prefs_status prefs_format(const prefs_state *p, char **out, size_t *out_len)`
- `apply_kv` (function) [`src/prefs.c:231`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L231) `static void apply_kv(prefs_state *out, const char *key, long val)` -- } for (size_t i = 0; i < p->history_len; ++i) { size_t space = cap - n; if (space == 0) break; int r = snprintf(buf...
- `prefs_parse` (function) [`src/prefs.c:247`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L247) `prefs_status prefs_parse(const char *text, size_t len, prefs_state *out)`
- `ci_eq` (function) [`src/prefs.c:313`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L313) `static int ci_eq(char a, char b)`
- `ci_starts` (function) [`src/prefs.c:319`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L319) `static int ci_starts(const char *s, const char *q)`
- `ci_contains` (function) [`src/prefs.c:327`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L327) `static int ci_contains(const char *s, const char *q)`
- `url_prefix_match` (function) [`src/prefs.c:336`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L336) `static int url_prefix_match(const char *url, const char *q)` -- Prefix match as the user types it: the raw URL, past the scheme, and past a * leading "www." ("wiki" hits...
- `sugg_push` (function) [`src/prefs.c:348`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L348) `static void sugg_push(char *out, size_t row_len, int max_rows, int *n,
                      cons...` -- Prefix match as the user types it: the raw URL, past the scheme, and past a * leading "www." ("wiki" hits...
- `prefs_suggest` (function) [`src/prefs.c:357`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L357) `int prefs_suggest(const prefs_state *p, const char *query,
                  char *out, size_t ro...`
- `sb_put` (function) [`src/prefs.c:382`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L382) `static void sb_put(sbuf *b, const char *s, size_t n)`
- `sb_str` (function) [`src/prefs.c:397`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L397) `static void sb_str(sbuf *b, const char *s)`
- `sb_esc` (function) [`src/prefs.c:400`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L400) `static void sb_esc(sbuf *b, const char *s)` -- while (nc < b->len + n + 1) nc *= 2; char *nd = (char *)realloc(b->data, nc); if (nd == NULL) { b->oom = 1; return...
- `sb_link_item` (function) [`src/prefs.c:413`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L413) `static void sb_link_item(sbuf *b, const char *url, const char *label)`
- `prefs_bookmarks_page` (function) [`src/prefs.c:421`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/prefs.c#L421) `prefs_status prefs_bookmarks_page(const prefs_state *p, char **out, size_t *out_len)`

## src/profile.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/disk_store.h), [`include/profile.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/profile.h)
- `join_path` (function) [`src/profile.c:29`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L29) `static int join_path(const profile_ctx *ctx, const char *name,
                     char *out, si...`
- `keyfile_create` (function) [`src/profile.c:36`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L36) `static profile_status keyfile_create(const char *dir, const char *path,
                         ...` -- #include <unistd.h> #include <openssl/crypto.h> #include <openssl/rand.h> #define PROFILE_KEYFILE_LEN (LS_SALT_LEN +...
- `profile_open` (function) [`src/profile.c:59`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L59) `profile_status profile_open(profile_ctx *ctx, const char *dir)`
- `map_ds` (function) [`src/profile.c:98`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L98) `static profile_status map_ds(ds_status ds)`
- `profile_load` (function) [`src/profile.c:112`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L112) `profile_status profile_load(const profile_ctx *ctx, prefs_state *out)`
- `profile_save` (function) [`src/profile.c:133`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L133) `profile_status profile_save(const profile_ctx *ctx, const prefs_state *p)`
- `profile_close` (function) [`src/profile.c:149`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/profile.c#L149) `void profile_close(profile_ctx *ctx)`

## src/render_doc.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/box_style.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/css.h), [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/data_url.h), [`include/render_doc.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/render_doc.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/url.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/util.h)
- `utf8_sanitized_dup` (function) [`src/render_doc.c:28`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L28) `static char *utf8_sanitized_dup(const char *s)`
- `rd_push` (function) [`src/render_doc.c:60`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L60) `static int rd_push(rd_doc *d, rd_kind kind, int heading_level, int block_break,
                 ...` -- Appends one block, taking owned copies of text (required) and href (optional). * Returns 0 on success, -1 on...
- `rd_push_input` (function) [`src/render_doc.c:212`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L212) `static int rd_push_input(rd_doc *d, int block_break, const pv_run *r)` -- Appends an RD_INPUT block, copying text (placeholder/label), the form action * (href), and the control name/value.
- `place` (function) [`src/render_doc.c:238`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L238) `* judges it under the exact same policy an <img> already goes through: a data: * URI is judged in place (never...`
- `resolve_image_decision` (function) [`src/render_doc.c:248`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L248) `static rdp_img_decision resolve_image_decision(rdp_caps caps, const char *top_level_url,
        ...` -- Resolves raw_src (possibly relative, or a data: URI) against top_level_url and judges it under the exact same policy...
- `rd_build` (function) [`src/render_doc.c:274`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L274) `rd_status rd_build(const pv_view *view, rdp_caps caps,
                   const char *top_level_u...`
- `unset` (function) [`src/render_doc.c:685`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L685) `* background paints as if unset (no border/box-shadow-style
                 * "broken image" pla...`
- `rd_free` (function) [`src/render_doc.c:750`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L750) `void rd_free(rd_doc *d)`
- `rd_count` (function) [`src/render_doc.c:767`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L767) `size_t rd_count(const rd_doc *d)`
- `rd_at` (function) [`src/render_doc.c:771`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L771) `const rd_block *rd_at(const rd_doc *d, size_t i)`
- `rd_box_count` (function) [`src/render_doc.c:776`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L776) `size_t rd_box_count(const rd_doc *d)`
- `rd_box_at` (function) [`src/render_doc.c:780`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L780) `const pv_box_def *rd_box_at(const rd_doc *d, size_t i)`
- `rd_cont_count` (function) [`src/render_doc.c:785`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L785) `size_t rd_cont_count(const rd_doc *d)`
- `rd_cont_at` (function) [`src/render_doc.c:789`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L789) `const pv_cont_def *rd_cont_at(const rd_doc *d, size_t i)`
- `rd_kind_name` (function) [`src/render_doc.c:794`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L794) `const char *rd_kind_name(rd_kind k)`
- `rd_block_heading_level` (function) [`src/render_doc.c:808`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L808) `int rd_block_heading_level(const rd_block *b)`
- `rd_block_tag` (function) [`src/render_doc.c:819`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L819) `const char *rd_block_tag(const rd_block *b)`
- `rd_input_label` (function) [`src/render_doc.c:850`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L850) `const char *rd_input_label(int input_type)`
- `rd_input_invisible` (function) [`src/render_doc.c:870`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L870) `int rd_input_invisible(int input_type)`
- `rd_image_label` (function) [`src/render_doc.c:874`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L874) `const char *rd_image_label(rdp_img_decision d)`
- `rd_image_fail_label` (function) [`src/render_doc.c:885`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_doc.c#L885) `const char *rd_image_fail_label(img_fail_reason reason)`

## src/render_policy.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/data_url.h), [`include/render_policy.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/render_policy.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/request_policy.h)
- `rdp_caps_safe` (function) [`src/render_policy.c:17`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_policy.c#L17) `rdp_caps rdp_caps_safe(void)`
- `rdp_is_tracking_pixel` (function) [`src/render_policy.c:22`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_policy.c#L22) `int rdp_is_tracking_pixel(int w, int h)`
- `rdp_image_decision` (function) [`src/render_policy.c:28`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_policy.c#L28) `rdp_img_decision rdp_image_decision(rdp_caps caps,
                                    const char...`
- `rdp_img_reason` (function) [`src/render_policy.c:63`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_policy.c#L63) `const char *rdp_img_reason(rdp_img_decision d)`
- `rdp_images_warning` (function) [`src/render_policy.c:74`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/render_policy.c#L74) `const char *rdp_images_warning(void)`

## src/renderer.c
Depends on: [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/html_parse.h), [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/os_sandbox.h), [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/renderer.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/util.h)
- `child_render` (function) [`src/renderer.c:25`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/renderer.c#L25) `static void child_render(int wfd, const char *html, size_t len)`
- `write_full` (function) [`src/renderer.c:40`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/renderer.c#L40) `&& write_full(wfd, &tl, sizeof tl) == 0 && (tl == 0 || write_full(wfd, title, tl) == 0) && write_full(wfd, &xl...`
- `read_field` (function) [`src/renderer.c:53`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/renderer.c#L53) `static int read_field(int fd, char **out, size_t *out_len)`
- `rd_render_html` (function) [`src/renderer.c:70`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/renderer.c#L70) `rd_status rd_render_html(const char *html, size_t len, rd_result *out)`
- `rd_result_free` (function) [`src/renderer.c:120`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/renderer.c#L120) `void rd_result_free(rd_result *out)`

## src/request_policy.c
Depends on: [`include/psl_data.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/psl_data.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/include/request_policy.h)
- `lower` (function) [`src/request_policy.c:22`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L22) `static char lower(char c)`
- `ci_starts_with` (function) [`src/request_policy.c:26`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L26) `static int ci_starts_with(const char *s, const char *prefix)`
- `psl_cmp` (function) [`src/request_policy.c:36`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L36) `static int psl_cmp(const void *key, const void *elem)`
- `psl_in` (function) [`src/request_policy.c:40`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L40) `static int psl_in(const char *const *arr, size_t n, const char *key)`
- `public_suffix_labels` (function) [`src/request_policy.c:48`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L48) `static size_t public_suffix_labels(const char *host, const size_t *off, size_t n)` -- Number of labels of the public suffix (eTLD) of a lowercased host, applying the full PSL algorithm: exception rules...
- `rp_host_of` (function) [`src/request_policy.c:76`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L76) `int rp_host_of(const char *url, char *out, size_t out_size)`
- `rp_site_of` (function) [`src/request_policy.c:102`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L102) `int rp_site_of(const char *host, char *out, size_t out_size)`
- `rp_same_site` (function) [`src/request_policy.c:134`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L134) `int rp_same_site(const char *top_level_url, const char *request_url)`
- `rp_evaluate` (function) [`src/request_policy.c:143`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L143) `rp_decision rp_evaluate(const char *top_level_url, const char *request_url)`
- `hdr_lower` (function) [`src/request_policy.c:162`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L162) `static int hdr_lower(int c)`
- `hdr_name_ieq` (function) [`src/request_policy.c:164`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L164) `static int hdr_name_ieq(const char *a, size_t alen, const char *lit)`
- `hdr_name_has_prefix` (function) [`src/request_policy.c:171`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L171) `static int hdr_name_has_prefix(const char *a, size_t alen, const char *lit)`
- `hdr_token_char` (function) [`src/request_policy.c:178`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L178) `static int hdr_token_char(unsigned char c)`
- `hdr_forbidden` (function) [`src/request_policy.c:184`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L184) `static int hdr_forbidden(const char *n, size_t len)` -- static int hdr_name_has_prefix(const char *a, size_t alen, const char *lit) { size_t n = strlen(lit); if (alen < n)...
- `rp_sanitize_request_headers` (function) [`src/request_policy.c:197`](https://github.com/grisuno/FreeDom/blob/01ca900fba203d6f4c5c92ec0a895eb433ed7729/src/request_policy.c#L197) `int rp_sanitize_request_headers(const char *raw, char *out, size_t cap)`


Next: [API_p11.md](Agent-API_p11)
