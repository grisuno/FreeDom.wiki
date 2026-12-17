# API (page 20 of 20)
Previous: [API_p19.md](Agent-API_p19)

## src/webfont.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/data_url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/webfont.h)
- `candidates` (function) [`src/webfont.c:7`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L7) `* understanding just far enough to find candidates (family + first url() per * src entry + weight/style descriptors);`
- `is_ws` (function) [`src/webfont.c:19`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L19) `static int is_ws(char c)`
- `lower_ch` (function) [`src/webfont.c:23`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L23) `static int lower_ch(char c)`
- `ci_eq_span` (function) [`src/webfont.c:28`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L28) `static int ci_eq_span(const char *s, size_t n, const char *kw)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> static int is_ws(char c) { return c == ' ' || c == '\t'...
- `wf_list_free` (function) [`src/webfont.c:49`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L49) `void wf_list_free(wf_list *l)`
- `wf_ref_move` (function) [`src/webfont.c:64`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L64) `void wf_ref_move(wf_ref *dst, wf_ref *src)`
- `wf_supported_format` (function) [`src/webfont.c:74`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L74) `int wf_supported_format(const char *fmt)`
- `emit_slot` (function) [`src/webfont.c:86`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L86) `static wf_ref *emit_slot(wf_list *out)` -- The base token: `woff2-variations` and `woff2 supports variations` (which the * scanner may have truncated) name the...
- `emit_family_format` (function) [`src/webfont.c:101`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L101) `static void emit_family_format(wf_ref *r, const char *family, const char *format)`
- `span_is_data` (function) [`src/webfont.c:117`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L117) `static int span_is_data(const char *span, size_t slen)` -- if (fl >= WF_FAMILY_MAX) fl = WF_FAMILY_MAX - 1; memcpy(r->family, family, fl); r->family[fl] = '\0'; if (format !=...
- `emit` (function) [`src/webfont.c:129`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L129) `static void emit(wf_list *out, const char *family,
                 const char *url, size_t ulen,...` -- /* True when span[0,slen) is a data: URL (case-insensitive scheme). static int span_is_data(const char *span, size_t...
- `emit_data` (function) [`src/webfont.c:145`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L145) `static void emit_data(wf_list *out, const char *family,
                      const char *span, s...` -- Appends one data: ref, decoding the bytes NOW (a data: URL never fits url[]; * the bytes ride the ref instead).
- `scan_face_block` (function) [`src/webfont.c:182`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L182) `static void scan_face_block(const char *s, size_t bstart, size_t bend,
                          ...` -- Parses one @font-face {...} body (bstart..bend, braces excluded) into the block's family/weight/style, then emits...
- `lower_ch` (function) [`src/webfont.c:313`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L313) `&& lower_ch(s[k]) == 's' && k + 3 < bend
                && lower_ch(s[k + 1]) == 'r' && lower_ch...`
- `wf_scan` (function) [`src/webfont.c:429`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont.c#L429) `int wf_scan(const char *css, size_t len, wf_list *out)`

## src/webfont_load.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/data_url.h), [`include/req_meta.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/req_meta.h), [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/text_shape.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/webfont.h), [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/webfont_load.h)
- `here` (function) [`src/webfont_load.c:23`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L23) `* filtered here (a "" hint may still name one);`
- `ctype_ok` (function) [`src/webfont_load.c:25`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L25) `static int ctype_ok(const char *ct)` -- Content types worth downloading as fonts.
- `key_find` (function) [`src/webfont_load.c:68`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L68) `static int key_find(wf_key *keys, size_t nkeys, unsigned h, int b, int i)`
- `ref` (function) [`src/webfont_load.c:172`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L172) `* their ref (the register call copies what it keeps). */ if (!is_data) free(fbytes);`
- `scan_inline` (function) [`src/webfont_load.c:183`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L183) `static void scan_inline(const char *html, size_t len, const char *page_url,
                     ...` -- Finds inline <style>...</style> bodies in html (case-insensitive tags) and processes each sheet's refs against the...
- `document_pass` (function) [`src/webfont_load.c:234`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L234) `static int document_pass(wf_fetch_fn fetch, void *fctx, const char *page_url,
                   ...`
- `wf_load_document` (function) [`src/webfont_load.c:269`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L269) `int wf_load_document(wf_fetch_fn fetch, void *fctx, const char *page_url,
                     co...`
- `wf_prefetch_document` (function) [`src/webfont_load.c:275`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/webfont_load.c#L275) `int wf_prefetch_document(wf_fetch_fn fetch, void *fctx, const char *page_url,
                   ...`

## src/wire_h2.c
Depends on: [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/wire_identity.h)
- `real_of` (function) [`src/wire_h2.c:30`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_h2.c#L30) `static void *real_of(const char *name)` -- _Static_assert(sizeof(wid_h2_setting) == sizeof(nghttp2_settings_entry), "settings layout")...
- `nghttp2_submit_settings` (function) [`src/wire_h2.c:32`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_h2.c#L32) `WH2_EXPORT int nghttp2_submit_settings(nghttp2_session *session, uint8_t flags,
                 ...`
- `nghttp2_session_set_local_window_size` (function) [`src/wire_h2.c:42`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_h2.c#L42) `WH2_EXPORT int nghttp2_session_set_local_window_size(nghttp2_session *session, uint8_t flags,
   ...`
- `nghttp2_submit_request` (function) [`src/wire_h2.c:50`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_h2.c#L50) `WH2_EXPORT int32_t nghttp2_submit_request(nghttp2_session *session,
                             ...`

## src/wire_identity.c
Depends on: [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/wire_identity.h)
- `wid_h2_settings` (function) [`src/wire_identity.c:8`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_identity.c#L8) `size_t wid_h2_settings(wid_h2_setting *out, size_t cap)`
- `wid_h2_rank` (function) [`src/wire_identity.c:20`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_identity.c#L20) `int wid_h2_rank(const uint8_t *name, size_t len)`
- `wid_h2_order` (function) [`src/wire_identity.c:40`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_identity.c#L40) `size_t wid_h2_order(const wid_h2_hdr *in, size_t n, wid_h2_hdr *out, size_t cap)`
- `wid_rsl_parse` (function) [`src/wire_identity.c:57`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_identity.c#L57) `int wid_rsl_parse(const uint8_t *in, size_t len, unsigned *fragment)`
- `wid_ech_grease` (function) [`src/wire_identity.c:65`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_identity.c#L65) `size_t wid_ech_grease(const uint8_t *rnd, size_t rnd_len, uint8_t *out, size_t cap)`

## src/wire_tls.c
Depends on: [`include/wire_identity.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/wire_identity.h), [`include/wire_tls.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/wire_tls.h)
- `add_ext` (function) [`src/wire_tls.c:10`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_tls.c#L10) `static int add_ext(SSL *s, unsigned int type, unsigned int context, const unsigned char **out,
  ...`
- `free_ext` (function) [`src/wire_tls.c:40`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_tls.c#L40) `static void free_ext(SSL *s, unsigned int type, unsigned int context, const unsigned char *out,
 ...`
- `parse_ext` (function) [`src/wire_tls.c:46`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_tls.c#L46) `static int parse_ext(SSL *s, unsigned int type, unsigned int context, const unsigned char *in,
  ...`
- `wtl_apply` (function) [`src/wire_tls.c:68`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wire_tls.c#L68) `int wtl_apply(void *ssl_ctx, const wtl_opts *opts)`

## src/wl_display.c
Depends on: [`include/wl_display.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/wl_display.h)
- `wd_index` (function) [`src/wl_display.c:13`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wl_display.c#L13) `static int wd_index(const char *name, unsigned long *idx)`
- `wd_pick` (function) [`src/wl_display.c:27`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wl_display.c#L27) `int wd_pick(const char *const *names, size_t n, char *out, size_t cap)`
- `wd_resolve_env` (function) [`src/wl_display.c:42`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wl_display.c#L42) `int wd_resolve_env(void)`

## src/wl_guard.c
Depends on: [`include/wl_guard.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/wl_guard.h)
- `guard_main` (function) [`src/wl_guard.c:26`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wl_guard.c#L26) `static void *guard_main(void *arg)`
- `wlg_start` (function) [`src/wl_guard.c:45`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wl_guard.c#L45) `wl_guard *wlg_start(struct wl_display *display)`
- `wlg_stop` (function) [`src/wl_guard.c:61`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/wl_guard.c#L61) `void wlg_stop(wl_guard *g)`

## src/ws_hub.c
Depends on: [`include/ws_hub.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/ws_hub.h)
- `dup_str` (function) [`src/ws_hub.c:54`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L54) `static char *dup_str(const char *s)`
- `job_free` (function) [`src/ws_hub.c:63`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L63) `static void job_free(wh_job *j)`
- `job_str` (function) [`src/ws_hub.c:71`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L71) `static int job_str(wh_job *j, size_t slot, const char **field)` -- if (n == (size_t)-1) return NULL; char *d = (char *)malloc(n + 1); if (d != NULL) memcpy(d, s, n + 1); return d; }...
- `open_thread` (function) [`src/ws_hub.c:79`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L79) `static void *open_thread(void *arg)`
- `conn_clear` (function) [`src/ws_hub.c:98`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L98) `static void conn_clear(wh_conn *c)`
- `find_id` (function) [`src/ws_hub.c:104`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L104) `static wh_conn *find_id(wh_hub *h, int id)`
- `find_token` (function) [`src/ws_hub.c:110`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L110) `static wh_conn *find_token(wh_hub *h, uint64_t token)`
- `wh_new` (function) [`src/ws_hub.c:116`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L116) `wh_hub *wh_new(void)`
- `wh_free` (function) [`src/ws_hub.c:129`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L129) `void wh_free(wh_hub *h)`
- `wh_notify_fd` (function) [`src/ws_hub.c:144`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L144) `int wh_notify_fd(const wh_hub *h)`
- `wh_open_async` (function) [`src/ws_hub.c:148`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L148) `int wh_open_async(wh_hub *h, int id, const char *url, const sf_config *cfg)`
- `wh_on_notify` (function) [`src/ws_hub.c:191`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L191) `void wh_on_notify(wh_hub *h, wh_emit_fn emit, void *ctx)`
- `wh_send` (function) [`src/ws_hub.c:220`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L220) `int wh_send(wh_hub *h, int id, const void *data, size_t len, int binary)`
- `wh_close` (function) [`src/ws_hub.c:227`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L227) `void wh_close(wh_hub *h, int id)`
- `wh_close_all` (function) [`src/ws_hub.c:233`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L233) `void wh_close_all(wh_hub *h)`
- `wh_poll_fds` (function) [`src/ws_hub.c:239`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L239) `size_t wh_poll_fds(const wh_hub *h, struct pollfd *out, int *ids, size_t cap)`
- `fail_conn` (function) [`src/ws_hub.c:257`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L257) `static void fail_conn(wh_conn *c, int id, wh_emit_fn emit, void *ctx)` -- const wh_conn *c = &h->c[i]; if (!c->used || c->pending || c->ws == NULL) continue; int fd = sf_ws_fd(c->ws); if (fd...
- `wh_on_readable` (function) [`src/ws_hub.c:265`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L265) `void wh_on_readable(wh_hub *h, int id, wh_emit_fn emit, void *ctx)`
- `wh_count` (function) [`src/ws_hub.c:313`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/ws_hub.c#L313) `size_t wh_count(const wh_hub *h)`

## src/xfer_loop.c
Depends on: [`include/xfer_loop.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/xfer_loop.h)
- `finish` (function) [`src/xfer_loop.c:30`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/xfer_loop.c#L30) `static void finish(xl_job *j, CURLcode rc)`
- `admit_queued` (function) [`src/xfer_loop.c:38`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/xfer_loop.c#L38) `static void admit_queued(void)`
- `collect_finished` (function) [`src/xfer_loop.c:51`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/xfer_loop.c#L51) `static void collect_finished(void)`
- `loop_main` (function) [`src/xfer_loop.c:64`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/xfer_loop.c#L64) `static void *loop_main(void *arg)`
- `start_loop` (function) [`src/xfer_loop.c:76`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/xfer_loop.c#L76) `static void start_loop(void)`
- `xl_run` (function) [`src/xfer_loop.c:96`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/xfer_loop.c#L96) `CURLcode xl_run(CURL *h)`

## src/zip_read.c
Depends on: [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/webext.h), [`include/zip_read.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/zip_read.h)
- `rd16` (function) [`src/zip_read.c:31`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L31) `static uint16_t rd16(const uint8_t *p)`
- `rd32` (function) [`src/zip_read.c:32`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L32) `static uint32_t rd32(const uint8_t *p)`
- `zr_crx_payload` (function) [`src/zip_read.c:34`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L34) `const uint8_t *zr_crx_payload(const uint8_t *data, size_t len, size_t *zip_len)`
- `find_eocd` (function) [`src/zip_read.c:61`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L61) `static long find_eocd(const uint8_t *d, size_t n)` -- skip = 12u + hs; } else if (ver == 2) { if (len < 16) return NULL; uint64_t ks = rd32(data + 8), ss = rd32(data +...
- `zr_open` (function) [`src/zip_read.c:70`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L70) `zr_archive *zr_open(const uint8_t *data, size_t len)`
- `zr_count` (function) [`src/zip_read.c:111`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L111) `size_t zr_count(const zr_archive *a)`
- `zr_name` (function) [`src/zip_read.c:113`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L113) `const char *zr_name(const zr_archive *a, size_t i)`
- `zr_find` (function) [`src/zip_read.c:115`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L115) `long zr_find(const zr_archive *a, const char *name)`
- `zr_extract` (function) [`src/zip_read.c:121`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L121) `uint8_t *zr_extract(const zr_archive *a, size_t i, size_t cap, size_t *len)`
- `zr_free` (function) [`src/zip_read.c:156`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zip_read.c#L156) `void zr_free(zr_archive *a)`

## src/zoom.c
Depends on: [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/include/zoom.h)
- `zm_clamp` (function) [`src/zoom.c:14`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zoom.c#L14) `int zm_clamp(int pct)`
- `zm_zoom_in` (function) [`src/zoom.c:20`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zoom.c#L20) `int zm_zoom_in(int pct)`
- `zm_zoom_out` (function) [`src/zoom.c:28`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zoom.c#L28) `int zm_zoom_out(int pct)`
- `zm_reset` (function) [`src/zoom.c:36`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zoom.c#L36) `int zm_reset(void)`
- `zm_scale` (function) [`src/zoom.c:40`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zoom.c#L40) `double zm_scale(int pct)`
- `zm_apply` (function) [`src/zoom.c:44`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/src/zoom.c#L44) `double zm_apply(double base_px, int pct)`

## tools/csplit.py
- `skip_ws_comments` (function) [`tools/csplit.py:43`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/csplit.py#L43) `def skip_ws_comments(j)`
- `strip_comments` (function) [`tools/csplit.py:124`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/csplit.py#L124) `def strip_comments(s)`
- `strip_strings` (function) [`tools/csplit.py:129`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/csplit.py#L129) `def strip_strings(s)`
- `unit_of` (function) [`tools/csplit.py:167`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/csplit.py#L167) `def unit_of(line)`
- `unstatic` (function) [`tools/csplit.py:198`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/csplit.py#L198) `def unstatic(s)`

## tools/css_props.py
- `cstr` (function) [`tools/css_props.py:25`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/css_props.py#L25) `def cstr(s)`
- `main` (function) [`tools/css_props.py:29`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/css_props.py#L29) `def main()`

## tools/fbench.py
- `load_baseline` (function) [`tools/fbench.py:53`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L53) `def load_baseline()`
- `load_current` (function) [`tools/fbench.py:66`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L66) `def load_current()`
- `luma` (function) [`tools/fbench.py:79`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L79) `def luma(img)`
- `bands` (function) [`tools/fbench.py:83`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L83) `def bands(fd, ff, band)`
- `sbs` (function) [`tools/fbench.py:95`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L95) `def sbs(name, start, nrows)`
- `publish_readme` (function) [`tools/fbench.py:114`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L114) `def publish_readme(name, score)` -- Rewrite the README picture of `name` and the score printed beside its label.
- `run_timer` (function) [`tools/fbench.py:140`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L140) `def run_timer(tool, pages, runs)` -- Runs a timing tool over the pages; returns ({name: median ms}, exit code).
- `load_timing_baseline` (function) [`tools/fbench.py:158`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L158) `def load_timing_baseline()`
- `publish_timing` (function) [`tools/fbench.py:171`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L171) `def publish_timing(rows)` -- Rewrites the README timing table (between the markers) for the README pages timed.
- `timing` (function) [`tools/fbench.py:193`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L193) `def timing(names, runs, readme)`
- `main` (function) [`tools/fbench.py:227`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fbench.py#L227) `def main()`

## tools/ffgeom.py
- `load_rows` (function) [`tools/ffgeom.py:116`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L116) `def load_rows(path)`
- `lum` (function) [`tools/ffgeom.py:169`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L169) `def lum(p)`
- `lum_at` (function) [`tools/ffgeom.py:181`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L181) `def lum_at(x, y)`
- `bit` (function) [`tools/ffgeom.py:206`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L206) `def bit(grid_row, cell, origin)`
- `word` (function) [`tools/ffgeom.py:209`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L209) `def word(grid_row, origin)`
- `decode` (function) [`tools/ffgeom.py:239`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L239) `def decode(path)`
- `probe` (function) [`tools/ffgeom.py:265`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L265) `def probe(page, selector, out_html)`
- `height_probe` (function) [`tools/ffgeom.py:279`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L279) `def height_probe(page, out_html)`
- `height` (function) [`tools/ffgeom.py:292`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L292) `def height(path)` -- Decodes the scrollHeight carried by the #__ffh sentinel: the probe encodes one rect (its height), which decode()...
- `main` (function) [`tools/ffgeom.py:301`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffgeom.py#L301) `def main(argv)`

## tools/ffq.py
- `main` (function) [`tools/ffq.py:22`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffq.py#L22) `def main()`

## tools/ffshot.py
- `main` (function) [`tools/ffshot.py:24`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/ffshot.py#L24) `def main()`

## tools/fftime.py
- `main` (function) [`tools/fftime.py:38`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/fftime.py#L38) `def main()`

## tools/gen_psl.c
- `vec_push` (function) [`tools/gen_psl.c:27`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/gen_psl.c#L27) `static void vec_push(vec *v, const char *s)`
- `cmp_str` (function) [`tools/gen_psl.c:38`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/gen_psl.c#L38) `static int cmp_str(const void *a, const void *b)`
- `sort_unique` (function) [`tools/gen_psl.c:43`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/gen_psl.c#L43) `static void sort_unique(vec *v)` -- v->cap = v->cap ? v->cap * 2 : 1024; v->items = (char **)realloc(v->items, v->cap * sizeof *v->items); if (v->items...
- `ascii_lower` (function) [`tools/gen_psl.c:55`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/gen_psl.c#L55) `static void ascii_lower(char *s)` -- /* Sorts then drops adjacent duplicates in place. static void sort_unique(vec *v) { qsort(v->items, v->len, sizeof...
- `emit` (function) [`tools/gen_psl.c:61`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/gen_psl.c#L61) `static void emit(const char *name, vec *v)`
- `main` (function) [`tools/gen_psl.c:67`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/gen_psl.c#L67) `int main(int argc, char **argv)`

## tools/guiscroll.py
Depends on: [`tools/guitime.py`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guitime.py)
- `phase_ms` (function) [`tools/guiscroll.py:38`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guiscroll.py#L38) `def phase_ms(line, phase)`
- `one_page` (function) [`tools/guiscroll.py:48`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guiscroll.py#L48) `def one_page(binary, page, env, prof, tmp, notches, hover)`
- `main` (function) [`tools/guiscroll.py:95`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guiscroll.py#L95) `def main()`
- `procs_display` (function) [`tools/guiscroll.py:149`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guiscroll.py#L149) `def procs_display(procs)` -- The X display guitime.start_display put Xvfb on (it is the second process's argv).

## tools/guishot.py
Depends on: [`tools/guitime.py`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guitime.py)
- `xdo` (function) [`tools/guishot.py:47`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guishot.py#L47) `def xdo(env)`
- `main` (function) [`tools/guishot.py:52`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guishot.py#L52) `def main()`

## tools/guistall.py
Depends on: [`tools/guitime.py`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guitime.py)
- `phases_of` (function) [`tools/guistall.py:37`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guistall.py#L37) `def phases_of(lines)`
- `drive` (function) [`tools/guistall.py:49`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guistall.py#L49) `def drive(xenv)`
- `xdo` (function) [`tools/guistall.py:50`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guistall.py#L50) `def xdo()`
- `one_page` (function) [`tools/guistall.py:66`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guistall.py#L66) `def one_page(a, url, env, tmp)`
- `main` (function) [`tools/guistall.py:95`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guistall.py#L95) `def main()`

## tools/guitime.py
Imported by: [`tools/guiscroll.py`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guiscroll.py), [`tools/guishot.py`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guishot.py), [`tools/guistall.py`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guistall.py)
- `start_display` (function) [`tools/guitime.py:34`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guitime.py#L34) `def start_display(workdir)` -- Starts Xvfb and a nested weston; returns (env, processes) or None when unavailable.
- `one_run` (function) [`tools/guitime.py:67`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guitime.py#L67) `def one_run(binary, page, env, hosts_dir, tmp)`
- `main` (function) [`tools/guitime.py:96`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/guitime.py#L96) `def main()`

## tools/idl_dump.js
- `walk` (function) [`tools/idl_dump.js:2`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/idl_dump.js#L2)

## tools/idl_lengths.py
- `load` (function) [`tools/idl_lengths.py:18`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/idl_lengths.py#L18) `def load(path)`
- `keep` (function) [`tools/idl_lengths.py:28`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/idl_lengths.py#L28) `def keep(key)`
- `main` (function) [`tools/idl_lengths.py:37`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/idl_lengths.py#L37) `def main()`

## tools/idl_parents.py
- `main` (function) [`tools/idl_parents.py:32`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/idl_parents.py#L32) `def main()`

## tools/mutate.py
- `line_sites` (function) [`tools/mutate.py:41`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/mutate.py#L41) `def line_sites(text)`
- `mutate_line` (function) [`tools/mutate.py:75`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/mutate.py#L75) `def mutate_line(line, op)`
- `find_modules` (function) [`tools/mutate.py:107`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/mutate.py#L107) `def find_modules(root)`
- `run_make` (function) [`tools/mutate.py:116`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/mutate.py#L116) `def run_make(root, target)`
- `run_bin` (function) [`tools/mutate.py:125`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/mutate.py#L125) `def run_bin(path)`
- `main` (function) [`tools/mutate.py:137`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/mutate.py#L137) `def main(argv)`

## tools/pngdiff.c
- `pd_reader_close` (function) [`tools/pngdiff.c:79`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L79) `static void pd_reader_close(pd_reader *r)`
- `pd_reader_open` (function) [`tools/pngdiff.c:88`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L88) `static int pd_reader_open(pd_reader *r, const char *path)` -- Opens `path` and normalises whatever colour type it carries into 8-bit RGB, so * the two passes below can assume...
- `png_set_background` (function) [`tools/pngdiff.c:116`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L116) `png_set_background(r->png, &(png_color_16)` -- Compose against white rather than dropping alpha: a transparent region of a screenshot is what the viewer would see...
- `pd_lum` (function) [`tools/pngdiff.c:141`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L141) `static double pd_lum(const png_byte *p)`
- `pd_background` (function) [`tools/pngdiff.c:147`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L147) `static int pd_background(const char *path, double *out_bg)` -- Pass 1: the modal luminance IS the page background.
- `pd_profile_of` (function) [`tools/pngdiff.c:175`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L175) `static int pd_profile_of(const char *path, pd_profile *out)` -- int b = (int)(pd_lum(&r.row[(size_t)x * 3u]) + 0.5); if (b < 0) b = 0; if (b > 255) b = 255; hist[b]++; } } int best...
- `pd_mae` (function) [`tools/pngdiff.c:227`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L227) `static double pd_mae(const double *a, const double *b, size_t n)`
- `main` (function) [`tools/pngdiff.c:233`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngdiff.c#L233) `int main(int argc, char **argv)`

## tools/pngprof.py
- `load_rows` (function) [`tools/pngprof.py:41`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngprof.py#L41) `def load_rows(path)`
- `lum` (function) [`tools/pngprof.py:95`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngprof.py#L95) `def lum(p)`
- `render_glyph` (function) [`tools/pngprof.py:99`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngprof.py#L99) `def render_glyph(v)`
- `main` (function) [`tools/pngprof.py:109`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/pngprof.py#L109) `def main(argv)`

## tools/prune.py
- `main` (function) [`tools/prune.py:21`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/prune.py#L21) `def main()`

## tools/snapshot.py
- `fetch` (function) [`tools/snapshot.py:18`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot.py#L18) `def fetch(url)`
- `expand_imports` (function) [`tools/snapshot.py:32`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot.py#L32) `def expand_imports(css, base, depth)` -- Replace each @import with the imported text (wrapped in @media when the import carries a media condition), resolved...
- `repl` (function) [`tools/snapshot.py:35`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot.py#L35) `def repl(m)`
- `inline_css` (function) [`tools/snapshot.py:49`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot.py#L49) `def inline_css(html, base)`
- `repl` (function) [`tools/snapshot.py:50`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot.py#L50) `def repl(m)`
- `main` (function) [`tools/snapshot.py:74`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot.py#L74) `def main()`

## tools/snapshot_age.py
- `main` (function) [`tools/snapshot_age.py:16`](https://github.com/grisuno/FreeDom/blob/47a4a31da1919135166a543b56f9a39d11d8c46d/tools/snapshot_age.py#L16) `def main()`

