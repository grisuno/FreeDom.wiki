# API (page 19 of 19)
Previous: [API_p18.md](Agent-API_p18)

## src/url.c
Depends on: [`include/url.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/url.h)
- `ci_prefix` (function) [`src/url.c:20`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L20) `static int ci_prefix(const char *haystack, const char *prefix)` -- produced; every assembly is bounded and reports overflow rather than truncate.  #define _POSIX_C_SOURCE 200809L...
- `copy_checked` (function) [`src/url.c:32`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L32) `static int copy_checked(char *out, size_t outsz, const char *src)` -- /* Case-insensitive: does haystack start with prefix? static int ci_prefix(const char *haystack, const char *prefix)...
- `cat_checked` (function) [`src/url.c:40`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L40) `static int cat_checked(char *out, size_t outsz, const char *src)` -- +haystack; ++prefix; } return 1; } /* Bounded copy: out gets src (NUL-terminated).
- `ncat_checked` (function) [`src/url.c:49`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L49) `static int ncat_checked(char *out, size_t outsz, const char *src, size_t n)` -- memcpy(out, src, n + 1); return 0; } /* Bounded append: out += src.
- `url_has_scheme` (function) [`src/url.c:59`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L59) `int url_has_scheme(const char *s)`
- `url_is_https` (function) [`src/url.c:73`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L73) `int url_is_https(const char *s)`
- `url_validate_https` (function) [`src/url.c:80`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L80) `url_status url_validate_https(const char *url)`
- `url_authority_len` (function) [`src/url.c:91`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L91) `size_t url_authority_len(const char *url)`
- `out_pop_segment` (function) [`src/url.c:102`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L102) `static void out_pop_segment(char *out, size_t *olen)` -- RFC 3986 3.2: the authority ends at the first '/', '?' or '#'.
- `url_remove_dot_segments` (function) [`src/url.c:109`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L109) `url_status url_remove_dot_segments(const char *path, char *out, size_t outsz)`
- `dir_len` (function) [`src/url.c:159`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L159) `static size_t dir_len(const char *base)` -- Length of base up to and including the last path '/', ignoring query/fragment. * If the path carries no slash...
- `url_resolve_https` (function) [`src/url.c:170`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L170) `url_status url_resolve_https(const char *base, const char *ref,
                             char...`
- `is_space` (function) [`src/url.c:218`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L218) `static int is_space(int c)`
- `is_unreserved` (function) [`src/url.c:222`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L222) `static int is_unreserved(int c)`
- `append_query_encoded` (function) [`src/url.c:229`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L229) `static int append_query_encoded(char *out, size_t outsz, const char *src)` -- Percent-encodes src into a query value appended to out (space -> '+', every * non-unreserved byte -> %XX).
- `assumed` (function) [`src/url.c:254`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L254) `* assumed (the caller already routed whitespace to search). */
static int looks_like_host(const c...`
- `build_search` (function) [`src/url.c:303`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L303) `static url_status build_search(const char *query, char *out, size_t outsz)`
- `url_omnibox` (function) [`src/url.c:309`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L309) `url_status url_omnibox(const char *input, url_omni_kind *kind, char *out, size_t outsz)`
- `host_equals` (function) [`src/url.c:378`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L378) `static int host_equals(const url_parts *p, const char *want)` -- Any remaining explicit scheme is never executed nor downgraded: search for it * (so "javascript:...", "file:..."...
- `query_find_q` (function) [`src/url.c:393`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L393) `static const char *query_find_q(const char *search, size_t len, size_t *vlen)` -- Returns a pointer to the value of the "q" parameter within a "?a=b&q=v&..." search span, with its length in *vlen...
- `url_search_rewrite` (function) [`src/url.c:411`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L411) `url_status url_search_rewrite(const char *url, char *out, size_t outsz)`
- `url_extract_userinfo` (function) [`src/url.c:431`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L431) `url_status url_extract_userinfo(const char *url, char *out, size_t outsz,
                       ...`
- `url_is_file` (function) [`src/url.c:525`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L525) `int url_is_file(const char *s)`
- `url_file_path` (function) [`src/url.c:531`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L531) `const char *url_file_path(const char *s)`
- `url_resolve_file` (function) [`src/url.c:535`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L535) `url_status url_resolve_file(const char *base, const char *ref, char *out, size_t outsz)`
- `url_split` (function) [`src/url.c:584`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L584) `url_status url_split(const char *url, url_parts *out)`
- `copy_bounded` (function) [`src/url.c:645`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L645) `static url_status copy_bounded(char *out, size_t outsz, const char *a, size_t alen,
             ...`
- `url_history_target` (function) [`src/url.c:654`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L654) `url_status url_history_target(const char *base, const char *ref, char *out, size_t outsz)`
- `url_split_location` (function) [`src/url.c:688`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url.c#L688) `url_status url_split_location(const char *url, url_parts *out)`

## src/url_whatwg.c
Depends on: [`include/url.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/url.h), [`include/url_whatwg.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/url_whatwg.h)
- `put` (function) [`src/url_whatwg.c:16`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L16) `static void put(sink *k, const char *d, size_t n)`
- `sink_cb` (function) [`src/url_whatwg.c:31`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L31) `static lxb_status_t sink_cb(const lxb_char_t *data, size_t len, void *ctx)`
- `is_hex` (function) [`src/url_whatwg.c:46`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L46) `static int is_hex(char c)`
- `lone_percent` (function) [`src/url_whatwg.c:50`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L50) `static int lone_percent(const char *s, size_t n, size_t i)`
- `has_lone` (function) [`src/url_whatwg.c:54`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L54) `static int has_lone(const char *s, size_t n)`
- `contains` (function) [`src/url_whatwg.c:60`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L60) `static int contains(const char *s, size_t n, const char *pat, size_t pn)`
- `mark_pick` (function) [`src/url_whatwg.c:67`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L67) `static int mark_pick(mark *m, const char *a, size_t an, const char *b, size_t bn)` -- static int has_lone(const char *s, size_t n) { for (size_t i = 0; i < n; ++i) if (lone_percent(s, n, i)) return 1...
- `marked` (function) [`src/url_whatwg.c:86`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L86) `static char *marked(const mark *m, const char *s, size_t n, size_t *out_n)` -- const unsigned char u[3] = { 0xEE, 0x80, (unsigned char)(0x80u + k) }; for (int i = 0; i < 3; ++i) { m->raw[i] =...
- `unmark` (function) [`src/url_whatwg.c:100`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L100) `static void unmark(const mark *m, sink *k)`
- `valid_utf8` (function) [`src/url_whatwg.c:113`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L113) `static int valid_utf8(const char *s, size_t n)` -- static void unmark(const mark *m, sink *k) { if (m == NULL || m->raw[0] == 0 || k->s == NULL) return; size_t w = 0...
- `emit` (function) [`src/url_whatwg.c:128`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L128) `static int emit(sink *k, const mark *m, uw_span *out)`
- `has_tuple_origin` (function) [`src/url_whatwg.c:136`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L136) `static int has_tuple_origin(const uw_span *proto)`
- `origin_of` (function) [`src/url_whatwg.c:143`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L143) `static int origin_of(uw_url *u, int nested)`
- `fill` (function) [`src/url_whatwg.c:164`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L164) `static uw_status fill(const lxb_url_t *url, const mark *m, uw_url *out)` -- } else { uw_url in; const uw_span *path = &u->part[UW_PATHNAME]; if (!nested && strcmp(p->s, "blob:") == 0 &&...
- `parser_open` (function) [`src/url_whatwg.c:200`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L200) `static lxb_url_parser_t *parser_open(void)`
- `parser_close` (function) [`src/url_whatwg.c:206`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L206) `static void parser_close(lxb_url_parser_t *p)`
- `uw_parse` (function) [`src/url_whatwg.c:212`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L212) `uw_status uw_parse(const char *in, size_t in_len, const char *base, size_t base_len, uw_url *out)`
- `uw_set` (function) [`src/url_whatwg.c:241`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L241) `uw_status uw_set(uw_url *u, uw_part part, const char *v, size_t n)`
- `uw_free` (function) [`src/url_whatwg.c:292`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/url_whatwg.c#L292) `void uw_free(uw_url *u)`

## src/video_controls.c
Depends on: [`include/video_controls.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/video_controls.h)
- `finite4` (function) [`src/video_controls.c:7`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L7) `static int finite4(double a, double b, double c, double d)`
- `in_rect` (function) [`src/video_controls.c:11`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L11) `static int in_rect(const vcl_rect *r, double px, double py)`
- `vcl_layout` (function) [`src/video_controls.c:15`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L15) `int vcl_layout(double x, double y, double w, double h, vcl_geom *g)`
- `vcl_clamp_frac` (function) [`src/video_controls.c:34`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L34) `double vcl_clamp_frac(double f)`
- `vcl_hit` (function) [`src/video_controls.c:39`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L39) `vcl_hit_kind vcl_hit(const vcl_geom *g, const vcl_rect *video, double px, double py,
            ...`
- `vcl_seg_duration` (function) [`src/video_controls.c:54`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L54) `double vcl_seg_duration(double d)`
- `vcl_total` (function) [`src/video_controls.c:59`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L59) `double vcl_total(const hls_playlist *pl)`
- `vcl_segment_at` (function) [`src/video_controls.c:66`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L66) `size_t vcl_segment_at(const hls_playlist *pl, double t, double *start)`
- `vcl_segment_start` (function) [`src/video_controls.c:82`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L82) `double vcl_segment_start(const hls_playlist *pl, size_t idx)`
- `vcl_position` (function) [`src/video_controls.c:90`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L90) `double vcl_position(double base_s, int64_t pts0_us, int64_t pts_us, double total)`
- `vcl_format_time` (function) [`src/video_controls.c:99`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_controls.c#L99) `size_t vcl_format_time(double seconds, char *buf, size_t cap)`

## src/video_pick.c
Depends on: [`include/video_pick.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/video_pick.h)
- `vpk_first_video` (function) [`src/video_pick.c:15`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_pick.c#L15) `const char *vpk_first_video(const pv_view *v)`
- `vpk_own_player` (function) [`src/video_pick.c:26`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_pick.c#L26) `int vpk_own_player(const pv_view *v)`
- `vpk_for_frame` (function) [`src/video_pick.c:35`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_pick.c#L35) `const char *vpk_for_frame(const pv_view *frame_view, const char *frame_video, const char *top_video)`

## src/video_scan.c
Depends on: [`include/video_scan.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/video_scan.h)
- `vsc_document` (function) [`src/video_scan.c:11`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/video_scan.c#L11) `int vsc_document(const char *body, size_t blen, char *out, size_t outsz)` -- Scans a body buffer for `.m3u8` (HLS) or `.mp4` (progressive) video URLs.

## src/wamr_glue.c
Depends on: [`include/wamr_glue.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wamr_glue.h)
- `configuration` (function) [`src/wamr_glue.c:3`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L3) `* configuration (WAMR_CFLAGS);`
- `rt_of` (function) [`src/wamr_glue.c:16`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L16) `static wasm_module_inst_t rt_of(struct wasm_instance_t *inst)`
- `wg_set_budget` (function) [`src/wamr_glue.c:20`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L20) `int wg_set_budget(struct wasm_instance_t *inst, int instructions)`
- `wg_memory` (function) [`src/wamr_glue.c:29`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L29) `int wg_memory(struct wasm_instance_t *inst, uint8_t **base, size_t *size)`
- `wg_memory_grow` (function) [`src/wamr_glue.c:42`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L42) `int64_t wg_memory_grow(struct wasm_instance_t *inst, uint32_t delta)`
- `wg_quiet` (function) [`src/wamr_glue.c:53`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L53) `void wg_quiet(void)`
- `wg_prime_stack` (function) [`src/wamr_glue.c:57`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L57) `void wg_prime_stack(void)`
- `wg_malloc` (function) [`src/wamr_glue.c:67`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L67) `static void *wg_malloc(unsigned int size)`
- `memcpy` (function) [`src/wamr_glue.c:71`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L71) `memcpy(p, &(size_t)`
- `wg_free` (function) [`src/wamr_glue.c:76`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L76) `static void wg_free(void *ptr)`
- `wg_realloc` (function) [`src/wamr_glue.c:85`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L85) `static void *wg_realloc(void *ptr, unsigned int size)`
- `memcpy` (function) [`src/wamr_glue.c:94`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L94) `memcpy(q, &(size_t)`
- `wg_engine_new` (function) [`src/wamr_glue.c:99`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L99) `struct wasm_engine_t *wg_engine_new(size_t budget)`
- `wg_heap_used` (function) [`src/wamr_glue.c:109`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wamr_glue.c#L109) `size_t wg_heap_used(void)`

## src/web_storage.c
Depends on: [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/web_storage.h)
- `get_u32` (function) [`src/web_storage.c:25`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L25) `static uint32_t get_u32(const unsigned char *p)`
- `utf8_ok` (function) [`src/web_storage.c:32`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L32) `static int utf8_ok(const unsigned char *s, size_t n)` -- Well-formed UTF-8, allowing encoded surrogates (WTF-8): a JS string may hold a lone surrogate and rejecting it would...
- `key_cmp` (function) [`src/web_storage.c:56`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L56) `static int key_cmp(const void *a, const void *b)`
- `check` (function) [`src/web_storage.c:65`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L65) `static int check(const char *blob, size_t len, size_t *bytes_out)` -- return 1; } typedef struct key_ref { const unsigned char *p; uint32_t n; } key_ref; static int key_cmp(const void...
- `wst_decode_check` (function) [`src/web_storage.c:101`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L101) `int wst_decode_check(const char *blob, size_t len)`
- `wst_new` (function) [`src/web_storage.c:105`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L105) `wst_db *wst_new(void)`
- `wst_free` (function) [`src/web_storage.c:109`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L109) `void wst_free(wst_db *db)`
- `find` (function) [`src/web_storage.c:118`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L118) `static wst_origin *find(const wst_db *db, const char *origin)`
- `wst_encode` (function) [`src/web_storage.c:125`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L125) `int wst_encode(const wst_db *db, const char *origin, char **out, size_t *len)`
- `wst_replace` (function) [`src/web_storage.c:140`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L140) `int wst_replace(wst_db *db, const char *origin, const char *blob, size_t len)`
- `wst_origin_bytes` (function) [`src/web_storage.c:175`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L175) `size_t wst_origin_bytes(const wst_db *db, const char *origin)`
- `wst_foreach` (function) [`src/web_storage.c:181`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L181) `int wst_foreach(const char *blob, size_t len,
                void (*fn)(void *ctx, const char *k...`
- `put_u32` (function) [`src/web_storage.c:201`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L201) `static void put_u32(char *b, uint32_t v)`
- `wst_pack` (function) [`src/web_storage.c:206`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/web_storage.c#L206) `int wst_pack(const char *const *keys, const size_t *klens,
             const char *const *vals, ...`

## src/webcaps.c
Depends on: [`include/webcaps.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webcaps.h)
- `wc_safe` (function) [`src/webcaps.c:12`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcaps.c#L12) `wc_caps wc_safe(void)`
- `wc_derive` (function) [`src/webcaps.c:17`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcaps.c#L17) `wc_caps wc_derive(wc_input in)`
- `wc_from_flags` (function) [`src/webcaps.c:46`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcaps.c#L46) `wc_caps wc_from_flags(bool js, bool css, bool images)`
- `wc_render_caps` (function) [`src/webcaps.c:57`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcaps.c#L57) `rdp_caps wc_render_caps(wc_caps c)`
- `wc_tick_quota` (function) [`src/webcaps.c:64`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcaps.c#L64) `int wc_tick_quota(const wc_caps *c)`

## src/webcrypto.c
Depends on: [`include/webcrypto.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webcrypto.h)
- `wcr_scalar_len` (function) [`src/webcrypto.c:21`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L21) `size_t wcr_scalar_len(wcr_curve c)`
- `wcr_point_len` (function) [`src/webcrypto.c:22`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L22) `size_t wcr_point_len(wcr_curve c)`
- `wcr_hash_len` (function) [`src/webcrypto.c:23`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L23) `size_t wcr_hash_len(wcr_hash h)`
- `wcr_random` (function) [`src/webcrypto.c:25`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L25) `int wcr_random(uint8_t *out, size_t n)`
- `ec_key` (function) [`src/webcrypto.c:31`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L31) `static EVP_PKEY *ec_key(wcr_curve c, const uint8_t *d, const uint8_t *q)` -- static const size_t SCALAR[WCR_CURVE_COUNT] = { 32, 48, 66 }; static const char *const HASH_NAME[WCR_HASH_COUNT] = {...
- `ec_parts` (function) [`src/webcrypto.c:60`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L60) `static int ec_parts(EVP_PKEY *pkey, wcr_curve c, uint8_t *d, uint8_t *q)` -- OSSL_PARAM_free(params); OSSL_PARAM_BLD_free(b); BN_clear_free(bn); EVP_PKEY_CTX_free(ctx); if (pkey == NULL) return...
- `curve_of` (function) [`src/webcrypto.c:76`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L76) `static wcr_curve curve_of(EVP_PKEY *pkey)` -- if (q != NULL && (EVP_PKEY_get_octet_string_param(pkey, OSSL_PKEY_PARAM_PUB_KEY, q, 1 + 2 * SCALAR[c], &ql) != 1 ||...
- `wcr_ec_generate` (function) [`src/webcrypto.c:88`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L88) `int wcr_ec_generate(wcr_curve c, uint8_t *d, uint8_t *q)`
- `wcr_ec_check` (function) [`src/webcrypto.c:96`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L96) `int wcr_ec_check(wcr_curve c, const uint8_t *q, size_t qlen)`
- `wcr_ec_pair_check` (function) [`src/webcrypto.c:103`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L103) `int wcr_ec_pair_check(wcr_curve c, const uint8_t *d, const uint8_t *q)`
- `wcr_ecdh` (function) [`src/webcrypto.c:110`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L110) `int wcr_ecdh(wcr_curve c, const uint8_t *d, const uint8_t *peer_q, uint8_t *z)`
- `p1363_from_der` (function) [`src/webcrypto.c:142`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L142) `static int p1363_from_der(const uint8_t *der, size_t n, size_t sl, uint8_t *sig)` -- EVP_PKEY_CTX_free(fc); int rc = -1; EVP_PKEY_CTX *ctx = (own != NULL) ?
- `wcr_ecdsa_sign` (function) [`src/webcrypto.c:153`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L153) `int wcr_ecdsa_sign(wcr_curve c, wcr_hash h, const uint8_t *d, const uint8_t *q,
                 ...`
- `wcr_ecdsa_verify` (function) [`src/webcrypto.c:170`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L170) `int wcr_ecdsa_verify(wcr_curve c, wcr_hash h, const uint8_t *q, const uint8_t *msg, size_t n,
   ...`
- `wcr_hmac` (function) [`src/webcrypto.c:200`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L200) `int wcr_hmac(wcr_hash h, const uint8_t *key, size_t klen, const uint8_t *msg, size_t n, uint8_t *...`
- `aes` (function) [`src/webcrypto.c:209`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L209) `static const EVP_CIPHER *aes(size_t klen, const char *mode)`
- `wcr_aes_gcm` (function) [`src/webcrypto.c:218`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L218) `int wcr_aes_gcm(int enc, const uint8_t *key, size_t klen, const uint8_t *iv, size_t ivlen,
      ...`
- `wcr_aes_cbc` (function) [`src/webcrypto.c:259`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L259) `int wcr_aes_cbc(int enc, const uint8_t *key, size_t klen, const uint8_t *iv, const uint8_t *in, s...`
- `wcr_aes_ctr` (function) [`src/webcrypto.c:277`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L277) `int wcr_aes_ctr(const uint8_t *key, size_t klen, const uint8_t *counter, unsigned ctr_bits,
     ...`
- `wcr_hkdf` (function) [`src/webcrypto.c:303`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L303) `int wcr_hkdf(wcr_hash h, const uint8_t *ikm, size_t n, const uint8_t *salt, size_t sn,
          ...`
- `wcr_pbkdf2` (function) [`src/webcrypto.c:323`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L323) `int wcr_pbkdf2(wcr_hash h, const uint8_t *pw, size_t pn, const uint8_t *salt, size_t sn,
        ...`
- `wcr_spki_encode` (function) [`src/webcrypto.c:335`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L335) `int wcr_spki_encode(wcr_curve c, const uint8_t *q, uint8_t *out, size_t cap, size_t *len)`
- `wcr_spki_decode` (function) [`src/webcrypto.c:348`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L348) `int wcr_spki_decode(const uint8_t *der, size_t n, wcr_curve *c, uint8_t *q)`
- `wcr_pkcs8_encode` (function) [`src/webcrypto.c:363`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L363) `int wcr_pkcs8_encode(wcr_curve c, const uint8_t *d, const uint8_t *q, uint8_t *out, size_t cap, s...`
- `wcr_pkcs8_decode` (function) [`src/webcrypto.c:377`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L377) `int wcr_pkcs8_decode(const uint8_t *der, size_t n, wcr_curve *c, uint8_t *d, uint8_t *q)`
- `wcr_prime` (function) [`src/webcrypto.c:395`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webcrypto.c#L395) `void wcr_prime(void)`

## src/webext.c
Depends on: [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/json_lite.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webext.h)
- `dup_n` (function) [`src/webext.c:16`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L16) `static char *dup_n(const char *s, size_t n)`
- `lower` (function) [`src/webext.c:25`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L25) `static char lower(char c)`
- `eq_ci` (function) [`src/webext.c:27`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L27) `static int eq_ci(const char *a, size_t al, const char *b, size_t bl)`
- `list_free` (function) [`src/webext.c:33`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L33) `static void list_free(wx_list *l)`
- `star_match` (function) [`src/webext.c:41`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L41) `static int star_match(const char *p, size_t pl, const char *s, size_t sl, int qmark)` -- static int eq_ci(const char *a, size_t al, const char *b, size_t bl) { if (al != bl) return 0; for (size_t i = 0; i...
- `wx_path_ok` (function) [`src/webext.c:55`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L55) `int wx_path_ok(const char *rel)`
- `split_url` (function) [`src/webext.c:80`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L80) `static int split_url(const char *url, url_parts *u)`
- `scheme_is` (function) [`src/webext.c:108`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L108) `static int scheme_is(const url_parts *u, const char *s)`
- `web_scheme` (function) [`src/webext.c:110`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L110) `static int web_scheme(const url_parts *u)`
- `wx_match_pattern` (function) [`src/webext.c:114`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L114) `int wx_match_pattern(const char *pattern, const char *url)`
- `wx_glob` (function) [`src/webext.c:161`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L161) `int wx_glob(const char *glob, const char *url)`
- `url_no_fragment` (function) [`src/webext.c:166`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L166) `static size_t url_no_fragment(const char *url)`
- `any_pattern` (function) [`src/webext.c:168`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L168) `static int any_pattern(const wx_list *l, const char *url)`
- `any_glob` (function) [`src/webext.c:173`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L173) `static int any_glob(const wx_list *l, const char *url)`
- `wx_cscript_applies` (function) [`src/webext.c:182`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L182) `int wx_cscript_applies(const wx_cscript *cs, const char *url, int is_frame)`
- `cscript_free` (function) [`src/webext.c:220`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L220) `static void cscript_free(wx_cscript *c)`
- `read_cscript` (function) [`src/webext.c:226`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L226) `static int read_cscript(const jsl_doc *d, int o, wx_cscript *c)`
- `sanitized_id` (function) [`src/webext.c:248`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L248) `static char *sanitized_id(const char *s, int braces)`
- `text_field` (function) [`src/webext.c:262`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L262) `static char *text_field(const jsl_doc *d, int root, const char *key)`
- `gecko_id` (function) [`src/webext.c:269`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L269) `static const char *gecko_id(const jsl_doc *d, int root)`
- `wx_manifest_free` (function) [`src/webext.c:279`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L279) `void wx_manifest_free(wx_manifest *m)`
- `wx_manifest_parse` (function) [`src/webext.c:288`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L288) `wx_status wx_manifest_parse(const char *text, size_t len, const char *fallback_id, wx_manifest *out)`
- `name_char` (function) [`src/webext.c:329`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L329) `static int name_char(char c)`
- `message_of` (function) [`src/webext.c:333`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L333) `static const char *message_of(const jsl_doc *d, const char *name, size_t nl)`
- `wx_i18n_expand` (function) [`src/webext.c:343`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L343) `char *wx_i18n_expand(const char *text, const char *messages, size_t mlen)`
- `le32` (function) [`src/webext.c:374`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L374) `static void le32(uint8_t *p, uint32_t v)`
- `rd32` (function) [`src/webext.c:375`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L375) `static uint32_t rd32(const uint8_t *p)`
- `wx_buf_init` (function) [`src/webext.c:377`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L377) `void wx_buf_init(wx_buf *b)`
- `wx_buf_free` (function) [`src/webext.c:379`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L379) `void wx_buf_free(wx_buf *b)`
- `wx_buf_add` (function) [`src/webext.c:381`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L381) `int wx_buf_add(wx_buf *b, wx_item_kind kind, wx_run_at run_at, uint16_t ext, const char *data, si...`
- `wx_buf_mark` (function) [`src/webext.c:409`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L409) `size_t wx_buf_mark(const wx_buf *b, uint32_t *count)`
- `wx_buf_rollback` (function) [`src/webext.c:414`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L414) `void wx_buf_rollback(wx_buf *b, size_t mark, uint32_t count)`
- `wx_buf_take` (function) [`src/webext.c:420`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L420) `uint8_t *wx_buf_take(wx_buf *b, size_t *len)`
- `wx_bundle_decode` (function) [`src/webext.c:431`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L431) `int wx_bundle_decode(const uint8_t *p, size_t n, wx_item *items, size_t cap, size_t *count)`
- `sput` (function) [`src/webext.c:508`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L508) `static void sput(sbuf *s, const char *t, size_t l)`
- `wx_js_program` (function) [`src/webext.c:526`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L526) `char *wx_js_program(const wx_item *items, size_t n, uint16_t ext, wx_run_at run_at, size_t *len)`
- `SLIT` (function) [`src/webext.c:538`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext.c#L538) `SLIT(&s, "(function()`

## src/webext_store.c
Depends on: [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/json_lite.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webext.h), [`include/webext_store.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webext_store.h), [`include/zip_read.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/zip_read.h)
- `read_beneath` (function) [`src/webext_store.c:41`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L41) `static char *read_beneath(int dirfd, const char *rel, size_t cap, size_t *len)` -- Opens rel (a wx_path_ok path) beneath dirfd without following any symlink, and reads it * whole when it is a regular...
- `src_read` (function) [`src/webext_store.c:93`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L93) `static char *src_read(const wxs_src *s, const char *rel, size_t cap, size_t *len)`
- `files_free` (function) [`src/webext_store.c:102`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L102) `static void files_free(wxs_file *f, size_t n)`
- `ext_free` (function) [`src/webext_store.c:108`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L108) `static void ext_free(wxs_ext *x)`
- `read_list` (function) [`src/webext_store.c:120`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L120) `static wxs_file *read_list(const wxs_src *src, const wx_list *l)`
- `messages_of` (function) [`src/webext_store.c:133`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L133) `static char *messages_of(const wxs_src *src, const wx_manifest *m, size_t *len)` -- static wxs_file *read_list(const wxs_src *src, const wx_list *l) { if (l->n == 0) return NULL; wxs_file *f =...
- `package_suffix` (function) [`src/webext_store.c:150`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L150) `static const char *package_suffix(const char *name)`
- `src_close` (function) [`src/webext_store.c:187`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L187) `static void src_close(wxs_src *src, char *pkg)`
- `load_one` (function) [`src/webext_store.c:193`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L193) `static int load_one(int rootfd, const char *name, wxs_ext *x)`
- `name_cmp` (function) [`src/webext_store.c:242`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L242) `static int name_cmp(const void *a, const void *b)`
- `load_into` (function) [`src/webext_store.c:244`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L244) `static void load_into(wxs_store *s, const char *root)`
- `store_new` (function) [`src/webext_store.c:271`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L271) `static wxs_store *store_new(void)`
- `wxs_load_root` (function) [`src/webext_store.c:279`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L279) `wxs_store *wxs_load_root(const char *root)`
- `wxs_load_dirs` (function) [`src/webext_store.c:286`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L286) `wxs_store *wxs_load_dirs(const hcf_dirs *dirs)`
- `wxs_count` (function) [`src/webext_store.c:298`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L298) `size_t wxs_count(const wxs_store *s)`
- `wxs_id` (function) [`src/webext_store.c:299`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L299) `const char *wxs_id(const wxs_store *s, size_t i)`
- `wxs_name` (function) [`src/webext_store.c:300`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L300) `const char *wxs_name(const wxs_store *s, size_t i)`
- `wxs_bundle_for` (function) [`src/webext_store.c:302`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L302) `uint8_t *wxs_bundle_for(const wxs_store *s, const char *url, int is_frame, size_t *len)`
- `wxs_styles` (function) [`src/webext_store.c:328`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L328) `int wxs_styles(const wxs_store *s, const char *url, int is_frame)`
- `wxs_free` (function) [`src/webext_store.c:338`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webext_store.c#L338) `void wxs_free(wxs_store *s)`

## src/webfont.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/data_url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webfont.h)
- `candidates` (function) [`src/webfont.c:7`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L7) `* understanding just far enough to find candidates (family + first url() per * src entry + weight/style descriptors);`
- `is_ws` (function) [`src/webfont.c:19`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L19) `static int is_ws(char c)`
- `lower_ch` (function) [`src/webfont.c:23`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L23) `static int lower_ch(char c)`
- `ci_eq_span` (function) [`src/webfont.c:28`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L28) `static int ci_eq_span(const char *s, size_t n, const char *kw)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> static int is_ws(char c) { return c == ' ' || c == '\t'...
- `wf_list_free` (function) [`src/webfont.c:49`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L49) `void wf_list_free(wf_list *l)`
- `wf_ref_move` (function) [`src/webfont.c:64`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L64) `void wf_ref_move(wf_ref *dst, wf_ref *src)`
- `wf_supported_format` (function) [`src/webfont.c:74`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L74) `int wf_supported_format(const char *fmt)`
- `emit_slot` (function) [`src/webfont.c:86`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L86) `static wf_ref *emit_slot(wf_list *out)` -- The base token: `woff2-variations` and `woff2 supports variations` (which the * scanner may have truncated) name the...
- `emit_family_format` (function) [`src/webfont.c:101`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L101) `static void emit_family_format(wf_ref *r, const char *family, const char *format)`
- `span_is_data` (function) [`src/webfont.c:117`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L117) `static int span_is_data(const char *span, size_t slen)` -- if (fl >= WF_FAMILY_MAX) fl = WF_FAMILY_MAX - 1; memcpy(r->family, family, fl); r->family[fl] = '\0'; if (format !=...
- `emit` (function) [`src/webfont.c:129`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L129) `static void emit(wf_list *out, const char *family,
                 const char *url, size_t ulen,...` -- /* True when span[0,slen) is a data: URL (case-insensitive scheme). static int span_is_data(const char *span, size_t...
- `emit_data` (function) [`src/webfont.c:145`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L145) `static void emit_data(wf_list *out, const char *family,
                      const char *span, s...` -- Appends one data: ref, decoding the bytes NOW (a data: URL never fits url[]; * the bytes ride the ref instead).
- `scan_face_block` (function) [`src/webfont.c:182`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L182) `static void scan_face_block(const char *s, size_t bstart, size_t bend,
                          ...` -- Parses one @font-face {...} body (bstart..bend, braces excluded) into the block's family/weight/style, then emits...
- `lower_ch` (function) [`src/webfont.c:313`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L313) `&& lower_ch(s[k]) == 's' && k + 3 < bend
                && lower_ch(s[k + 1]) == 'r' && lower_ch...`
- `wf_scan` (function) [`src/webfont.c:429`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont.c#L429) `int wf_scan(const char *css, size_t len, wf_list *out)`

## src/webfont_load.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/data_url.h), [`include/req_meta.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/req_meta.h), [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/text_shape.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webfont.h), [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webfont_load.h)
- `here` (function) [`src/webfont_load.c:23`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L23) `* filtered here (a "" hint may still name one);`
- `ctype_ok` (function) [`src/webfont_load.c:25`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L25) `static int ctype_ok(const char *ct)` -- Content types worth downloading as fonts.
- `key_find` (function) [`src/webfont_load.c:68`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L68) `static int key_find(wf_key *keys, size_t nkeys, unsigned h, int b, int i)`
- `ref` (function) [`src/webfont_load.c:172`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L172) `* their ref (the register call copies what it keeps). */ if (!is_data) free(fbytes);`
- `scan_inline` (function) [`src/webfont_load.c:183`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L183) `static void scan_inline(const char *html, size_t len, const char *page_url,
                     ...` -- Finds inline <style>...</style> bodies in html (case-insensitive tags) and processes each sheet's refs against the...
- `document_pass` (function) [`src/webfont_load.c:234`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L234) `static int document_pass(wf_fetch_fn fetch, void *fctx, const char *page_url,
                   ...`
- `wf_load_document` (function) [`src/webfont_load.c:269`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L269) `int wf_load_document(wf_fetch_fn fetch, void *fctx, const char *page_url,
                     co...`
- `wf_prefetch_document` (function) [`src/webfont_load.c:275`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/webfont_load.c#L275) `int wf_prefetch_document(wf_fetch_fn fetch, void *fctx, const char *page_url,
                   ...`

## src/wire_h2.c
Depends on: [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wire_identity.h)
- `real_of` (function) [`src/wire_h2.c:30`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_h2.c#L30) `static void *real_of(const char *name)` -- _Static_assert(sizeof(wid_h2_setting) == sizeof(nghttp2_settings_entry), "settings layout")...
- `nghttp2_submit_settings` (function) [`src/wire_h2.c:32`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_h2.c#L32) `WH2_EXPORT int nghttp2_submit_settings(nghttp2_session *session, uint8_t flags,
                 ...`
- `nghttp2_session_set_local_window_size` (function) [`src/wire_h2.c:42`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_h2.c#L42) `WH2_EXPORT int nghttp2_session_set_local_window_size(nghttp2_session *session, uint8_t flags,
   ...`
- `nghttp2_submit_request` (function) [`src/wire_h2.c:50`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_h2.c#L50) `WH2_EXPORT int32_t nghttp2_submit_request(nghttp2_session *session,
                             ...`

## src/wire_identity.c
Depends on: [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wire_identity.h)
- `wid_h2_settings` (function) [`src/wire_identity.c:8`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_identity.c#L8) `size_t wid_h2_settings(wid_h2_setting *out, size_t cap)`
- `wid_h2_rank` (function) [`src/wire_identity.c:20`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_identity.c#L20) `int wid_h2_rank(const uint8_t *name, size_t len)`
- `wid_h2_order` (function) [`src/wire_identity.c:40`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_identity.c#L40) `size_t wid_h2_order(const wid_h2_hdr *in, size_t n, wid_h2_hdr *out, size_t cap)`
- `wid_rsl_parse` (function) [`src/wire_identity.c:57`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_identity.c#L57) `int wid_rsl_parse(const uint8_t *in, size_t len, unsigned *fragment)`
- `wid_ech_grease` (function) [`src/wire_identity.c:65`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_identity.c#L65) `size_t wid_ech_grease(const uint8_t *rnd, size_t rnd_len, uint8_t *out, size_t cap)`

## src/wire_tls.c
Depends on: [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wire_identity.h), [`include/wire_tls.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wire_tls.h)
- `add_ext` (function) [`src/wire_tls.c:10`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_tls.c#L10) `static int add_ext(SSL *s, unsigned int type, unsigned int context, const unsigned char **out,
  ...`
- `free_ext` (function) [`src/wire_tls.c:40`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_tls.c#L40) `static void free_ext(SSL *s, unsigned int type, unsigned int context, const unsigned char *out,
 ...`
- `parse_ext` (function) [`src/wire_tls.c:46`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_tls.c#L46) `static int parse_ext(SSL *s, unsigned int type, unsigned int context, const unsigned char *in,
  ...`
- `wtl_apply` (function) [`src/wire_tls.c:68`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wire_tls.c#L68) `int wtl_apply(void *ssl_ctx, const wtl_opts *opts)`

## src/wl_display.c
Depends on: [`include/wl_display.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wl_display.h)
- `wd_index` (function) [`src/wl_display.c:13`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wl_display.c#L13) `static int wd_index(const char *name, unsigned long *idx)`
- `wd_pick` (function) [`src/wl_display.c:27`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wl_display.c#L27) `int wd_pick(const char *const *names, size_t n, char *out, size_t cap)`
- `wd_resolve_env` (function) [`src/wl_display.c:42`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wl_display.c#L42) `int wd_resolve_env(void)`

## src/wl_guard.c
Depends on: [`include/wl_guard.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/wl_guard.h)
- `guard_main` (function) [`src/wl_guard.c:26`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wl_guard.c#L26) `static void *guard_main(void *arg)`
- `wlg_start` (function) [`src/wl_guard.c:45`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wl_guard.c#L45) `wl_guard *wlg_start(struct wl_display *display)`
- `wlg_stop` (function) [`src/wl_guard.c:61`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/wl_guard.c#L61) `void wlg_stop(wl_guard *g)`

## src/ws_hub.c
Depends on: [`include/ws_hub.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/ws_hub.h)
- `dup_str` (function) [`src/ws_hub.c:54`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L54) `static char *dup_str(const char *s)`
- `job_free` (function) [`src/ws_hub.c:63`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L63) `static void job_free(wh_job *j)`
- `job_str` (function) [`src/ws_hub.c:71`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L71) `static int job_str(wh_job *j, size_t slot, const char **field)` -- if (n == (size_t)-1) return NULL; char *d = (char *)malloc(n + 1); if (d != NULL) memcpy(d, s, n + 1); return d; }...
- `open_thread` (function) [`src/ws_hub.c:79`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L79) `static void *open_thread(void *arg)`
- `conn_clear` (function) [`src/ws_hub.c:98`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L98) `static void conn_clear(wh_conn *c)`
- `find_id` (function) [`src/ws_hub.c:104`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L104) `static wh_conn *find_id(wh_hub *h, int id)`
- `find_token` (function) [`src/ws_hub.c:110`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L110) `static wh_conn *find_token(wh_hub *h, uint64_t token)`
- `wh_new` (function) [`src/ws_hub.c:116`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L116) `wh_hub *wh_new(void)`
- `wh_free` (function) [`src/ws_hub.c:129`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L129) `void wh_free(wh_hub *h)`
- `wh_notify_fd` (function) [`src/ws_hub.c:144`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L144) `int wh_notify_fd(const wh_hub *h)`
- `wh_open_async` (function) [`src/ws_hub.c:148`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L148) `int wh_open_async(wh_hub *h, int id, const char *url, const sf_config *cfg)`
- `wh_on_notify` (function) [`src/ws_hub.c:191`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L191) `void wh_on_notify(wh_hub *h, wh_emit_fn emit, void *ctx)`
- `wh_send` (function) [`src/ws_hub.c:220`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L220) `int wh_send(wh_hub *h, int id, const void *data, size_t len, int binary)`
- `wh_close` (function) [`src/ws_hub.c:227`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L227) `void wh_close(wh_hub *h, int id)`
- `wh_close_all` (function) [`src/ws_hub.c:233`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L233) `void wh_close_all(wh_hub *h)`
- `wh_poll_fds` (function) [`src/ws_hub.c:239`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L239) `size_t wh_poll_fds(const wh_hub *h, struct pollfd *out, int *ids, size_t cap)`
- `fail_conn` (function) [`src/ws_hub.c:257`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L257) `static void fail_conn(wh_conn *c, int id, wh_emit_fn emit, void *ctx)` -- const wh_conn *c = &h->c[i]; if (!c->used || c->pending || c->ws == NULL) continue; int fd = sf_ws_fd(c->ws); if (fd...
- `wh_on_readable` (function) [`src/ws_hub.c:265`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L265) `void wh_on_readable(wh_hub *h, int id, wh_emit_fn emit, void *ctx)`
- `wh_count` (function) [`src/ws_hub.c:313`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/ws_hub.c#L313) `size_t wh_count(const wh_hub *h)`

## src/xfer_loop.c
Depends on: [`include/xfer_loop.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/xfer_loop.h)
- `finish` (function) [`src/xfer_loop.c:30`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/xfer_loop.c#L30) `static void finish(xl_job *j, CURLcode rc)`
- `admit_queued` (function) [`src/xfer_loop.c:38`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/xfer_loop.c#L38) `static void admit_queued(void)`
- `collect_finished` (function) [`src/xfer_loop.c:51`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/xfer_loop.c#L51) `static void collect_finished(void)`
- `loop_main` (function) [`src/xfer_loop.c:64`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/xfer_loop.c#L64) `static void *loop_main(void *arg)`
- `start_loop` (function) [`src/xfer_loop.c:76`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/xfer_loop.c#L76) `static void start_loop(void)`
- `xl_run` (function) [`src/xfer_loop.c:96`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/xfer_loop.c#L96) `CURLcode xl_run(CURL *h)`

## src/zip_read.c
Depends on: [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/webext.h), [`include/zip_read.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/zip_read.h)
- `rd16` (function) [`src/zip_read.c:31`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L31) `static uint16_t rd16(const uint8_t *p)`
- `rd32` (function) [`src/zip_read.c:32`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L32) `static uint32_t rd32(const uint8_t *p)`
- `zr_crx_payload` (function) [`src/zip_read.c:34`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L34) `const uint8_t *zr_crx_payload(const uint8_t *data, size_t len, size_t *zip_len)`
- `find_eocd` (function) [`src/zip_read.c:61`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L61) `static long find_eocd(const uint8_t *d, size_t n)` -- skip = 12u + hs; } else if (ver == 2) { if (len < 16) return NULL; uint64_t ks = rd32(data + 8), ss = rd32(data +...
- `zr_open` (function) [`src/zip_read.c:70`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L70) `zr_archive *zr_open(const uint8_t *data, size_t len)`
- `zr_count` (function) [`src/zip_read.c:111`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L111) `size_t zr_count(const zr_archive *a)`
- `zr_name` (function) [`src/zip_read.c:113`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L113) `const char *zr_name(const zr_archive *a, size_t i)`
- `zr_find` (function) [`src/zip_read.c:115`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L115) `long zr_find(const zr_archive *a, const char *name)`
- `zr_extract` (function) [`src/zip_read.c:121`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L121) `uint8_t *zr_extract(const zr_archive *a, size_t i, size_t cap, size_t *len)`
- `zr_free` (function) [`src/zip_read.c:156`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zip_read.c#L156) `void zr_free(zr_archive *a)`

## src/zoom.c
Depends on: [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/include/zoom.h)
- `zm_clamp` (function) [`src/zoom.c:14`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zoom.c#L14) `int zm_clamp(int pct)`
- `zm_zoom_in` (function) [`src/zoom.c:20`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zoom.c#L20) `int zm_zoom_in(int pct)`
- `zm_zoom_out` (function) [`src/zoom.c:28`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zoom.c#L28) `int zm_zoom_out(int pct)`
- `zm_reset` (function) [`src/zoom.c:36`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zoom.c#L36) `int zm_reset(void)`
- `zm_scale` (function) [`src/zoom.c:40`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zoom.c#L40) `double zm_scale(int pct)`
- `zm_apply` (function) [`src/zoom.c:44`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/src/zoom.c#L44) `double zm_apply(double base_px, int pct)`

## tools/csplit.py
- `skip_ws_comments` (function) [`tools/csplit.py:43`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/csplit.py#L43) `def skip_ws_comments(j)`
- `strip_comments` (function) [`tools/csplit.py:124`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/csplit.py#L124) `def strip_comments(s)`
- `strip_strings` (function) [`tools/csplit.py:129`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/csplit.py#L129) `def strip_strings(s)`
- `unit_of` (function) [`tools/csplit.py:167`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/csplit.py#L167) `def unit_of(line)`
- `unstatic` (function) [`tools/csplit.py:198`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/csplit.py#L198) `def unstatic(s)`

## tools/css_props.py
- `cstr` (function) [`tools/css_props.py:25`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/css_props.py#L25) `def cstr(s)`
- `main` (function) [`tools/css_props.py:29`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/css_props.py#L29) `def main()`

## tools/fbench.py
- `load_baseline` (function) [`tools/fbench.py:53`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L53) `def load_baseline()`
- `load_current` (function) [`tools/fbench.py:66`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L66) `def load_current()`
- `luma` (function) [`tools/fbench.py:79`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L79) `def luma(img)`
- `bands` (function) [`tools/fbench.py:83`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L83) `def bands(fd, ff, band)`
- `sbs` (function) [`tools/fbench.py:95`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L95) `def sbs(name, start, nrows)`
- `publish_readme` (function) [`tools/fbench.py:114`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L114) `def publish_readme(name, score)` -- Rewrite the README picture of `name` and the score printed beside its label.
- `run_timer` (function) [`tools/fbench.py:140`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L140) `def run_timer(tool, pages, runs)` -- Runs a timing tool over the pages; returns ({name: median ms}, exit code).
- `load_timing_baseline` (function) [`tools/fbench.py:158`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L158) `def load_timing_baseline()`
- `publish_timing` (function) [`tools/fbench.py:171`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L171) `def publish_timing(rows)` -- Rewrites the README timing table (between the markers) for the README pages timed.
- `timing` (function) [`tools/fbench.py:193`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L193) `def timing(names, runs, readme)`
- `main` (function) [`tools/fbench.py:227`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fbench.py#L227) `def main()`

## tools/ffgeom.py
- `load_rows` (function) [`tools/ffgeom.py:116`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L116) `def load_rows(path)`
- `lum` (function) [`tools/ffgeom.py:169`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L169) `def lum(p)`
- `lum_at` (function) [`tools/ffgeom.py:181`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L181) `def lum_at(x, y)`
- `bit` (function) [`tools/ffgeom.py:206`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L206) `def bit(grid_row, cell, origin)`
- `word` (function) [`tools/ffgeom.py:209`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L209) `def word(grid_row, origin)`
- `decode` (function) [`tools/ffgeom.py:239`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L239) `def decode(path)`
- `probe` (function) [`tools/ffgeom.py:265`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L265) `def probe(page, selector, out_html)`
- `height_probe` (function) [`tools/ffgeom.py:279`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L279) `def height_probe(page, out_html)`
- `height` (function) [`tools/ffgeom.py:292`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L292) `def height(path)` -- Decodes the scrollHeight carried by the #__ffh sentinel: the probe encodes one rect (its height), which decode()...
- `main` (function) [`tools/ffgeom.py:301`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffgeom.py#L301) `def main(argv)`

## tools/ffq.py
- `main` (function) [`tools/ffq.py:22`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffq.py#L22) `def main()`

## tools/ffshot.py
- `main` (function) [`tools/ffshot.py:24`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/ffshot.py#L24) `def main()`

## tools/fftime.py
- `main` (function) [`tools/fftime.py:38`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/fftime.py#L38) `def main()`

## tools/gen_psl.c
- `vec_push` (function) [`tools/gen_psl.c:27`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/gen_psl.c#L27) `static void vec_push(vec *v, const char *s)`
- `cmp_str` (function) [`tools/gen_psl.c:38`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/gen_psl.c#L38) `static int cmp_str(const void *a, const void *b)`
- `sort_unique` (function) [`tools/gen_psl.c:43`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/gen_psl.c#L43) `static void sort_unique(vec *v)` -- v->cap = v->cap ? v->cap * 2 : 1024; v->items = (char **)realloc(v->items, v->cap * sizeof *v->items); if (v->items...
- `ascii_lower` (function) [`tools/gen_psl.c:55`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/gen_psl.c#L55) `static void ascii_lower(char *s)` -- /* Sorts then drops adjacent duplicates in place. static void sort_unique(vec *v) { qsort(v->items, v->len, sizeof...
- `emit` (function) [`tools/gen_psl.c:61`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/gen_psl.c#L61) `static void emit(const char *name, vec *v)`
- `main` (function) [`tools/gen_psl.c:67`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/gen_psl.c#L67) `int main(int argc, char **argv)`

## tools/guiscroll.py
Depends on: [`tools/guitime.py`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guitime.py)
- `phase_ms` (function) [`tools/guiscroll.py:38`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guiscroll.py#L38) `def phase_ms(line, phase)`
- `one_page` (function) [`tools/guiscroll.py:48`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guiscroll.py#L48) `def one_page(binary, page, env, prof, tmp, notches, hover)`
- `main` (function) [`tools/guiscroll.py:95`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guiscroll.py#L95) `def main()`
- `procs_display` (function) [`tools/guiscroll.py:149`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guiscroll.py#L149) `def procs_display(procs)` -- The X display guitime.start_display put Xvfb on (it is the second process's argv).

## tools/guishot.py
Depends on: [`tools/guitime.py`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guitime.py)
- `xdo` (function) [`tools/guishot.py:42`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guishot.py#L42) `def xdo(env)`
- `main` (function) [`tools/guishot.py:47`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guishot.py#L47) `def main()`

## tools/guistall.py
Depends on: [`tools/guitime.py`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guitime.py)
- `phases_of` (function) [`tools/guistall.py:37`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guistall.py#L37) `def phases_of(lines)`
- `drive` (function) [`tools/guistall.py:49`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guistall.py#L49) `def drive(xenv)`
- `xdo` (function) [`tools/guistall.py:50`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guistall.py#L50) `def xdo()`
- `one_page` (function) [`tools/guistall.py:66`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guistall.py#L66) `def one_page(a, url, env, tmp)`
- `main` (function) [`tools/guistall.py:95`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guistall.py#L95) `def main()`

## tools/guitime.py
Imported by: [`tools/guiscroll.py`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guiscroll.py), [`tools/guishot.py`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guishot.py), [`tools/guistall.py`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guistall.py)
- `start_display` (function) [`tools/guitime.py:34`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guitime.py#L34) `def start_display(workdir)` -- Starts Xvfb and a nested weston; returns (env, processes) or None when unavailable.
- `one_run` (function) [`tools/guitime.py:67`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guitime.py#L67) `def one_run(binary, page, env, hosts_dir, tmp)`
- `main` (function) [`tools/guitime.py:96`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/guitime.py#L96) `def main()`

## tools/idl_dump.js
- `walk` (function) [`tools/idl_dump.js:2`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/idl_dump.js#L2)

## tools/idl_lengths.py
- `load` (function) [`tools/idl_lengths.py:18`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/idl_lengths.py#L18) `def load(path)`
- `keep` (function) [`tools/idl_lengths.py:28`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/idl_lengths.py#L28) `def keep(key)`
- `main` (function) [`tools/idl_lengths.py:37`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/idl_lengths.py#L37) `def main()`

## tools/idl_parents.py
- `main` (function) [`tools/idl_parents.py:32`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/idl_parents.py#L32) `def main()`

## tools/mutate.py
- `line_sites` (function) [`tools/mutate.py:41`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/mutate.py#L41) `def line_sites(text)`
- `mutate_line` (function) [`tools/mutate.py:75`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/mutate.py#L75) `def mutate_line(line, op)`
- `find_modules` (function) [`tools/mutate.py:107`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/mutate.py#L107) `def find_modules(root)`
- `run_make` (function) [`tools/mutate.py:116`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/mutate.py#L116) `def run_make(root, target)`
- `run_bin` (function) [`tools/mutate.py:125`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/mutate.py#L125) `def run_bin(path)`
- `main` (function) [`tools/mutate.py:137`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/mutate.py#L137) `def main(argv)`

## tools/pngdiff.c
- `pd_reader_close` (function) [`tools/pngdiff.c:79`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L79) `static void pd_reader_close(pd_reader *r)`
- `pd_reader_open` (function) [`tools/pngdiff.c:88`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L88) `static int pd_reader_open(pd_reader *r, const char *path)` -- Opens `path` and normalises whatever colour type it carries into 8-bit RGB, so * the two passes below can assume...
- `png_set_background` (function) [`tools/pngdiff.c:116`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L116) `png_set_background(r->png, &(png_color_16)` -- Compose against white rather than dropping alpha: a transparent region of a screenshot is what the viewer would see...
- `pd_lum` (function) [`tools/pngdiff.c:141`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L141) `static double pd_lum(const png_byte *p)`
- `pd_background` (function) [`tools/pngdiff.c:147`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L147) `static int pd_background(const char *path, double *out_bg)` -- Pass 1: the modal luminance IS the page background.
- `pd_profile_of` (function) [`tools/pngdiff.c:175`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L175) `static int pd_profile_of(const char *path, pd_profile *out)` -- int b = (int)(pd_lum(&r.row[(size_t)x * 3u]) + 0.5); if (b < 0) b = 0; if (b > 255) b = 255; hist[b]++; } } int best...
- `pd_mae` (function) [`tools/pngdiff.c:227`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L227) `static double pd_mae(const double *a, const double *b, size_t n)`
- `main` (function) [`tools/pngdiff.c:233`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngdiff.c#L233) `int main(int argc, char **argv)`

## tools/pngprof.py
- `load_rows` (function) [`tools/pngprof.py:41`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngprof.py#L41) `def load_rows(path)`
- `lum` (function) [`tools/pngprof.py:95`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngprof.py#L95) `def lum(p)`
- `render_glyph` (function) [`tools/pngprof.py:99`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngprof.py#L99) `def render_glyph(v)`
- `main` (function) [`tools/pngprof.py:109`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/pngprof.py#L109) `def main(argv)`

## tools/prune.py
- `main` (function) [`tools/prune.py:21`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/prune.py#L21) `def main()`

## tools/snapshot.py
- `fetch` (function) [`tools/snapshot.py:18`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot.py#L18) `def fetch(url)`
- `expand_imports` (function) [`tools/snapshot.py:32`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot.py#L32) `def expand_imports(css, base, depth)` -- Replace each @import with the imported text (wrapped in @media when the import carries a media condition), resolved...
- `repl` (function) [`tools/snapshot.py:35`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot.py#L35) `def repl(m)`
- `inline_css` (function) [`tools/snapshot.py:49`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot.py#L49) `def inline_css(html, base)`
- `repl` (function) [`tools/snapshot.py:50`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot.py#L50) `def repl(m)`
- `main` (function) [`tools/snapshot.py:74`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot.py#L74) `def main()`

## tools/snapshot_age.py
- `main` (function) [`tools/snapshot_age.py:16`](https://github.com/grisuno/FreeDom/blob/784fdb6645fadebee26fdd4bbecba906be39705e/tools/snapshot_age.py#L16) `def main()`

