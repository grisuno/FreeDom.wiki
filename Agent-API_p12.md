# API (page 12 of 14)
Previous: [API_p11.md](Agent-API_p11)

## src/prefs.c
Depends on: [`include/prefs.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/prefs.h), [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/zoom.h)
- `url_valid` (function) [`src/prefs.c:26`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L26) `static int url_valid(const char *url)` -- A representable URL: 1..PREFS_MAX_URL-1 bytes, no control bytes, no DEL. * Space is allowed (local paths may carry...
- `title_clean` (function) [`src/prefs.c:39`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L39) `static char *title_clean(const char *src)` -- Copies src into a fresh buffer, mapping control bytes/DEL to ' ' and truncating to PREFS_MAX_TITLE bytes on a UTF-8...
- `prefs_init` (function) [`src/prefs.c:66`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L66) `void prefs_init(prefs_state *p)`
- `prefs_free` (function) [`src/prefs.c:74`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L74) `void prefs_free(prefs_state *p)`
- `bookmark_push` (function) [`src/prefs.c:91`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L91) `static prefs_status bookmark_push(prefs_state *p, const char *url, const char *title)` -- Appends a cleaned bookmark.
- `history_push_back` (function) [`src/prefs.c:109`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L109) `static prefs_status history_push_back(prefs_state *p, const char *url)` -- Appends a history entry at the BACK preserving document order (parser path; * the API path inserts at the front).
- `prefs_bookmark_index` (function) [`src/prefs.c:125`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L125) `int prefs_bookmark_index(const prefs_state *p, const char *url)`
- `prefs_bookmark_toggle` (function) [`src/prefs.c:132`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L132) `prefs_status prefs_bookmark_toggle(prefs_state *p, const char *url,
                             ...`
- `prefs_history_add` (function) [`src/prefs.c:152`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L152) `prefs_status prefs_history_add(prefs_state *p, const char *url)`
- `prefs_format` (function) [`src/prefs.c:183`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L183) `prefs_status prefs_format(const prefs_state *p, char **out, size_t *out_len)`
- `apply_kv` (function) [`src/prefs.c:231`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L231) `static void apply_kv(prefs_state *out, const char *key, long val)` -- } for (size_t i = 0; i < p->history_len; ++i) { size_t space = cap - n; if (space == 0) break; int r = snprintf(buf...
- `prefs_parse` (function) [`src/prefs.c:247`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L247) `prefs_status prefs_parse(const char *text, size_t len, prefs_state *out)`
- `ci_eq` (function) [`src/prefs.c:313`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L313) `static int ci_eq(char a, char b)`
- `ci_starts` (function) [`src/prefs.c:319`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L319) `static int ci_starts(const char *s, const char *q)`
- `ci_contains` (function) [`src/prefs.c:327`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L327) `static int ci_contains(const char *s, const char *q)`
- `url_prefix_match` (function) [`src/prefs.c:336`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L336) `static int url_prefix_match(const char *url, const char *q)` -- Prefix match as the user types it: the raw URL, past the scheme, and past a * leading "www." ("wiki" hits...
- `sugg_push` (function) [`src/prefs.c:348`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L348) `static void sugg_push(char *out, size_t row_len, int max_rows, int *n,
                      cons...` -- Prefix match as the user types it: the raw URL, past the scheme, and past a * leading "www." ("wiki" hits...
- `prefs_suggest` (function) [`src/prefs.c:357`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L357) `int prefs_suggest(const prefs_state *p, const char *query,
                  char *out, size_t ro...`
- `sb_put` (function) [`src/prefs.c:382`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L382) `static void sb_put(sbuf *b, const char *s, size_t n)`
- `sb_str` (function) [`src/prefs.c:397`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L397) `static void sb_str(sbuf *b, const char *s)`
- `sb_esc` (function) [`src/prefs.c:400`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L400) `static void sb_esc(sbuf *b, const char *s)` -- while (nc < b->len + n + 1) nc *= 2; char *nd = (char *)realloc(b->data, nc); if (nd == NULL) { b->oom = 1; return...
- `sb_link_item` (function) [`src/prefs.c:413`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L413) `static void sb_link_item(sbuf *b, const char *url, const char *label)`
- `prefs_bookmarks_page` (function) [`src/prefs.c:421`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/prefs.c#L421) `prefs_status prefs_bookmarks_page(const prefs_state *p, char **out, size_t *out_len)`

## src/pres_hints.c
Depends on: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/css_color.h), [`include/pres_hints.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/pres_hints.h)
- `ph_is_space` (function) [`src/pres_hints.c:10`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L10) `static int ph_is_space(char c)`
- `ph_parse_dimension` (function) [`src/pres_hints.c:14`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L14) `int ph_parse_dimension(const char *s, size_t len, int *px, int *per_mille)`
- `ph_ci_eq` (function) [`src/pres_hints.c:42`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L42) `static int ph_ci_eq(const char *s, size_t len, const char *word)`
- `ph_align` (function) [`src/pres_hints.c:53`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L53) `static css_align ph_align(ph_attr_fn get, void *ctx)`
- `ph_width` (function) [`src/pres_hints.c:64`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L64) `static void ph_width(ph_attr_fn get, void *ctx, css_style *cs)`
- `ph_is_heading` (function) [`src/pres_hints.c:76`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L76) `static int ph_is_heading(const char *tag)`
- `ph_bgcolor` (function) [`src/pres_hints.c:81`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L81) `static void ph_bgcolor(ph_attr_fn get, void *ctx, css_style *cs)` -- const char *v = get(ctx, "width", &len); int px = 0, pm = 0; switch (ph_parse_dimension(v, len, &px, &pm)) { case 1...
- `ph_apply` (function) [`src/pres_hints.c:93`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L93) `void ph_apply(const char *tag, ph_attr_fn get, void *ctx, unsigned flags, css_style *cs)`
- `ph_parse_nonneg` (function) [`src/pres_hints.c:140`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L140) `int ph_parse_nonneg(const char *s, size_t len, int *out)`
- `ph_table_cellpadding` (function) [`src/pres_hints.c:156`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L156) `int ph_table_cellpadding(ph_attr_fn get, void *ctx)`
- `ph_cell_padding` (function) [`src/pres_hints.c:164`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/pres_hints.c#L164) `void ph_cell_padding(int cellpad, css_style *cs)`

## src/profile.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/disk_store.h), [`include/profile.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/profile.h)
- `join_path` (function) [`src/profile.c:29`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L29) `static int join_path(const profile_ctx *ctx, const char *name,
                     char *out, si...`
- `keyfile_create` (function) [`src/profile.c:36`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L36) `static profile_status keyfile_create(const char *dir, const char *path,
                         ...` -- #include <unistd.h> #include <openssl/crypto.h> #include <openssl/rand.h> #define PROFILE_KEYFILE_LEN (LS_SALT_LEN +...
- `profile_open` (function) [`src/profile.c:59`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L59) `profile_status profile_open(profile_ctx *ctx, const char *dir)`
- `map_ds` (function) [`src/profile.c:98`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L98) `static profile_status map_ds(ds_status ds)`
- `profile_load` (function) [`src/profile.c:112`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L112) `profile_status profile_load(const profile_ctx *ctx, prefs_state *out)`
- `profile_save` (function) [`src/profile.c:133`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L133) `profile_status profile_save(const profile_ctx *ctx, const prefs_state *p)`
- `profile_close` (function) [`src/profile.c:149`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/profile.c#L149) `void profile_close(profile_ctx *ctx)`

## src/render_doc.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/box_style.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/css.h), [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/data_url.h), [`include/render_doc.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/render_doc.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/url.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/util.h)
- `utf8_sanitized_dup` (function) [`src/render_doc.c:28`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L28) `static char *utf8_sanitized_dup(const char *s)`
- `rd_push` (function) [`src/render_doc.c:60`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L60) `static int rd_push(rd_doc *d, rd_kind kind, int heading_level, int block_break,
                 ...` -- Appends one block, taking owned copies of text (required) and href (optional). * Returns 0 on success, -1 on...
- `rd_push_input` (function) [`src/render_doc.c:215`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L215) `static int rd_push_input(rd_doc *d, int block_break, const pv_run *r)` -- Appends an RD_INPUT block, copying text (placeholder/label), the form action * (href), and the control name/value.
- `place` (function) [`src/render_doc.c:241`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L241) `* judges it under the exact same policy an <img> already goes through: a data: * URI is judged in place (never...`
- `resolve_image_decision` (function) [`src/render_doc.c:251`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L251) `static rdp_img_decision resolve_image_decision(rdp_caps caps, const char *top_level_url,
        ...` -- Resolves raw_src (possibly relative, or a data: URI) against top_level_url and judges it under the exact same policy...
- `too` (function) [`src/render_doc.c:282`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L282) `* that would not fit is cleared too (never truncated-and-fetched). */
static void gate_box_image_...`
- `rd_build` (function) [`src/render_doc.c:294`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L294) `rd_status rd_build(const pv_view *view, rdp_caps caps,
                   const char *top_level_u...`
- `unset` (function) [`src/render_doc.c:711`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L711) `* background paints as if unset (no border/box-shadow-style * "broken image" placeholder) -- it is decoration, not...`
- `rd_free` (function) [`src/render_doc.c:749`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L749) `void rd_free(rd_doc *d)`
- `rd_count` (function) [`src/render_doc.c:766`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L766) `size_t rd_count(const rd_doc *d)`
- `rd_at` (function) [`src/render_doc.c:770`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L770) `const rd_block *rd_at(const rd_doc *d, size_t i)`
- `rd_box_count` (function) [`src/render_doc.c:775`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L775) `size_t rd_box_count(const rd_doc *d)`
- `rd_box_at` (function) [`src/render_doc.c:779`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L779) `const pv_box_def *rd_box_at(const rd_doc *d, size_t i)`
- `rd_cont_count` (function) [`src/render_doc.c:784`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L784) `size_t rd_cont_count(const rd_doc *d)`
- `rd_cont_at` (function) [`src/render_doc.c:788`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L788) `const pv_cont_def *rd_cont_at(const rd_doc *d, size_t i)`
- `rd_kind_name` (function) [`src/render_doc.c:793`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L793) `const char *rd_kind_name(rd_kind k)`
- `rd_block_heading_level` (function) [`src/render_doc.c:807`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L807) `int rd_block_heading_level(const rd_block *b)`
- `rd_block_tag` (function) [`src/render_doc.c:818`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L818) `const char *rd_block_tag(const rd_block *b)`
- `rd_input_label` (function) [`src/render_doc.c:849`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L849) `const char *rd_input_label(int input_type)`
- `rd_input_invisible` (function) [`src/render_doc.c:869`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L869) `int rd_input_invisible(int input_type)`
- `rd_image_label` (function) [`src/render_doc.c:873`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L873) `const char *rd_image_label(rdp_img_decision d)`
- `rd_image_fail_label` (function) [`src/render_doc.c:884`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_doc.c#L884) `const char *rd_image_fail_label(img_fail_reason reason)`

## src/render_policy.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/data_url.h), [`include/render_policy.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/render_policy.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/request_policy.h)
- `rdp_caps_safe` (function) [`src/render_policy.c:17`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_policy.c#L17) `rdp_caps rdp_caps_safe(void)`
- `rdp_is_tracking_pixel` (function) [`src/render_policy.c:22`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_policy.c#L22) `int rdp_is_tracking_pixel(int w, int h)`
- `rdp_image_decision` (function) [`src/render_policy.c:28`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_policy.c#L28) `rdp_img_decision rdp_image_decision(rdp_caps caps,
                                    const char...`
- `rdp_img_reason` (function) [`src/render_policy.c:60`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_policy.c#L60) `const char *rdp_img_reason(rdp_img_decision d)`
- `rdp_images_warning` (function) [`src/render_policy.c:71`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/render_policy.c#L71) `const char *rdp_images_warning(void)`

## src/renderer.c
Depends on: [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/html_parse.h), [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/os_sandbox.h), [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/renderer.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/util.h)
- `child_render` (function) [`src/renderer.c:25`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/renderer.c#L25) `static void child_render(int wfd, const char *html, size_t len)`
- `write_full` (function) [`src/renderer.c:40`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/renderer.c#L40) `&& write_full(wfd, &tl, sizeof tl) == 0 && (tl == 0 || write_full(wfd, title, tl) == 0) && write_full(wfd, &xl...`
- `read_field` (function) [`src/renderer.c:53`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/renderer.c#L53) `static int read_field(int fd, char **out, size_t *out_len)`
- `rd_render_html` (function) [`src/renderer.c:70`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/renderer.c#L70) `rd_status rd_render_html(const char *html, size_t len, rd_result *out)`
- `rd_result_free` (function) [`src/renderer.c:120`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/renderer.c#L120) `void rd_result_free(rd_result *out)`

## src/request_policy.c
Depends on: [`include/psl_data.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/psl_data.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/request_policy.h)
- `lower` (function) [`src/request_policy.c:22`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L22) `static char lower(char c)`
- `ci_starts_with` (function) [`src/request_policy.c:26`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L26) `static int ci_starts_with(const char *s, const char *prefix)`
- `psl_cmp` (function) [`src/request_policy.c:36`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L36) `static int psl_cmp(const void *key, const void *elem)`
- `psl_in` (function) [`src/request_policy.c:40`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L40) `static int psl_in(const char *const *arr, size_t n, const char *key)`
- `public_suffix_labels` (function) [`src/request_policy.c:48`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L48) `static size_t public_suffix_labels(const char *host, const size_t *off, size_t n)` -- Number of labels of the public suffix (eTLD) of a lowercased host, applying the full PSL algorithm: exception rules...
- `rp_host_of` (function) [`src/request_policy.c:76`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L76) `int rp_host_of(const char *url, char *out, size_t out_size)`
- `rp_site_of` (function) [`src/request_policy.c:102`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L102) `int rp_site_of(const char *host, char *out, size_t out_size)`
- `rp_same_site` (function) [`src/request_policy.c:134`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L134) `int rp_same_site(const char *top_level_url, const char *request_url)`
- `rp_evaluate` (function) [`src/request_policy.c:143`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L143) `rp_decision rp_evaluate(const char *top_level_url, const char *request_url)`
- `hdr_lower` (function) [`src/request_policy.c:162`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L162) `static int hdr_lower(int c)`
- `hdr_name_ieq` (function) [`src/request_policy.c:164`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L164) `static int hdr_name_ieq(const char *a, size_t alen, const char *lit)`
- `hdr_name_has_prefix` (function) [`src/request_policy.c:171`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L171) `static int hdr_name_has_prefix(const char *a, size_t alen, const char *lit)`
- `hdr_token_char` (function) [`src/request_policy.c:178`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L178) `static int hdr_token_char(unsigned char c)`
- `hdr_forbidden` (function) [`src/request_policy.c:184`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L184) `static int hdr_forbidden(const char *n, size_t len)` -- static int hdr_name_has_prefix(const char *a, size_t alen, const char *lit) { size_t n = strlen(lit); if (alen < n)...
- `rp_sanitize_request_headers` (function) [`src/request_policy.c:197`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/request_policy.c#L197) `int rp_sanitize_request_headers(const char *raw, char *out, size_t cap)`

## src/scroll_req.c
Depends on: [`include/scroll_req.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/scroll_req.h)
- `clamp_coord` (function) [`src/scroll_req.c:10`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L10) `static int32_t clamp_coord(double v)`
- `clamp_count` (function) [`src/scroll_req.c:17`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L17) `static int32_t clamp_count(size_t n)`
- `srq_encode` (function) [`src/scroll_req.c:21`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L21) `void srq_encode(const srq_req *r, int32_t out[SRQ_WIRE_N])`
- `coord_ok` (function) [`src/scroll_req.c:33`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L33) `static int coord_ok(int32_t v)`
- `srq_decode` (function) [`src/scroll_req.c:37`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L37) `int srq_decode(const int32_t in[SRQ_WIRE_N], size_t max_handles, srq_req *out)`
- `element_scroll` (function) [`src/scroll_req.c:60`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L60) `static double element_scroll(int block, double cur, double h, double pt, double pb,
             ...` -- The element's scroll for one block alignment inside the optimal viewing region * [scroll + pt, scroll + h - pb]...
- `srq_target` (function) [`src/scroll_req.c:80`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L80) `int srq_target(const srq_req *r, const srq_view *v, double el_top, double el_bottom,
            ...`
- `srq_smooth` (function) [`src/scroll_req.c:110`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/scroll_req.c#L110) `int srq_smooth(const srq_req *r, int root_smooth)`

## src/secure_fetch.c
Depends on: [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/anti_fp.h), [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/net_guard.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/request_policy.h), [`include/secure_fetch.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/secure_fetch.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/url.h)
- `ci_starts_with` (function) [`src/secure_fetch.c:49`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L49) `static int ci_starts_with(const char *haystack, const char *prefix)` -- /* --- small helpers (no libc locale dependence) --- static int ci_equal(const char *a, const char *b) { while (*a...
- `ci_index` (function) [`src/secure_fetch.c:61`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L61) `static long ci_index(const char *haystack, const char *needle)` -- /* Case-insensitive: does haystack start with prefix? static int ci_starts_with(const char *haystack, const char...
- `sf_share_lock` (function) [`src/secure_fetch.c:77`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L77) `static void sf_share_lock(CURL *handle, curl_lock_data data,
                          curl_lock_...`
- `sf_share_unlock` (function) [`src/secure_fetch.c:83`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L83) `static void sf_share_unlock(CURL *handle, curl_lock_data data, void *userptr)`
- `sf_global_init` (function) [`src/secure_fetch.c:90`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L90) `void sf_global_init(void)`
- `sf_cookie_line_matches` (function) [`src/secure_fetch.c:118`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L118) `int sf_cookie_line_matches(const char *line, const char *host, const char *path,
                ...`
- `sf_url_host_path` (function) [`src/secure_fetch.c:173`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L173) `static int sf_url_host_path(const char *url, char *host, size_t hostsz,
                         ...` -- Extracts host + path from a validated https url into caller buffers (path defaults * to "/").
- `sf_cookie_header_for` (function) [`src/secure_fetch.c:188`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L188) `size_t sf_cookie_header_for(const char *url, char *out, size_t outsz)`
- `sf_cookie_put` (function) [`src/secure_fetch.c:217`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L217) `void sf_cookie_put(const char *url, const char *namevalue)`
- `sf_config_default` (function) [`src/secure_fetch.c:238`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L238) `sf_config sf_config_default(void)`
- `header_value_clean` (function) [`src/secure_fetch.c:267`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L267) `static int header_value_clean(const char *s)` -- c.referrer_url = NULL; c.redirect_from = NULL; c.sec_fetch_dest = NULL; c.sec_fetch_mode = NULL; c.progress_ctx =...
- `sf_user_agent_or_default` (function) [`src/secure_fetch.c:273`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L273) `const char *sf_user_agent_or_default(const char *ua)`
- `sf_accept_language_or_default` (function) [`src/secure_fetch.c:277`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L277) `const char *sf_accept_language_or_default(const char *lang)`
- `sf_impersonate_kex_groups` (function) [`src/secure_fetch.c:281`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L281) `const char *sf_impersonate_kex_groups(void)`
- `sf_impersonate_tls13_ciphers` (function) [`src/secure_fetch.c:282`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L282) `const char *sf_impersonate_tls13_ciphers(void)`
- `sf_validate_url` (function) [`src/secure_fetch.c:286`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L286) `sf_status sf_validate_url(const char *url)`
- `sf_url_is_http` (function) [`src/secure_fetch.c:294`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L294) `static int sf_url_is_http(const char *url)` -- Nonzero iff url is "http://host..." (case-insensitive) with a non-empty host.
- `sf_check_tls_version` (function) [`src/secure_fetch.c:306`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L306) `sf_status sf_check_tls_version(const char *negotiated_version)`
- `sf_check_group_is_pq` (function) [`src/secure_fetch.c:311`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L311) `sf_status sf_check_group_is_pq(const char *negotiated_group)`
- `sf_check_chain_policy` (function) [`src/secure_fetch.c:320`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L320) `sf_status sf_check_chain_policy(const sf_chain_info *chain, sf_policy policy)`
- `sf_enforce_policy` (function) [`src/secure_fetch.c:330`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L330) `sf_status sf_enforce_policy(const char *tls_version, const char *group,
                         ...`
- `copy_checked` (function) [`src/secure_fetch.c:361`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L361) `static int copy_checked(char *dst, size_t dstsz, const char *src)`
- `sf_is_redirect_code` (function) [`src/secure_fetch.c:370`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L370) `int sf_is_redirect_code(long http_code)`
- `sf_header_value` (function) [`src/secure_fetch.c:377`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L377) `int sf_header_value(const char *header_line, const char *name, char *out, size_t outsz)`
- `sf_parse_location_header` (function) [`src/secure_fetch.c:399`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L399) `sf_status sf_parse_location_header(const char *header_line, char *out, size_t outsz)`
- `sf_resolve_redirect` (function) [`src/secure_fetch.c:417`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L417) `sf_status sf_resolve_redirect(const char *base_url, const char *location,
                       ...`
- `module` (function) [`src/secure_fetch.c:422`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L422) `* pure url module (DRY);`
- `sf_ci_prefix` (function) [`src/secure_fetch.c:429`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L429) `static int sf_ci_prefix(const char *s, const char *p)` -- Reference resolution + the https-only / no-downgrade policy live in the pure url module (DRY); a redirect is just a...
- `sf_response_free` (function) [`src/secure_fetch.c:469`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L469) `void sf_response_free(sf_response *resp)`
- `progress` (function) [`src/secure_fetch.c:508`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L508) `* transfer is in progress (via CURLINFO_TLS_SSL_PTR);`
- `copy_bounded` (function) [`src/secure_fetch.c:548`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L548) `static void copy_bounded(char *dst, size_t dstsz, const char *src)`
- `get_negotiated_group_name` (function) [`src/secure_fetch.c:559`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L559) `static const char *get_negotiated_group_name(SSL *ssl)` -- static int inspect_chain(SSL *ssl, sf_chain_info *info, char *sigbuf, size_t sigbuf_len); static void...
- `database` (function) [`src/secure_fetch.c:563`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L563) `* NID in the OBJ database (OBJ_sn2nid returns 0 on OpenSSL 3.6), so the * NID path below reports every PQ-hybrid...`
- `group` (function) [`src/secure_fetch.c:577`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L577) `* group (for both TLS 1.2 ECDHE and TLS 1.3). */ nid = SSL_get_shared_group(ssl, 0);`
- `tls_capture_try` (function) [`src/secure_fetch.c:592`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L592) `static void tls_capture_try(tls_capture *cap)` -- nid = SSL_get_shared_group(ssl, 0); #endif if (nid == 0) { return NULL; /* There is no negotiated group (e.g., TLS...
- `tls_capture_from_ssl` (function) [`src/secure_fetch.c:602`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L602) `static void tls_capture_from_ssl(tls_capture *cap, SSL *ssl)` -- static void tls_capture_from_ssl(tls_capture *cap, SSL *ssl); /* Idempotent: takes the TLS snapshot the first time...
- `this` (function) [`src/secure_fetch.c:609`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L609) `* We must NOT hardcode this (e.g., to "X25519"), as it breaks the checks. * PQ for groups that are not X25519 and...`
- `header_cb` (function) [`src/secure_fetch.c:628`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L628) `static size_t header_cb(char *buffer, size_t size, size_t nitems, void *userdata)` -- Fires for every HTTP response (status line + headers) even when there is no * body, so it is the reliable point to...
- `write_cb` (function) [`src/secure_fetch.c:685`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L685) `static size_t write_cb(char *ptr, size_t size, size_t nmemb, void *userdata)`
- `name_is_pq_sig` (function) [`src/secure_fetch.c:717`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L717) `static int name_is_pq_sig(int pknid)` -- if (grown == NULL) { sink->overflow = 2; /* OOM marker return 0; } sink->data = grown; sink->cap = newcap; }...
- `inspect_chain` (function) [`src/secure_fetch.c:727`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L727) `static int inspect_chain(SSL *ssl, sf_chain_info *info, char *sigbuf, size_t sigbuf_len)` -- Walks the verified chain into *info. sigbuf receives the leaf signature alg name. * Returns 0 on success, nonzero if...
- `refused` (function) [`src/secure_fetch.c:785`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L785) `* a private peer is then refused (fail closed). */
static void sf_guard_init(fetch_ctx *ctx, cons...`
- `sf_guard_opensocket` (function) [`src/secure_fetch.c:812`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L812) `static curl_socket_t sf_guard_opensocket(void *clientp, curlsocktype purpose,
                   ...` -- CURLOPT_OPENSOCKETFUNCTION: judged on the RESOLVED address before a socket exists, so a refused request sends...
- `sf_guard_prereq` (function) [`src/secure_fetch.c:839`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L839) `static int sf_guard_prereq(void *clientp, char *conn_primary_ip, char *conn_local_ip,
           ...` -- CURLOPT_PREREQFUNCTION: the same decision on the peer of the connection actually used, which covers one REUSED from...
- `add_header` (function) [`src/secure_fetch.c:903`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L903) `static int add_header(struct curl_slist **h, const char *line)` -- Appends one header line without losing the list on OOM (the plain "h = curl_slist_append(h, ...)" idiom dropped the...
- `sf_setup_handle` (function) [`src/secure_fetch.c:917`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L917) `static sf_status sf_setup_handle(CURL *curl, const char *url, const sf_config *local,
           ...` -- The ONE place a curl handle is configured for a request (spec/secure_fetch.md): URL, realm proxy, TLS floor + KE...
- `redirect` (function) [`src/secure_fetch.c:999`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L999) `* redirect (CURLOPT_UNRESTRICTED_AUTH is 0), so credentials never leak to a
     * different orig...`
- `sf_perform` (function) [`src/secure_fetch.c:1091`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1091) `static sf_status sf_perform(const char *url, const sf_config *cfg, sf_response *out,
            ...` -- The shared request engine for sf_get and sf_post.
- `sf_get` (function) [`src/secure_fetch.c:1253`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1253) `sf_status sf_get(const char *url, const sf_config *cfg, sf_response *out)`
- `sf_post` (function) [`src/secure_fetch.c:1257`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1257) `sf_status sf_post(const char *url, const sf_config *cfg,
                  const void *body, size...`
- `sf_rcache_clear` (function) [`src/secure_fetch.c:1287`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1287) `void sf_rcache_clear(void)`
- `sf_rcache_set_backing` (function) [`src/secure_fetch.c:1298`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1298) `void sf_rcache_set_backing(sf_rcache_load_fn load, sf_rcache_save_fn save, void *ctx)`
- `rcache_put_ram` (function) [`src/secure_fetch.c:1306`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1306) `static int rcache_put_ram(const char *from, const char *to, time_t now)`
- `sf_rcache_put` (function) [`src/secure_fetch.c:1325`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1325) `int sf_rcache_put(const char *from, const char *to, time_t now)`
- `sf_rcache_get` (function) [`src/secure_fetch.c:1335`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1335) `int sf_rcache_get(const char *from, time_t now, char *out, size_t cap)`
- `sf_get_follow` (function) [`src/secure_fetch.c:1364`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1364) `sf_status sf_get_follow(const char *url, const sf_config *cfg, sf_response *out,
                ...`
- `ws_ssl_info_cb` (function) [`src/secure_fetch.c:1436`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1436) `static void ws_ssl_info_cb(const SSL *ssl, int where, int ret)` -- An upgraded (CONNECT_ONLY) connection never runs the header callback that snapshots TLS for a fetch, and curl no...
- `ws_ssl_ctx_cb` (function) [`src/secure_fetch.c:1443`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1443) `static CURLcode ws_ssl_ctx_cb(CURL *curl, void *sslctx, void *userdata)`
- `sf_ws_url_check` (function) [`src/secure_fetch.c:1457`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1457) `sf_status sf_ws_url_check(const char *url)`
- `ws_free` (function) [`src/secure_fetch.c:1469`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1469) `static void ws_free(sf_ws *ws)`
- `sf_ws_open` (function) [`src/secure_fetch.c:1478`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1478) `sf_status sf_ws_open(const char *url, const sf_config *cfg, sf_ws **out)`
- `sf_ws_send` (function) [`src/secure_fetch.c:1534`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1534) `sf_status sf_ws_send(sf_ws *ws, const void *data, size_t len, int binary)`
- `sf_ws_recv` (function) [`src/secure_fetch.c:1557`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1557) `sf_status sf_ws_recv(sf_ws *ws, void *buf, size_t cap, size_t *got, int *flags, size_t *left)`
- `sf_ws_fd` (function) [`src/secure_fetch.c:1579`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1579) `int sf_ws_fd(const sf_ws *ws)`
- `sf_ws_close` (function) [`src/secure_fetch.c:1586`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1586) `void sf_ws_close(sf_ws *ws)`
- `sf_fallback_policy` (function) [`src/secure_fetch.c:1597`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1597) `int sf_fallback_policy(sf_status failed, sf_policy tried, int allowlisted, sf_policy *next)`
- `sf_downgrade_of` (function) [`src/secure_fetch.c:1618`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1618) `static int sf_downgrade_of(sf_policy p)`
- `sf_attempt_get` (function) [`src/secure_fetch.c:1627`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1627) `static sf_status sf_attempt_get(const char *url, const sf_config *cfg, sf_response *out,
        ...`
- `sf_attempt_post` (function) [`src/secure_fetch.c:1633`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1633) `static sf_status sf_attempt_post(const char *url, const sf_config *cfg, sf_response *out,
       ...`
- `sf_navigable` (function) [`src/secure_fetch.c:1638`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1638) `static sf_status sf_navigable(sf_attempt_fn attempt, const char *url, sf_config *cfg,
           ...`
- `sf_get_follow_navigable` (function) [`src/secure_fetch.c:1658`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1658) `sf_status sf_get_follow_navigable(const char *url, sf_config *cfg, sf_response *out,
            ...`
- `sf_post_navigable` (function) [`src/secure_fetch.c:1663`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/secure_fetch.c#L1663) `sf_status sf_post_navigable(const char *url, sf_config *cfg, const void *body,
                  ...`

## src/sha2.c
Depends on: [`include/sha2.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/sha2.h)
- `sha_digest_len` (function) [`src/sha2.c:12`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L12) `size_t sha_digest_len(sha_alg alg)`
- `ieq` (function) [`src/sha2.c:22`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L22) `static int ieq(const char *a, const char *b)`
- `sha_alg_from_name` (function) [`src/sha2.c:31`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L31) `int sha_alg_from_name(const char *name, sha_alg *out)`
- `be32` (function) [`src/sha2.c:40`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L40) `static uint32_t be32(const uint8_t *p)`
- `be64` (function) [`src/sha2.c:43`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L43) `static uint64_t be64(const uint8_t *p)`
- `put32` (function) [`src/sha2.c:44`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L44) `static void put32(uint8_t *p, uint32_t v)`
- `put64` (function) [`src/sha2.c:45`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L45) `static void put64(uint8_t *p, uint64_t v)`
- `pad_tail` (function) [`src/sha2.c:49`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L49) `static size_t pad_tail(uint8_t *blk, size_t bs, size_t lenbytes, const uint8_t *tail, size_t tl,
...` -- Pads the tail of a message into at most two blocks of `bs` bytes with a `lenbytes`-byte * big-endian bit length.
- `sha1_block` (function) [`src/sha2.c:61`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L61) `static void sha1_block(uint32_t h[5], const uint8_t *p)`
- `sha256_block` (function) [`src/sha2.c:88`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L88) `static void sha256_block(uint32_t h[8], const uint8_t *p)`
- `sha512_block` (function) [`src/sha2.c:131`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L131) `static void sha512_block(uint64_t h[8], const uint8_t *p)`
- `sha_digest` (function) [`src/sha2.c:152`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sha2.c#L152) `int sha_digest(sha_alg alg, const void *data, size_t len, uint8_t *out)`

## src/sheet_cache.c
Depends on: [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/css_select.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/freedom_config.h), [`include/sheet_cache.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/sheet_cache.h)
- `shc_probe_match` (function) [`src/sheet_cache.c:47`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L47) `static int shc_probe_match(void *ctx, const struct css_sel *sel)`
- `shc_queries_free` (function) [`src/sheet_cache.c:67`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L67) `static void shc_queries_free(shc_query *q, size_t n)`
- `shc_dup` (function) [`src/sheet_cache.c:72`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L72) `static char *shc_dup(const char *src, size_t len)`
- `shc_sheet_destroy` (function) [`src/sheet_cache.c:81`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L81) `static void shc_sheet_destroy(shc_sheet *s)`
- `shc_new` (function) [`src/sheet_cache.c:89`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L89) `shc_cache *shc_new(size_t max_text_bytes)`
- `shc_release` (function) [`src/sheet_cache.c:96`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L96) `void shc_release(shc_sheet *s)`
- `shc_free` (function) [`src/sheet_cache.c:101`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L101) `void shc_free(shc_cache *c)`
- `shc_css` (function) [`src/sheet_cache.c:107`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L107) `const css_sheet *shc_css(const shc_sheet *s)`
- `shc_stats_get` (function) [`src/sheet_cache.c:111`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L111) `void shc_stats_get(const shc_cache *c, shc_stats *out)`
- `shc_key_matches` (function) [`src/sheet_cache.c:117`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L117) `static int shc_key_matches(const shc_sheet *s, const shc_key *k)`
- `shc_key_store` (function) [`src/sheet_cache.c:136`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L136) `static int shc_key_store(shc_sheet *s, const shc_key *k)` -- Copies the static key into *s.
- `shc_acquire` (function) [`src/sheet_cache.c:155`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/sheet_cache.c#L155) `shc_sheet *shc_acquire(shc_cache *cache, const shc_key *key)`

## src/smooth_scroll.c
Depends on: [`include/smooth_scroll.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/smooth_scroll.h)
- `sms_init` (function) [`src/smooth_scroll.c:7`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/smooth_scroll.c#L7) `void sms_init(sms_state *s, double pos)`
- `sms_jump` (function) [`src/smooth_scroll.c:15`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/smooth_scroll.c#L15) `void sms_jump(sms_state *s, double pos)`
- `sms_retarget` (function) [`src/smooth_scroll.c:21`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/smooth_scroll.c#L21) `void sms_retarget(sms_state *s, double target, double now_ms, double dur_ms)`
- `sms_sample` (function) [`src/smooth_scroll.c:35`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/smooth_scroll.c#L35) `double sms_sample(sms_state *s, double now_ms)`
- `sms_goal` (function) [`src/smooth_scroll.c:59`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/smooth_scroll.c#L59) `double sms_goal(const sms_state *s)`
- `sms_active` (function) [`src/smooth_scroll.c:64`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/smooth_scroll.c#L64) `int sms_active(const sms_state *s)`

## src/subreq_batch.c
Depends on: [`include/subreq_batch.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/subreq_batch.h)
- `dup_n` (function) [`src/subreq_batch.c:37`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L37) `static char *dup_n(const char *s, size_t n)`
- `res_clear` (function) [`src/subreq_batch.c:46`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L46) `static void res_clear(sqb_res *r)`
- `job_free` (function) [`src/subreq_batch.c:51`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L51) `static void job_free(sqb_job *j)`
- `batch_destroy` (function) [`src/subreq_batch.c:58`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L58) `static void batch_destroy(sqb *b)`
- `job_main` (function) [`src/subreq_batch.c:65`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L65) `static void *job_main(void *arg)`
- `sqb_new` (function) [`src/subreq_batch.c:97`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L97) `sqb *sqb_new(int max_threads, sqb_run_fn run, void *ctx)`
- `sqb_new_owned` (function) [`src/subreq_batch.c:101`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L101) `sqb *sqb_new_owned(int max_threads, sqb_run_fn run, void *ctx, void (*free_ctx)(void *))`
- `sqb_submit` (function) [`src/subreq_batch.c:127`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L127) `int sqb_submit(sqb *b, int refused, const sqb_req *req)`
- `sqb_count` (function) [`src/subreq_batch.c:154`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L154) `size_t sqb_count(const sqb *b)`
- `sqb_wait_all` (function) [`src/subreq_batch.c:156`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L156) `void sqb_wait_all(sqb *b)`
- `all_done_locked` (function) [`src/subreq_batch.c:164`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L164) `static int all_done_locked(const sqb *b)`
- `sqb_wait_ready` (function) [`src/subreq_batch.c:169`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L169) `size_t sqb_wait_ready(sqb *b, long wait_ms, size_t *idx, size_t cap)`
- `sqb_remove` (function) [`src/subreq_batch.c:191`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L191) `void sqb_remove(sqb *b, const size_t *idx, size_t k)`
- `sqb_result` (function) [`src/subreq_batch.c:213`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L213) `const sqb_res *sqb_result(const sqb *b, size_t i)`
- `sqb_reset` (function) [`src/subreq_batch.c:217`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L217) `void sqb_reset(sqb *b)`
- `sqb_abandon` (function) [`src/subreq_batch.c:224`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L224) `void sqb_abandon(sqb *b)`
- `sqb_free` (function) [`src/subreq_batch.c:247`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/subreq_batch.c#L247) `void sqb_free(sqb *b)`

## src/svg_paint.c
Depends on: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/css_color.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/freedom_config.h), [`include/svg_paint.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/svg_paint.h)
- `svp_alpha` (function) [`src/svg_paint.c:31`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_paint.c#L31) `static double svp_alpha(int opacity, int paint_opacity)` -- Resolves a shape's packed paint into an RGB triple.
- `svp_rect_path` (function) [`src/svg_paint.c:38`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_paint.c#L38) `static void svp_rect_path(cairo_t *cr, const sv_shape *sh)` -- r = (double)((c >> 16) & 0xFF) / 255.0; g = (double)((c >> 8) & 0xFF) / 255.0; b = (double)(c & 0xFF) / 255.0...
- `svp_shape_path` (function) [`src/svg_paint.c:73`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_paint.c#L73) `static void svp_shape_path(cairo_t *cr, const sv_image *img, const sv_shape *sh)`
- `svp_draw_text` (function) [`src/svg_paint.c:126`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_paint.c#L126) `static void svp_draw_text(cairo_t *cr, const sv_shape *sh, int current_rgb)`
- `svp_draw` (function) [`src/svg_paint.c:139`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_paint.c#L139) `void svp_draw(cairo_t *cr, const sv_image *img,
              double x, double y, double w, doubl...`
- `svp_draw_ex` (function) [`src/svg_paint.c:144`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_paint.c#L144) `void svp_draw_ex(cairo_t *cr, const sv_image *img,
                 double x, double y, double w,...`

## src/svg_raster.c
Depends on: [`include/svg_paint.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/svg_paint.h), [`include/svg_raster.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/svg_raster.h), [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/svg_render.h)
- `sr_ws` (function) [`src/svg_raster.c:14`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_raster.c#L14) `static int sr_ws(uint8_t c)`
- `sr_skip_past` (function) [`src/svg_raster.c:18`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_raster.c#L18) `static size_t sr_skip_past(const uint8_t *b, size_t i, size_t n, const char *end)` -- Skips past the first occurrence of the NUL-terminated `end` in b[i, n); returns * the index just after it, or n when...
- `sr_sniff` (function) [`src/svg_raster.c:25`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_raster.c#L25) `int sr_sniff(const uint8_t *bytes, size_t len)`
- `sr_rasterize` (function) [`src/svg_raster.c:50`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_raster.c#L50) `img_status sr_rasterize(const uint8_t *bytes, size_t len, img_pixels *out)`

## src/svg_render.c
Depends on: [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/css_color.h), [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/include/svg_render.h)
- `sv_is_space` (function) [`src/svg_render.c:21`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L21) `static int sv_is_space(char c)`
- `sv_is_digit` (function) [`src/svg_render.c:25`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L25) `static int sv_is_digit(char c)`
- `sv_lower` (function) [`src/svg_render.c:27`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L27) `static char sv_lower(char c)`
- `sv_span_eq` (function) [`src/svg_render.c:32`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L32) `static int sv_span_eq(const char *s, size_t n, const char *lit)` -- /* --- small scanning helpers (no locale, no allocation) --- static int sv_is_space(char c) { return c == ' ' || c...
- `sv_sep` (function) [`src/svg_render.c:82`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L82) `static void sv_sep(const char *s, size_t n, size_t *i)` -- if (ev > 300) ev = 300; double m = pow(10.0, eneg ? -(double)ev : (double)ev); v *= m; p = q; } } if (neg) v = -v...
- `sv_attr_get` (function) [`src/svg_render.c:99`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L99) `static const char *sv_attr_get(const sv_attr *at, size_t nat, const char *name, size_t *len)` -- while (*i < n && sv_is_space(s[*i])) ++*i; } /* --- attribute lookup
- `sv_attr_num` (function) [`src/svg_render.c:108`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L108) `static double sv_attr_num(const sv_attr *at, size_t nat, const char *name, double dflt)` -- Numeric attribute, or `dflt` when absent/malformed.
- `sv_mat_identity` (function) [`src/svg_render.c:161`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L161) `static void sv_mat_identity(double *m)`
- `sv_mat_mul` (function) [`src/svg_render.c:166`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L166) `static void sv_mat_mul(const double *a, const double *b, double *out)` -- int    fill, stroke; double stroke_w; int    opacity, fill_opacity, stroke_opacity; int    fill_even_odd; int...
- `sv_parse_transform` (function) [`src/svg_render.c:179`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L179) `static void sv_parse_transform(const char *s, size_t n, double *m)` -- Parses a `transform` list and composes it onto ctx->m.
- `sv_style_next` (function) [`src/svg_render.c:238`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L238) `static int sv_style_next(const char *s, size_t n, size_t *i,
                         const char ...` -- Reads one `name:value` declaration out of a style="" attribute.
- `sv_apply_prop` (function) [`src/svg_render.c:260`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L260) `static void sv_apply_prop(sv_ctx *ctx, const char *nm, size_t nl,
                          const...` -- if (*i >= n || s[*i] != ':') { while (*i < n && s[*i] != ';') ++*i; return 1; } ++*i; size_t vs = *i; while (*i < n...
- `sv_ctx_from_attrs` (function) [`src/svg_render.c:307`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L307) `static void sv_ctx_from_attrs(sv_ctx *ctx, const sv_attr *at, size_t nat)` -- Folds every presentation attribute of the current tag (and its style="") into a copy of the inherited context.
- `sv_new_shape` (function) [`src/svg_render.c:324`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L324) `static sv_shape *sv_new_shape(sv_image *im, int kind, const sv_ctx *ctx)`
- `sv_parse_points` (function) [`src/svg_render.c:343`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L343) `static void sv_parse_points(sv_image *im, sv_shape *sh, const char *s, size_t n)` -- sh->fill = ctx->fill; sh->stroke = ctx->stroke; sh->stroke_w = ctx->stroke_w; sh->opacity = ctx->opacity...
- `sv_new_seg` (function) [`src/svg_render.c:363`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L363) `static sv_seg *sv_new_seg(sv_image *im, sv_shape *sh)`
- `sv_seg_move` (function) [`src/svg_render.c:371`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L371) `static int sv_seg_move(sv_image *im, sv_shape *sh, double x, double y)`
- `sv_seg_line` (function) [`src/svg_render.c:378`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L378) `static int sv_seg_line(sv_image *im, sv_shape *sh, double x, double y)`
- `sv_seg_cubic` (function) [`src/svg_render.c:385`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L385) `static int sv_seg_cubic(sv_image *im, sv_shape *sh,
                        double x1, double y1,...`
- `sv_arc_to_cubics` (function) [`src/svg_render.c:399`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L399) `static int sv_arc_to_cubics(sv_image *im, sv_shape *sh,
                            double x0, do...` -- Endpoint-parameterised elliptical arc -> up to 4 cubic segments (F.6.5 of the SVG spec).
- `sv_flag` (function) [`src/svg_render.c:477`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L477) `static int sv_flag(const char *s, size_t n, size_t *i, double *out)` -- An arc flag (SVG 1.1 path grammar): exactly one '0' or '1' character, with no separator required after it -- `a5 5 0...
- `sv_parse_path` (function) [`src/svg_render.c:488`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L488) `static void sv_parse_path(sv_image *im, sv_shape *sh, const char *s, size_t n)` -- Parses path data.
- `point` (function) [`src/svg_render.c:567`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L567) `* current point (SVG 8.3.6). */ int had = (prev == 'C' || prev == 'c' || prev == 'S' || prev == 's');`
- `sv_is_dropped_element` (function) [`src/svg_render.c:646`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L646) `static int sv_is_dropped_element(const char *name, size_t n)` -- True for elements whose whole subtree is dropped. <image>/<use>/<foreignObject> can name external resources...
- `sv_scan_attrs` (function) [`src/svg_render.c:658`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L658) `static void sv_scan_attrs(const char *s, size_t n, size_t *i,
                          sv_attr *...` -- Scans the attributes of a tag whose body starts at s[*i] (just past the name). * Stops at '>' and reports whether...
- `sv_skip_subtree` (function) [`src/svg_render.c:704`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L704) `static void sv_skip_subtree(const char *s, size_t n, size_t *i, const char *name, size_t nlen)` -- Skips to just past the matching close tag of `name`, honouring nesting.
- `sv_collect_text` (function) [`src/svg_render.c:736`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L736) `static void sv_collect_text(const char *s, size_t n, size_t *i, char *dst, size_t cap)` -- Collects the literal text of the element that just opened, up to its close tag, * into a bounded buffer.
- `sv_fit` (function) [`src/svg_render.c:754`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L754) `void sv_fit(const sv_image *img, double dw, double dh,
            double *scale, double *off_x, ...`
- `sv_parse` (function) [`src/svg_render.c:774`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L774) `sv_status sv_parse(const char *markup, size_t len, sv_image *out)`
- `sv_parse_ex` (function) [`src/svg_render.c:778`](https://github.com/grisuno/FreeDom/blob/5479fe045df74d1f03233275b0005a9800061d53/src/svg_render.c#L778) `sv_status sv_parse_ex(const char *markup, size_t len, sv_image *out, int root_fill)`


Next: [API_p13.md](Agent-API_p13)
