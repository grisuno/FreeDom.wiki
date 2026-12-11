# API (page 13 of 17)
Previous: [API_p12.md](Agent-API_p12)

## src/js_dom_internal.h
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/dom.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_dom.h)
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom.c), [`src/js_embed.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c), [`src/js_events.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c), [`src/js_fetch.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c)
- `jd_opaque_get` (function) [`src/js_dom_internal.h:11`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_internal.h#L11) `jd_opaque *jd_opaque_get(JSContext *ctx);`
- `jd_idx` (function) [`src/js_dom_internal.h:12`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_internal.h#L12) `dom_index *jd_idx(JSContext *ctx);`
- `jd_handle` (function) [`src/js_dom_internal.h:14`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_internal.h#L14) `int jd_handle(JSContext *ctx, JSValueConst v, dom_node_id *out);` -- Private to the js_dom family (js_dom.c, js_fetch.c, js_events.c, js_embed.c): * the context accessors every native...

## src/js_embed.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `try_create_iframe_from_script` (function) [`src/js_embed.c:87`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c#L87) `static int try_create_iframe_from_script(dom_index *idx,
                                        ...` -- Scans an inline script body for `video[N]` or `video_data` assignment and extracts the first usable iframe src.
- `jd_video_from_scripts` (function) [`src/js_embed.c:204`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c#L204) `size_t jd_video_from_scripts(dom_index *idx, const char *const *script_texts,
                   ...`
- `jd_inject_video_shim` (function) [`src/js_embed.c:243`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c#L243) `jd_status jd_inject_video_shim(js_context *ctx)`
- `scan_video_url` (function) [`src/js_embed.c:257`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c#L257) `static int scan_video_url(const char *body, size_t blen,
                           char *out, si...` -- Scans a body buffer for `.m3u8` (HLS) or `.mp4` (progressive) video URLs.
- `jd_process_iframes` (function) [`src/js_embed.c:295`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c#L295) `void jd_process_iframes(js_context *ctx, dom_index *idx,
                        jd_fetch_fn fn, ...`

## src/js_env.c
Depends on: [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/anti_fp.h), [`include/js_env.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_env.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_sandbox.h), [`include/sha2.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/sha2.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `primitives` (function) [`src/js_env.c:6`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L6) `* the pure anti_fp primitives (one audited source of normalized constants);`
- `wall_clock_ms` (function) [`src/js_env.c:37`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L37) `static uint64_t wall_clock_ms(void)`
- `monotonic_ms` (function) [`src/js_env.c:43`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L43) `static double monotonic_ms(void)`
- `m_date_now` (function) [`src/js_env.c:51`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L51) `static JSValue m_date_now(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_perf_now` (function) [`src/js_env.c:59`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L59) `static JSValue m_perf_now(JSContext *ctx, JSValueConst this_val,
                          int ar...` -- performance.now: coarsened elapsed since the origin bound at install time, so * it never leaks the host uptime.
- `m_date_now_exact` (function) [`src/js_env.c:73`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L73) `static JSValue m_date_now_exact(JSContext *ctx, JSValueConst this_val,
                          ...` -- Trusted-host clocks (owner decision 2026-10-26): 1 ms like a stock Firefox, no coarse grid, and *...
- `m_perf_now_exact` (function) [`src/js_env.c:79`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L79) `static JSValue m_perf_now_exact(JSContext *ctx, JSValueConst this_val,
                          ...`
- `m_empty_array` (function) [`src/js_env.c:99`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L99) `static JSValue m_empty_array(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_get_random_values` (function) [`src/js_env.c:117`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L117) `static JSValue m_get_random_values(JSContext *ctx, JSValueConst this_val,
                       ...`
- `m_random_uuid` (function) [`src/js_env.c:147`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L147) `static JSValue m_random_uuid(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_subtle_null` (function) [`src/js_env.c:164`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L164) `static JSValue m_subtle_null(JSContext *ctx, JSValueConst this_val,
                             ...`
- `reject_named` (function) [`src/js_env.c:173`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L173) `static JSValue reject_named(JSContext *ctx, const char *name, const char *msg)` -- Rejected promise carrying an Error of the given name (WebCrypto reports through DOMException * names; the engine has...
- `m_subtle_digest` (function) [`src/js_env.c:190`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L190) `static JSValue m_subtle_digest(JSContext *ctx, JSValueConst this_val,
                           ...` -- crypto.subtle.digest(algorithm, data): a Promise of the ArrayBuffer digest.
- `def_val` (function) [`src/js_env.c:243`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L243) `static int def_val(JSContext *ctx, JSValueConst obj, const char *name, JSValue v)` -- Always takes ownership of v: JS_DefinePropertyValueStr consumes it (freeing it even when the define fails).
- `def_str` (function) [`src/js_env.c:249`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L249) `static int def_str(JSContext *ctx, JSValueConst obj, const char *name, const char *s)`
- `def_int` (function) [`src/js_env.c:253`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L253) `static int def_int(JSContext *ctx, JSValueConst obj, const char *name, int32_t n)`
- `def_fn` (function) [`src/js_env.c:257`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L257) `static int def_fn(JSContext *ctx, JSValueConst obj, const char *name,
                  JSCFuncti...`
- `build_languages` (function) [`src/js_env.c:264`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L264) `static JSValue build_languages(JSContext *ctx, const char *langs)` -- navigator.languages: a sealed array built by splitting fp_accept_language() * (e.g. "en-US,en") on commas.
- `m_captured` (function) [`src/js_env.c:299`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L299) `static JSValue m_captured(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv,
  ...` -- An object with a prototype of its own. jn_seal turns that private prototype into the interface prototype...
- `promote_to_getters` (function) [`src/js_env.c:307`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L307) `static int promote_to_getters(JSContext *ctx, JSValueConst vals, JSValueConst proto)` -- Moves every own property of `vals` onto `proto` as an enumerable, configurable getter * named "get <key>" with no...
- `build_navigator` (function) [`src/js_env.c:332`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L332) `static int build_navigator(JSContext *ctx, JSValueConst global, const char *ua_override,
        ...`
- `build_screen` (function) [`src/js_env.c:425`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L425) `static int build_screen(JSContext *ctx, JSValueConst global, int w, int h)`
- `build_crypto` (function) [`src/js_env.c:469`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L469) `static int build_crypto(JSContext *ctx, JSValueConst global)`
- `build_perf_timing` (function) [`src/js_env.c:497`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L497) `static int build_perf_timing(JSContext *ctx, JSValueConst perf)`
- `build_perf_navigation` (function) [`src/js_env.c:511`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L511) `static int build_perf_navigation(JSContext *ctx, JSValueConst perf)`
- `build_performance` (function) [`src/js_env.c:523`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L523) `static int build_performance(JSContext *ctx, JSValueConst global, int exact)`
- `override_date_now` (function) [`src/js_env.c:555`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L555) `static int override_date_now(JSContext *ctx, JSValueConst global, int exact)` -- Replaces the built-in Date.now with the coarsened version, non-writable and * non-configurable so a script cannot...
- `make_readback` (function) [`src/js_env.c:599`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L599) `static JSValue make_readback(JSContext *ctx, uint64_t key)`
- `build_readback_obj` (function) [`src/js_env.c:607`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L607) `static int build_readback_obj(JSContext *ctx, JSValueConst global,
                              ...`
- `je_install` (function) [`src/js_env.c:620`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L620) `je_status je_install(js_context *ctx, int screen_w, int screen_h)`
- `je_install_identity` (function) [`src/js_env.c:624`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L624) `je_status je_install_identity(js_context *ctx, int screen_w, int screen_h,
                      ...`
- `je_install_identity_trusted` (function) [`src/js_env.c:629`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L629) `je_status je_install_identity_trusted(js_context *ctx, int screen_w, int screen_h,
              ...`
- `je_install_canvas` (function) [`src/js_env.c:650`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c#L650) `je_status je_install_canvas(js_context *ctx, uint64_t readback_key)`

## src/js_events.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `jd_click_state_new` (function) [`src/js_events.c:30`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L30) `jd_click_state *jd_click_state_new(void)`
- `jd_click_state_free` (function) [`src/js_events.c:35`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L35) `void jd_click_state_free(jd_click_state *s)`
- `jd_install_events` (function) [`src/js_events.c:39`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L39) `jd_status jd_install_events(js_context *ctx, jd_click_state *state)`
- `jd_eval_default_action` (function) [`src/js_events.c:53`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L53) `static int jd_eval_default_action(JSContext *jsctx, const char *src, size_t n,
                  ...` -- Runs one engine event-dispatch expression and maps its result to the C contract: 1 = default action proceeds, 0 = a...
- `jd_fire_click` (function) [`src/js_events.c:67`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L67) `int jd_fire_click(js_context *ctx, dom_node_id node_id)`
- `jd_fire_click_at` (function) [`src/js_events.c:71`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L71) `int jd_fire_click_at(js_context *ctx, dom_node_id node_id, int client_x, int client_y)`
- `jd_fire_submit_from` (function) [`src/js_events.c:85`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L85) `int jd_fire_submit_from(js_context *ctx, dom_node_id form_node_id, dom_node_id from)` -- Fires the submit event for form_node_id.
- `jd_fire_submit` (function) [`src/js_events.c:97`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L97) `int jd_fire_submit(js_context *ctx, dom_node_id form_node_id)`
- `jd_escape_js_str` (function) [`src/js_events.c:110`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L110) `static size_t jd_escape_js_str(const char *src, char *dst, size_t dstsz)` -- Escapes a string for safe interpolation into JS double-quoted string literal: replaces backslash with \\ and...
- `jd_fire_event` (function) [`src/js_events.c:167`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L167) `int jd_fire_event(js_context *ctx, dom_node_id node_id,
                  const char *event_type,...`
- `jd_fire_mouse_event` (function) [`src/js_events.c:216`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c#L216) `int jd_fire_mouse_event(js_context *ctx, dom_node_id node_id,
                        const char ...`

## src/js_fetch.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `jd_pack_ptr` (function) [`src/js_fetch.c:29`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L29) `static void jd_pack_ptr(JSContext *ctx, JSValue *out2, const void *p)` -- Carry the host fetch fn + its ctx as a function's closure data, each split into 32-bit halves (no assumption about...
- `jd_unpack_ptr` (function) [`src/js_fetch.c:34`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L34) `static void *jd_unpack_ptr(JSContext *ctx, JSValueConst lo, JSValueConst hi)`
- `jd_reply_object` (function) [`src/js_fetch.c:44`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L44) `static JSValue jd_reply_object(JSContext *ctx, int rc, int status, const char *rbody,
           ...` -- The object the shim sees for one reply (shared by the synchronous host call and the deferred * delivery).
- `jd_body_arg` (function) [`src/js_fetch.c:71`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L71) `static const char *jd_body_arg(JSContext *ctx, JSValueConst v, size_t *len, const char **owned)` -- A request body: a Uint8Array crosses as its bytes (borrowed: valid while argv lives and no script * runs), anything...
- `m_host_fetch` (function) [`src/js_fetch.c:83`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L83) `static JSValue m_host_fetch(JSContext *ctx, JSValueConst this_val,
                            in...` -- __hostFetch(method, url, body) -> { status, body, contentType }.
- `m_host_fetch_async` (function) [`src/js_fetch.c:114`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L114) `static JSValue m_host_fetch_async(JSContext *ctx, JSValueConst this_val,
                        ...` -- __hostFetchAsync(method, url, body, headers) -> bool: queues the request with the host and * returns at once; the...
- `send` (function) [`src/js_fetch.c:137`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L137) `* callbacks fire right after send();`
- `task` (function) [`src/js_fetch.c:342`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L342) `* current task (the page never waits on it);`
- `jd_install_xhr` (function) [`src/js_fetch.c:366`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L366) `jd_status jd_install_xhr(js_context *ctx, jd_fetch_fn fn, void *fetch_ctx)`
- `jd_net_deliver` (function) [`src/js_fetch.c:370`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L370) `jd_status jd_net_deliver(js_context *ctx, int pos, int rc, int status, const char *body, size_t l...`
- `jd_install_xhr_ex` (function) [`src/js_fetch.c:393`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c#L393) `jd_status jd_install_xhr_ex(js_context *ctx, jd_fetch_fn fn, void *fetch_ctx,
                   ...`

## src/js_geom.c
Depends on: [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_geom.h)
- `jg_init` (function) [`src/js_geom.c:17`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L17) `void jg_init(jg_table *t)`
- `jg_free` (function) [`src/js_geom.c:21`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L21) `void jg_free(jg_table *t)`
- `clamp_coord` (function) [`src/js_geom.c:27`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L27) `static int32_t clamp_coord(double v, double lo)`
- `grow` (function) [`src/js_geom.c:33`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L33) `static int grow(jg_table *t)`
- `push` (function) [`src/js_geom.c:45`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L45) `static int push(jg_table *t, dom_node_id node, int32_t x, int32_t y, int32_t w, int32_t h)`
- `jg_add` (function) [`src/js_geom.c:52`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L52) `int jg_add(jg_table *t, dom_node_id node, double x, double y, double w, double h)`
- `unite` (function) [`src/js_geom.c:63`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L63) `static int unite(jg_rect *a, const jg_rect *b)` -- Bounding box of a and b into a; returns 1 if a changed.
- `cmp_node` (function) [`src/js_geom.c:78`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L78) `static int cmp_node(const void *pa, const void *pb)`
- `jg_finish` (function) [`src/js_geom.c:83`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L83) `int jg_finish(jg_table *t)`
- `jg_find` (function) [`src/js_geom.c:96`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L96) `const jg_rect *jg_find(const jg_table *t, dom_node_id node)`
- `slot_of` (function) [`src/js_geom.c:102`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L102) `static uint32_t slot_of(dom_node_id n)`
- `index_of` (function) [`src/js_geom.c:109`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L109) `static size_t index_of(jg_table *t, uint32_t *slots, dom_node_id node, const jg_rect *seed,
     ...` -- Index of node in t->r via the local hash, inserting an empty-at-rect entry * (a copy of seed) when absent.
- `jg_aggregate` (function) [`src/js_geom.c:124`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L124) `int jg_aggregate(jg_table *t, dom_node_id (*parent)(void *ctx, dom_node_id node), void *ctx)`
- `jg_wire_len` (function) [`src/js_geom.c:163`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L163) `size_t jg_wire_len(const jg_table *t)`
- `jg_encode` (function) [`src/js_geom.c:167`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L167) `int jg_encode(const jg_table *t, int32_t *out, size_t cap)`
- `in_range` (function) [`src/js_geom.c:182`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L182) `static int in_range(int32_t v, int32_t lo)`
- `jg_decode` (function) [`src/js_geom.c:186`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L186) `int jg_decode(const int32_t *in, size_t n, jg_table *out)`
- `fnv` (function) [`src/js_geom.c:212`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L212) `static uint64_t fnv(uint64_t h, int32_t v)`
- `jg_hash` (function) [`src/js_geom.c:221`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_geom.c#L221) `uint64_t jg_hash(const jg_table *t)`

## src/js_intl.c
Depends on: [`include/js_intl.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_intl.h)
- `ji_install` (function) [`src/js_intl.c:423`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_intl.c#L423) `int ji_install(js_context *ctx)`

## src/js_location.c
Depends on: [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_dom.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/url.h), [`src/js_location_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `jd_lp_set` (function) [`src/js_location.c:25`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L25) `static void jd_lp_set(JSContext *ctx, JSValue obj, const char *name,
                      const ...` -- Defines a string property on the __locParts data object from a (ptr,len) span. * The span is copied into an engine...
- `jl_m_hist_target` (function) [`src/js_location.c:36`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L36) `JSValue jl_m_hist_target(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom.histTarget(base, ref): the same-origin target of history.pushState/replaceState (url_history_target) as a...
- `jd_set_location` (function) [`src/js_location.c:165`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L165) `jd_status jd_set_location(js_context *ctx, const char *href, const url_parts *parts)`
- `jd_take_nav_request` (function) [`src/js_location.c:199`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L199) `int jd_take_nav_request(js_context *ctx, char *buf, size_t bufsz, int *replace)`
- `numbers` (function) [`src/js_location.c:238`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L238) `* numbers (never as source);`
- `jd_take_scroll` (function) [`src/js_location.c:242`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L242) `int jd_take_scroll(js_context *ctx, double out[JD_SCROLL_N])`
- `jd_take_history` (function) [`src/js_location.c:277`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L277) `char *jd_take_history(js_context *ctx, int *go)`
- `jd_frag_push` (function) [`src/js_location.c:308`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L308) `int jd_frag_push(js_context *ctx, const char *url, int replace)`
- `jd_pop_state` (function) [`src/js_location.c:332`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c#L332) `int jd_pop_state(js_context *ctx, int index)`

## src/js_location_internal.h
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom.c), [`src/js_location.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c)
- `header` (function) [`src/js_location_internal.h:6`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location_internal.h#L6) `* stay out of every public header (include/ never sees quickjs.h). */ #include "quickjs.h" JSValue...`

## src/js_media.c
Depends on: [`include/js_media.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_media.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_sandbox.h), [`include/media_probe.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/media_probe.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `n_probe` (function) [`src/js_media.c:19`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_media.c#L19) `static JSValue n_probe(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- window's media pipeline's business (the worker never decodes).
- `n_frames` (function) [`src/js_media.c:41`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_media.c#L41) `static JSValue n_frames(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv,
    ...` -- The hook rides as the native function's own data (never reachable from page script): a custom * class would need a...
- `jm_install` (function) [`src/js_media.c:141`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_media.c#L141) `jd_status jm_install(js_context *ctx, jm_frames_fn frames, void *frames_ctx)`

## src/js_native.c
Depends on: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/css.h), [`include/js_native.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_native.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `jn_class_id` (function) [`src/js_native.c:15`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native.c#L15) `JSClassID jn_class_id(JSRuntime *rt, JSClassID *id)`
- `jn_host_eval` (function) [`src/js_native.c:25`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native.c#L25) `JSValue jn_host_eval(JSContext *c, const char *src, size_t len, const char *name)`
- `jn_css_ok` (function) [`src/js_native.c:35`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native.c#L35) `static JSValue jn_css_ok(JSContext *c, JSValueConst this_val, int argc, JSValueConst *argv)` -- __cssOk(decl): 1 when the cascade keeps `decl` ("prop: value") whole.
- `jn_seal` (function) [`src/js_native.c:183`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native.c#L183) `int jn_seal(js_context *ctx)`

## src/js_native_internal.h
Imported by: [`src/js_canvas.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_canvas.c), [`src/js_custom_elements.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_custom_elements.c), [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom.c), [`src/js_dom_ext.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_dom_ext.c), [`src/js_embed.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_embed.c), [`src/js_env.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_env.c), [`src/js_events.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_events.c), [`src/js_fetch.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_fetch.c), [`src/js_location.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_location.c), [`src/js_media.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_media.c), [`src/js_native.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native.c), [`src/js_trusted.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c), [`src/js_wasm.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c), [`src/js_webgl.c`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c)
- `js_host_slot` (function) [`src/js_native_internal.h:21`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h#L21) `JSValue *js_host_slot(struct js_context *ctx);`

## src/js_policy.c
Depends on: [`include/js_policy.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_policy.h)
- `eq_ci` (function) [`src/js_policy.c:12`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_policy.c#L12) `static int eq_ci(const char *a, const char *b)` -- js_policy — implementation: pure per-host JavaScript policy decision.
- `jsp_enabled` (function) [`src/js_policy.c:22`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_policy.c#L22) `bool jsp_enabled(jsp_mode mode, int host_allowlisted)`
- `jsp_trusted` (function) [`src/js_policy.c:31`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_policy.c#L31) `bool jsp_trusted(bool js_enabled, int host_allowlisted)`
- `jsp_present_trusted` (function) [`src/js_policy.c:35`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_policy.c#L35) `bool jsp_present_trusted(int host_allowlisted)`
- `jsp_mode_from_str` (function) [`src/js_policy.c:39`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_policy.c#L39) `jsp_mode jsp_mode_from_str(const char *s)`
- `jsp_mode_str` (function) [`src/js_policy.c:51`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_policy.c#L51) `const char *jsp_mode_str(jsp_mode mode)`

## src/js_sandbox.c
Depends on: [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_sandbox.h)
- `js_host_slot` (function) [`src/js_sandbox.c:78`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L78) `JSValue *js_host_slot(struct js_context *ctx)` -- int                  prof_on; struct timespec      prof_last; unsigned             prof_total; size_t...
- `rej_remove` (function) [`src/js_sandbox.c:84`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L84) `static void rej_remove(js_context *c, size_t i)`
- `js_rejection_cb` (function) [`src/js_sandbox.c:92`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L92) `static void js_rejection_cb(JSContext *jc, JSValueConst promise, JSValueConst reason,
           ...`
- `rej_report` (function) [`src/js_sandbox.c:111`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L111) `static void rej_report(js_context *c)` -- Hands each still-unhandled rejection to the page, oldest first.
- `jm_malloc` (function) [`src/js_sandbox.c:136`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L136) `static void *jm_malloc(void *opaque, size_t size)`
- `jm_calloc` (function) [`src/js_sandbox.c:144`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L144) `static void *jm_calloc(void *opaque, size_t count, size_t size)`
- `jm_free` (function) [`src/js_sandbox.c:154`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L154) `static void jm_free(void *opaque, void *ptr)`
- `jm_realloc` (function) [`src/js_sandbox.c:160`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L160) `static void *jm_realloc(void *opaque, void *ptr, size_t size)`
- `jm_usable_size` (function) [`src/js_sandbox.c:170`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L170) `static size_t jm_usable_size(const void *ptr)`
- `host_dup` (function) [`src/js_sandbox.c:180`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L180) `static char *host_dup(const char *src, size_t len)`
- `timespec_reached` (function) [`src/js_sandbox.c:189`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L189) `static int timespec_reached(const struct timespec *now, const struct timespec *deadline)`
- `timespec_diff_ms` (function) [`src/js_sandbox.c:194`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L194) `static long timespec_diff_ms(const struct timespec *a, const struct timespec *b)`
- `profile_sample` (function) [`src/js_sandbox.c:199`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L199) `static void profile_sample(js_context *c, unsigned weight_ms)` -- out[len] = '\0'; return out; } static int timespec_reached(const struct timespec *now, const struct timespec...
- `js_profile_enable` (function) [`src/js_sandbox.c:231`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L231) `void js_profile_enable(js_context *ctx)`
- `js_profile_report` (function) [`src/js_sandbox.c:237`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L237) `size_t js_profile_report(js_context *ctx, char *out, size_t cap, size_t top_n)`
- `throw_key` (function) [`src/js_sandbox.c:260`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L260) `static void throw_key(JSContext *ctx, JSValueConst obj, char *key, size_t cap)` -- if (!used[i] && (best == ctx->prof_n || ctx->prof[i].hits > ctx->prof[best].hits)) best = i; if (best ==...
- `throw_hook_cb` (function) [`src/js_sandbox.c:317`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L317) `static void throw_hook_cb(JSContext *ctx, JSValueConst obj, void *opaque)`
- `js_throws_enable` (function) [`src/js_sandbox.c:337`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L337) `void js_throws_enable(js_context *ctx)`
- `js_throws_report` (function) [`src/js_sandbox.c:343`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L343) `size_t js_throws_report(js_context *ctx, char *out, size_t cap, size_t top_n)`
- `m_fb_report` (function) [`src/js_sandbox.c:365`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L365) `static JSValue m_fb_report(JSContext *jsctx, JSValueConst this_val, int argc, JSValueConst *argv,...` -- for (size_t i = 0; i < ctx->thr_n; i++) if (!used[i] && (best == ctx->thr_n || ctx->thr[i].hits >...
- `js_devtools_enable` (function) [`src/js_sandbox.c:381`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L381) `void js_devtools_enable(js_context *ctx)`
- `js_devtools_expose` (function) [`src/js_sandbox.c:387`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L387) `js_status js_devtools_expose(js_context *ctx)`
- `js_interrupt_cb` (function) [`src/js_sandbox.c:403`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L403) `static int js_interrupt_cb(JSRuntime *rt, void *opaque)` -- uint64_t u = (uint64_t)(uintptr_t)ctx; static const char *const names[2] = { "__fbProfile", "__fbThrows" }; JSValue...
- `is_ascii_digit` (function) [`src/js_sandbox.c:427`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L427) `static int is_ascii_digit(char c)`
- `js_loc_from_stack` (function) [`src/js_sandbox.c:429`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L429) `int js_loc_from_stack(const char *stack, char *file_out, size_t file_cap,
                      i...`
- `undefined` (function) [`src/js_sandbox.c:527`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L527) `* yields undefined (or a getter throws), in which case we leave it unknown. */ JSValue st = JS_GetPropertyStr(ctx...`
- `js_stack_limit_for` (function) [`src/js_sandbox.c:554`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L554) `size_t js_stack_limit_for(size_t soft_stack)`
- `process_soft_stack` (function) [`src/js_sandbox.c:565`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L565) `static size_t process_soft_stack(void)`
- `js_prime_stack_limit` (function) [`src/js_sandbox.c:575`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L575) `void js_prime_stack_limit(void)`
- `js_limits_default` (function) [`src/js_sandbox.c:577`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L577) `js_limits js_limits_default(void)`
- `limits_resolve` (function) [`src/js_sandbox.c:586`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L586) `static js_limits limits_resolve(const js_limits *lim)`
- `js_validate_source` (function) [`src/js_sandbox.c:595`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L595) `js_status js_validate_source(const char *src, size_t len, const js_limits *lim)`
- `js_host_hide` (function) [`src/js_sandbox.c:608`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L608) `static JSValue js_host_hide(JSContext *c, JSValueConst this_val, int argc, JSValueConst *argv)` -- __hostHide(obj[, prefix]): the host marks one of its own objects (a node wrapper, the window) so its internal keys...
- `install_host_hide` (function) [`src/js_sandbox.c:619`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L619) `static int install_host_hide(JSContext *c)`
- `js_context_new` (function) [`src/js_sandbox.c:629`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L629) `js_status js_context_new(const js_limits *lim, js_context **out)`
- `js_set_memory_limit` (function) [`src/js_sandbox.c:677`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L677) `js_status js_set_memory_limit(js_context *ctx, size_t bytes)`
- `js_context_free` (function) [`src/js_sandbox.c:684`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L684) `void js_context_free(js_context *ctx)`
- `deadline_in` (function) [`src/js_sandbox.c:697`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L697) `static struct timespec deadline_in(uint64_t ms)`
- `arm_deadline` (function) [`src/js_sandbox.c:709`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L709) `static void arm_deadline(js_context *ctx, uint64_t budget_ms)`
- `js_task_begin` (function) [`src/js_sandbox.c:715`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L715) `void js_task_begin(js_context *ctx)`
- `disarm_deadline` (function) [`src/js_sandbox.c:724`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L724) `static void disarm_deadline(js_context *ctx)` -- ctx->deadline = deadline_in(budget_ms); ctx->interrupted = 0; ctx->has_deadline = 1; } void js_task_begin(js_context...
- `js_set_time_budget` (function) [`src/js_sandbox.c:733`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L733) `void js_set_time_budget(js_context *ctx, uint64_t budget_ms)`
- `js_eval` (function) [`src/js_sandbox.c:738`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L738) `js_status js_eval(js_context *ctx, const char *src, size_t len, js_result *res)`
- `js_eval_named` (function) [`src/js_sandbox.c:742`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L742) `js_status js_eval_named(js_context *ctx, const char *src, size_t len,
                        con...`
- `js_eval_named_at` (function) [`src/js_sandbox.c:747`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L747) `js_status js_eval_named_at(js_context *ctx, const char *src, size_t len,
                        ...`
- `js_pump_jobs` (function) [`src/js_sandbox.c:832`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L832) `int js_pump_jobs(js_context *ctx, int max_jobs)`
- `js_eval_once` (function) [`src/js_sandbox.c:851`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L851) `js_status js_eval_once(const char *src, size_t len, const js_limits *lim, js_result *res)`
- `js_result_free` (function) [`src/js_sandbox.c:864`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L864) `void js_result_free(js_result *res)`
- `js_set_current_script` (function) [`src/js_sandbox.c:892`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L892) `void js_set_current_script(js_context *ctx, const char *src, const char *type)`
- `js_context_raw` (function) [`src/js_sandbox.c:928`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L928) `void *js_context_raw(js_context *ctx)`
- `mod_set_meta` (function) [`src/js_sandbox.c:960`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L960) `static void mod_set_meta(JSContext *jc, JSValueConst compiled, const char *url)` -- size_t cap = nlen + JS_MODULE_URL_MAX; char *out = (char *)calloc(cap, 1); if (out == NULL) {...
- `mod_loader` (function) [`src/js_sandbox.c:969`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L969) `static JSModuleDef *mod_loader(JSContext *jc, const char *name, void *opaque)` -- free(out); return r; } /* Sets import.meta.url of a compiled module to its absolute URL. static void...
- `mod_normalize` (function) [`src/js_sandbox.c:1005`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1005) `static char *mod_normalize(JSContext *jc, const char *base, const char *name, void *opaque);`
- `js_set_module_host` (function) [`src/js_sandbox.c:1008`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1008) `void js_set_module_host(js_context *ctx, js_module_resolve_fn resolve,
                        js...`
- `mod_fail` (function) [`src/js_sandbox.c:1023`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1023) `static js_status mod_fail(js_context *ctx, js_result *res, JSValue reason, int use_reason,
      ...` -- Fills res from the pending exception (or the given rejection value, which is * thrown first so the one capture path...
- `js_eval_module` (function) [`src/js_sandbox.c:1038`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1038) `js_status js_eval_module(js_context *ctx, const char *src, size_t len, const char *name,
        ...`
- `realm_of` (function) [`src/js_sandbox.c:1105`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1105) `static JSContext *realm_of(js_context *c, JSValueConst g)` -- The owning js_context rides in each native's closure data, split into 32-bit * halves (no assumption about JS number...
- `throw_named` (function) [`src/js_sandbox.c:1118`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1118) `static JSValue throw_named(JSContext *ctx, const char *name, const char *msg)`
- `m_realm_new` (function) [`src/js_sandbox.c:1128`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1128) `static JSValue m_realm_new(JSContext *ctx, JSValueConst this_val, int argc,
                     ...`
- `m_realm_eval` (function) [`src/js_sandbox.c:1144`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1144) `static JSValue m_realm_eval(JSContext *ctx, JSValueConst this_val, int argc,
                    ...` -- __realmEval(global, code, name): a classic script in that realm.
- `m_realm_clone` (function) [`src/js_sandbox.c:1180`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1180) `static JSValue m_realm_clone(JSContext *ctx, JSValueConst this_val, int argc,
                   ...` -- __realmClone(value, global): structured copy into global's realm through the * serializer WITHOUT bytecode -- a...
- `js_install_realms` (function) [`src/js_sandbox.c:1202`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_sandbox.c#L1202) `js_status js_install_realms(js_context *ctx)`

## src/js_trusted.c
Depends on: [`include/js_trusted.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_trusted.h), [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/web_storage.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `jt_enable_open` (function) [`src/js_trusted.c:47`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L47) `jd_status jt_enable_open(js_context *ctx)`
- `jt_enable_observers` (function) [`src/js_trusted.c:127`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L127) `jd_status jt_enable_observers(js_context *ctx)`
- `jt_viewport_hint` (function) [`src/js_trusted.c:140`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L140) `jd_status jt_viewport_hint(js_context *ctx, int width)`
- `jt_geometry_changed` (function) [`src/js_trusted.c:154`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L154) `jd_status jt_geometry_changed(js_context *ctx)`
- `jt_enable_windows` (function) [`src/js_trusted.c:222`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L222) `jd_status jt_enable_windows(js_context *ctx, int has_opener)`
- `jt_take_opens` (function) [`src/js_trusted.c:246`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L246) `char *jt_take_opens(js_context *ctx)`
- `jt_enable_ws` (function) [`src/js_trusted.c:323`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L323) `jd_status jt_enable_ws(js_context *ctx)`
- `jt_ws_ops_free` (function) [`src/js_trusted.c:334`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L334) `void jt_ws_ops_free(jt_ws_op *ops, size_t n)`
- `hex_nibble` (function) [`src/js_trusted.c:339`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L339) `static int hex_nibble(char c)`
- `ws_payload` (function) [`src/js_trusted.c:346`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L346) `static char *ws_payload(int kind, const char *s, size_t n, size_t *out_len)` -- } void jt_ws_ops_free(jt_ws_op *ops, size_t n) { if (ops == NULL) return; for (size_t i = 0; i < n; ++i) {...
- `jt_take_ws` (function) [`src/js_trusted.c:370`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L370) `size_t jt_take_ws(js_context *ctx, jt_ws_op *ops, size_t cap)`
- `jt_ws_event` (function) [`src/js_trusted.c:421`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L421) `int jt_ws_event(js_context *ctx, int id, int kind, int code, const char *data, size_t len)`
- `jt_enable_frames` (function) [`src/js_trusted.c:609`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L609) `jd_status jt_enable_frames(js_context *ctx, int frame_id)`
- `jt_seed_pair` (function) [`src/js_trusted.c:657`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L657) `static void jt_seed_pair(void *vctx, const char *k, size_t kl, const char *v, size_t vl)`
- `jt_enable_storage` (function) [`src/js_trusted.c:667`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L667) `jd_status jt_enable_storage(js_context *ctx, const char *blob, size_t len)`
- `jt_take_storage` (function) [`src/js_trusted.c:687`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L687) `int jt_take_storage(js_context *ctx, char **out, size_t *len)`
- `explicitly` (function) [`src/js_trusted.c:735`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L735) `* explicitly (no window, no document). Delivery is always a timer task. */
static const char JT_W...`
- `jt_enable_worker` (function) [`src/js_trusted.c:817`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_trusted.c#L817) `jd_status jt_enable_worker(js_context *ctx)`

## src/js_wasm.c
Depends on: [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/freedom_config.h), [`include/js_wasm.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_wasm.h), [`include/wamr_glue.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/wamr_glue.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h)
- `jw_throw` (function) [`src/js_wasm.c:64`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L64) `static JSValue jw_throw(JSContext *ctx, const char *name, const char *msg)`
- `jw_ready` (function) [`src/js_wasm.c:71`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L71) `static int jw_ready(void)`
- `mod_unref` (function) [`src/js_wasm.c:82`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L82) `static void mod_unref(jw_mod *m)`
- `inst_unref` (function) [`src/js_wasm.c:88`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L88) `static void inst_unref(JSRuntime *rt, jw_inst *in)`
- `mod_finalizer` (function) [`src/js_wasm.c:132`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L132) `static void mod_finalizer(JSRuntime *rt, JSValue v)`
- `inst_finalizer` (function) [`src/js_wasm.c:137`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L137) `static void inst_finalizer(JSRuntime *rt, JSValue v)`
- `inst_mark` (function) [`src/js_wasm.c:146`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L146) `static void inst_mark(JSRuntime *rt, JSValueConst v, JS_MarkFunc *mark)`
- `bytes_of` (function) [`src/js_wasm.c:159`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L159) `static int bytes_of(JSContext *ctx, JSValueConst v, const uint8_t **p, size_t *n)`
- `to_wasm` (function) [`src/js_wasm.c:182`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L182) `static int to_wasm(JSContext *ctx, JSValueConst v, wasm_valkind_t k, wasm_val_t *out)`
- `to_js` (function) [`src/js_wasm.c:194`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L194) `static JSValue to_js(JSContext *ctx, const wasm_val_t *v)`
- `name_js` (function) [`src/js_wasm.c:205`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L205) `static JSValue name_js(JSContext *ctx, const wasm_name_t *n)` -- } } static JSValue to_js(JSContext *ctx, const wasm_val_t *v) { switch (v->kind) { case WASM_I32: return...
- `kind_name` (function) [`src/js_wasm.c:212`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L212) `static const char *kind_name(wasm_externkind_t k)`
- `export_of` (function) [`src/js_wasm.c:223`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L223) `static wasm_extern_t *export_of(const jw_inst *in, int32_t idx, wasm_externkind_t k)` -- Export idx of `in` when it is of kind k (WAMR's wasm_extern_as_* do NOT check the kind: casting a * memory to a func...
- `n_validate` (function) [`src/js_wasm.c:231`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L231) `static JSValue n_validate(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_compile` (function) [`src/js_wasm.c:243`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L243) `static JSValue n_compile(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_mod_imports` (function) [`src/js_wasm.c:266`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L266) `static JSValue n_mod_imports(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- if (m == NULL) return jw_throw(ctx, "CompileError", "invalid WebAssembly module"); jw_mod *jm = (jw_mod *)calloc(1...
- `n_mod_exports` (function) [`src/js_wasm.c:287`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L287) `static JSValue n_mod_exports(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- for (size_t i = 0; i < v.num_elems && i < FC_WASM_MAX_IMPORTS; ++i) { const wasm_importtype_t *it = v.data[i]...
- `n_call` (function) [`src/js_wasm.c:347`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L347) `static JSValue n_call(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv,
      ...` -- results->num_elems = h->nres; } JS_FreeValue(ctx, r); if (in->has_pending) { wasm_message_t msg...
- `inst_arg` (function) [`src/js_wasm.c:503`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L503) `static jw_inst *inst_arg(JSContext *ctx, int argc, JSValueConst *argv)`
- `n_mem_buffer` (function) [`src/js_wasm.c:510`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L510) `static JSValue n_mem_buffer(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- wasm_exporttype_vec_delete(&ev); JSValue pair = JS_NewArray(ctx); JS_SetPropertyUint32(ctx, pair, 0, obj)...
- `n_mem_grow` (function) [`src/js_wasm.c:525`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L525) `static JSValue n_mem_grow(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `global_arg` (function) [`src/js_wasm.c:536`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L536) `static wasm_global_t *global_arg(JSContext *ctx, jw_inst *in, int argc, JSValueConst *argv)`
- `n_global_get` (function) [`src/js_wasm.c:544`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L544) `static JSValue n_global_get(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_global_set` (function) [`src/js_wasm.c:556`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L556) `static JSValue n_global_set(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_table_len` (function) [`src/js_wasm.c:573`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L573) `static JSValue n_table_len(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `jw_install` (function) [`src/js_wasm.c:676`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_wasm.c#L676) `jd_status jw_install(js_context *ctx)`

## src/js_webgl.c
Depends on: [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/gl_wire.h), [`include/js_webgl.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/js_webgl.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_native_internal.h), [`src/js_webgl_consts.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl_consts.h)
- `jgl_finalizer` (function) [`src/js_webgl.c:26`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L26) `static void jgl_finalizer(JSRuntime *rt, JSValue val)`
- `st_of` (function) [`src/js_webgl.c:35`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L35) `static jgl_state *st_of(JSValueConst v)`
- `stream_of` (function) [`src/js_webgl.c:37`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L37) `static jgl_stream *stream_of(JSContext *ctx, jgl_state *st, JSValueConst id)`
- `n_create` (function) [`src/js_webgl.c:44`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L44) `static JSValue n_create(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- for (uint32_t i = 0; i < GLW_MAX_CONTEXTS; ++i) free(st->s[i].b); free(st); } static JSClassDef JGL_CLASS = {...
- `blob_of` (function) [`src/js_webgl.c:61`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L61) `static int blob_of(JSContext *ctx, JSValueConst v, const uint8_t **p, size_t *n, const char **tmp)` -- The bytes of a blob argument: undefined/null = none, a string = its UTF-8, an ArrayBuffer or a typed array view =...
- `n_op` (function) [`src/js_webgl.c:88`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L88) `static JSValue n_op(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- N.op(id, op, [args], blob) -> 0, or the glw_status that refused the record (nothing kept).
- `n_size` (function) [`src/js_webgl.c:130`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L130) `static JSValue n_size(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `jgl_install` (function) [`src/js_webgl.c:479`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/js_webgl.c#L479) `jd_status jgl_install(js_context *ctx, jgl_exec_fn exec, void *user)`

## src/link_nav.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/link_nav.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/url.h)
- `clean_href` (function) [`src/link_nav.c:19`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L19) `static int clean_href(const char *href, char *out, size_t outsz)` -- Removes tab/newline/CR anywhere and trims leading/trailing spaces, in place * into out.
- `ci_prefix` (function) [`src/link_nav.c:38`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L38) `static int ci_prefix(const char *s, const char *prefix)` -- if (o + 1 >= outsz) return -1; out[o++] = (char)c; } out[o] = '\0'; size_t start = 0; while (out[start] == ' ')...
- `classify_block` (function) [`src/link_nav.c:62`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L62) `static ln_block_reason classify_block(const char *ref)` -- Splits the fragment (everything after the first '#') out of ref: copies the fragment id (without '#') into frag...
- `file_dir_len` (function) [`src/link_nav.c:69`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L69) `static size_t file_dir_len(const char *base)` -- const char *f = hash + 1; size_t fl = strlen(f); if (fl + 1 <= fragsz) memcpy(frag, f, fl + 1); hash = '\0'; } /*...
- `last_seg_is_dotdot` (function) [`src/link_nav.c:79`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L79) `static int last_seg_is_dotdot(const char *body, size_t blen)` -- return LN_BLOCK_UNSUPPORTED; } /* Length of base up to and including the last '/'; 0 when base has no '/'. static...
- `append_seg` (function) [`src/link_nav.c:86`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L86) `static int append_seg(char *body, size_t bodysz, size_t *blen,
                      const char *...` -- for (size_t i = 0; base[i] != '\0'; ++i) { if (base[i] == '/') { last = i; found = 1; } } return found ? last + 1...
- `pop_seg` (function) [`src/link_nav.c:98`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L98) `static void pop_seg(char *body, size_t *blen)` -- /* Appends seg to body (with a '/' separator when non-empty).
- `resolve_file` (function) [`src/link_nav.c:149`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L149) `static int resolve_file(const char *base, const char *ref, char *out, size_t outsz)` -- Resolves a local file reference (relative or absolute path) against base into * out.
- `ln_resolve` (function) [`src/link_nav.c:172`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L172) `ln_status ln_resolve(const char *base, const char *href, ln_result *out)`
- `ln_block_reason_text` (function) [`src/link_nav.c:241`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_nav.c#L241) `const char *ln_block_reason_text(ln_block_reason reason)`

## src/link_preview.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/link_nav.h), [`include/link_preview.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/link_preview.h)
- `put_raw` (function) [`src/link_preview.c:17`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_preview.c#L17) `static void put_raw(lp_sink *s, const char *src, size_t n)`
- `put_escaped` (function) [`src/link_preview.c:22`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_preview.c#L22) `static void put_escaped(lp_sink *s, const char *src, size_t n)`
- `host_span` (function) [`src/link_preview.c:37`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_preview.c#L37) `static void host_span(const char *s, size_t n, size_t *off, size_t *len)` -- static const char hex[] = "0123456789ABCDEF"; for (size_t i = 0; i < n; ++i) { unsigned char c = (unsigned...
- `fit` (function) [`src/link_preview.c:64`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_preview.c#L64) `static void fit(const char *s, size_t n, size_t hoff, size_t hlen, lp_preview *out)` -- Copies s[0..n) into out->text, eliding the middle of the path when it does not fit * and keeping scheme + host (+...
- `frag_free_len` (function) [`src/link_preview.c:100`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_preview.c#L100) `static size_t frag_free_len(const char *base)`
- `lp_describe` (function) [`src/link_preview.c:105`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/link_preview.c#L105) `lp_status lp_describe(const char *base, const char *href, lp_preview *out)`

## src/local_store.c
Depends on: [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/local_store.h)
- `cipher_for` (function) [`src/local_store.c:69`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L69) `static const EVP_CIPHER *cipher_for(ls_aead aead)`
- `argon2id_derive` (function) [`src/local_store.c:79`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L79) `static ls_status argon2id_derive(const uint8_t *pass, size_t pass_len,
                          ...`
- `ls_derive_key` (function) [`src/local_store.c:108`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L108) `ls_status ls_derive_key(const uint8_t *passphrase, size_t pass_len,
                        const...`
- `aead_encrypt` (function) [`src/local_store.c:117`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L117) `static ls_status aead_encrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `aead_decrypt` (function) [`src/local_store.c:143`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L143) `static ls_status aead_decrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `seal_core` (function) [`src/local_store.c:171`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L171) `static ls_status seal_core(const uint8_t *key, ls_aead aead, uint8_t kdf_id,
                    ...`
- `decrypt_blob` (function) [`src/local_store.c:208`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L208) `static ls_status decrypt_blob(const uint8_t *key, const uint8_t *blob, size_t blob_len,
         ...`
- `ls_seal` (function) [`src/local_store.c:239`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L239) `ls_status ls_seal(const uint8_t key[LS_KEY_LEN], ls_aead aead,
                  const uint8_t *p...`
- `ls_open` (function) [`src/local_store.c:252`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L252) `ls_status ls_open(const uint8_t key[LS_KEY_LEN],
                  const uint8_t *blob, size_t bl...`
- `ls_seal_passphrase` (function) [`src/local_store.c:263`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L263) `ls_status ls_seal_passphrase(const uint8_t *passphrase, size_t pass_len, ls_aead aead,
          ...`
- `ls_open_passphrase` (function) [`src/local_store.c:284`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L284) `ls_status ls_open_passphrase(const uint8_t *passphrase, size_t pass_len,
                        ...`
- `ls_free` (function) [`src/local_store.c:304`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/local_store.c#L304) `void ls_free(uint8_t *buf, size_t len)`

## src/mask_cache.c
Depends on: [`include/mask_cache.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/mask_cache.h)
- `key_eq` (function) [`src/mask_cache.c:22`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L22) `static int key_eq(const mkc_key *a, const mkc_key *b)` -- mkc_key        key; unsigned char *buf; size_t         bytes; int            stride; uint64_t       tick; }...
- `drop` (function) [`src/mask_cache.c:28`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L28) `static void drop(mkc_cache *c, mkc_entry *e)`
- `find` (function) [`src/mask_cache.c:36`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L36) `static mkc_entry *find(mkc_cache *c, const mkc_key *k)`
- `oldest` (function) [`src/mask_cache.c:42`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L42) `static mkc_entry *oldest(mkc_cache *c)`
- `mkc_new` (function) [`src/mask_cache.c:49`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L49) `mkc_cache *mkc_new(size_t byte_budget, size_t max_entries)`
- `mkc_clear` (function) [`src/mask_cache.c:60`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L60) `void mkc_clear(mkc_cache *c)`
- `mkc_free` (function) [`src/mask_cache.c:65`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L65) `void mkc_free(mkc_cache *c)`
- `mkc_get` (function) [`src/mask_cache.c:72`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L72) `const unsigned char *mkc_get(mkc_cache *c, const mkc_key *k, int *stride)`
- `mkc_put` (function) [`src/mask_cache.c:81`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L81) `unsigned char *mkc_put(mkc_cache *c, const mkc_key *k, int stride)`
- `mkc_bytes` (function) [`src/mask_cache.c:111`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L111) `size_t mkc_bytes(const mkc_cache *c)`
- `mkc_count` (function) [`src/mask_cache.c:113`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/mask_cache.c#L113) `size_t mkc_count(const mkc_cache *c)`

## src/media_decoder.c
Depends on: [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/media_decoder.h), [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/os_sandbox.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/util.h)
- `send_error` (function) [`src/media_decoder.c:46`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L46) `static void send_error(int fd, const char *msg)` -- #include <stdint.h> #include <stdio.h> #include <stdlib.h> #include <string.h> #include <unistd.h> #include...
- `mem_read` (function) [`src/media_decoder.c:58`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L58) `static int mem_read(void *o, uint8_t *buf, int n)`
- `mem_seek` (function) [`src/media_decoder.c:68`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L68) `static int64_t mem_seek(void *o, int64_t off, int whence)`
- `mem_pb_free` (function) [`src/media_decoder.c:81`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L81) `static void mem_pb_free(AVIOContext *pb)` -- Frees what mem_open attached to a context (the copy and the AVIO); the context itself is the * caller's (avformat...
- `mem_close` (function) [`src/media_decoder.c:89`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L89) `static void mem_close(AVFormatContext **f)`
- `mem_open` (function) [`src/media_decoder.c:97`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L97) `static AVFormatContext *mem_open(const uint8_t *data, size_t len)` -- mem_src *m = (mem_src *)pb->opaque; if (m != NULL) { free(m->d); free(m); } av_freep(&pb->buffer)...
- `decoder_close` (function) [`src/media_decoder.c:148`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L148) `static void decoder_close(decoder_ctx *dc)` -- AVFrame         *frame;  /* decoded frame (YUV) AVFrame         *rgb;    /* converted frame (ARGB) AVFrame...
- `decoder_init` (function) [`src/media_decoder.c:166`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L166) `static int decoder_init(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Initialises the decoder from the first TS segment bytes.
- `frame_pts_us` (function) [`src/media_decoder.c:256`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L256) `static int64_t frame_pts_us(const AVFrame *f, AVRational tb, int64_t fallback)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `av_rescale_q` (function) [`src/media_decoder.c:258`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L258) `return av_rescale_q(f->pts, tb, (AVRational)`
- `send_video_frame` (function) [`src/media_decoder.c:263`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L263) `static void send_video_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->frame (YUV) to BGRA and sends it as MD_FRAME with * the given PTS in microseconds.
- `send_audio_frame` (function) [`src/media_decoder.c:283`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L283) `static void send_audio_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->audio_frame to interleaved S16LE PCM and sends it as MD_AUDIO_FRAME with the given PTS in...
- `decode_segment` (function) [`src/media_decoder.c:317`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L317) `static int decode_segment(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Decodes one segment of TS data and sends frames.
- `dropped` (function) [`src/media_decoder.c:396`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L396) `* the codec in permanent EOF state: every segment after the first decoded * one was silently dropped ("plays a...`
- `decoder_confine` (function) [`src/media_decoder.c:413`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L413) `static int decoder_confine(void)`
- `media_decoder_run` (function) [`src/media_decoder.c:425`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L425) `void media_decoder_run(int out_fd, int cmd_fd)`
- `media_decoder_spawn` (function) [`src/media_decoder.c:496`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L496) `int media_decoder_spawn(pid_t *pid, int *out_fd, int *cmd_fd)`
- `fd` (function) [`src/media_decoder.c:516`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_decoder.c#L516) `* prevent the Wayland display fd (inherited from the parent) from * surviving the exec. An inherited Wayland fd...`

## src/media_frames.c
Depends on: [`include/media_frames.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/media_frames.h)
- `mf_init` (function) [`src/media_frames.c:10`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L10) `void mf_init(mf_set *s)`
- `mf_free` (function) [`src/media_frames.c:14`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L14) `void mf_free(mf_set *s)`
- `frame_bytes` (function) [`src/media_frames.c:20`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L20) `static size_t frame_bytes(uint32_t w, uint32_t h)`
- `mf_admit` (function) [`src/media_frames.c:22`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L22) `int mf_admit(const mf_set *s, int64_t pts_us, uint32_t w, uint32_t h)`
- `mf_push` (function) [`src/media_frames.c:32`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L32) `int mf_push(mf_set *s, int64_t pts_us, uint32_t w, uint32_t h, uint8_t *argb)`
- `mf_at` (function) [`src/media_frames.c:40`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L40) `int mf_at(const mf_set *s, int64_t t_us)`
- `mf_write` (function) [`src/media_frames.c:48`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L48) `int mf_write(mf_io_fn wr, void *ctx, const mf_set *s)`
- `mf_read` (function) [`src/media_frames.c:63`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames.c#L63) `int mf_read(mf_io_fn rd, void *ctx, mf_set *out)`

## src/media_frames_run.c
Depends on: [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/media_decoder.h), [`include/media_frames.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/media_frames.h)
- `now_ms` (function) [`src/media_frames_run.c:20`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames_run.c#L20) `static int64_t now_ms(void)`
- `rd_until` (function) [`src/media_frames_run.c:27`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames_run.c#L27) `static int rd_until(int fd, void *dst, size_t n, int64_t deadline)` -- #include <string.h> #include <sys/wait.h> #include <time.h> #include <unistd.h> #include "media_decoder.h" static...
- `wr_all` (function) [`src/media_frames_run.c:48`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames_run.c#L48) `static int wr_all(int fd, const void *src, size_t n)`
- `collect` (function) [`src/media_frames_run.c:60`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames_run.c#L60) `static void collect(int fd, mf_set *out, int64_t deadline)` -- } static int wr_all(int fd, const void *src, size_t n) { const uint8_t *p = (const uint8_t *)src; while (n > 0) {...
- `mf_decode_media` (function) [`src/media_frames_run.c:93`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_frames_run.c#L93) `int mf_decode_media(const uint8_t *bytes, size_t len, mf_set *out)`

## src/media_probe.c
Depends on: [`include/media_probe.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/media_probe.h)
- `be32` (function) [`src/media_probe.c:9`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L9) `static uint32_t be32(const uint8_t *p)`
- `be64` (function) [`src/media_probe.c:12`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L12) `static uint64_t be64(const uint8_t *p)`
- `set_duration` (function) [`src/media_probe.c:16`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L16) `static void set_duration(mpr_info *o, double d)`
- `set_dims` (function) [`src/media_probe.c:19`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L19) `static void set_dims(mpr_info *o, uint32_t w, uint32_t h)`
- `mp4_walk` (function) [`src/media_probe.c:28`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L28) `static void mp4_walk(walk *wk, const uint8_t *p, size_t n, int depth, uint32_t *tw, uint32_t *th,...` -- typedef struct walk { int boxes; mpr_info *out; int have_meta; } walk; static void set_duration(mpr_info *o, double...
- `is_mp4` (function) [`src/media_probe.c:77`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L77) `static int is_mp4(const uint8_t *d, size_t n)`
- `vint` (function) [`src/media_probe.c:87`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L87) `static size_t vint(const uint8_t *p, size_t n, uint64_t *v, int keep_marker, int *unknown)` -- off += (size_t)size; } } static int is_mp4(const uint8_t *d, size_t n) { if (n < 8) return 0; const uint8_t *t = d +...
- `ebml_uint` (function) [`src/media_probe.c:101`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L101) `static uint64_t ebml_uint(const uint8_t *p, size_t n)`
- `ebml_float` (function) [`src/media_probe.c:107`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L107) `static double ebml_float(const uint8_t *p, size_t n)`
- `mkv_walk` (function) [`src/media_probe.c:115`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L115) `static void mkv_walk(walk *wk, mkv *m, const uint8_t *p, size_t n, int depth,
                   ...`
- `mpr_probe` (function) [`src/media_probe.c:161`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/media_probe.c#L161) `mpr_status mpr_probe(const uint8_t *data, size_t len, mpr_info *out)`

## src/msg_port.c
Depends on: [`include/msg_port.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/msg_port.h)
- `mp_init` (function) [`src/msg_port.c:9`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L9) `void mp_init(mp_table *t)`
- `find` (function) [`src/msg_port.c:13`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L13) `static mp_chan *find(mp_table *t, uint64_t gid)`
- `ok_ref` (function) [`src/msg_port.c:19`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L19) `static int ok_ref(uint64_t gid, int side)`
- `mp_transfer` (function) [`src/msg_port.c:23`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L23) `int mp_transfer(mp_table *t, uint32_t from, uint32_t to, uint64_t gid, int side)`
- `mp_route` (function) [`src/msg_port.c:39`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L39) `int mp_route(const mp_table *t, uint32_t from, uint64_t gid, int side, uint32_t *dest)`
- `mp_close` (function) [`src/msg_port.c:47`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L47) `void mp_close(mp_table *t, uint32_t from, uint64_t gid, int side)`
- `mp_gone` (function) [`src/msg_port.c:53`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L53) `void mp_gone(mp_table *t, uint32_t uid)`
- `mp_parse` (function) [`src/msg_port.c:60`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/msg_port.c#L60) `int mp_parse(const char *s, size_t n, mp_ref *out, size_t cap)`

## src/nav_token.c
Depends on: [`include/nav_token.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/nav_token.h)
- `nt_new` (function) [`src/nav_token.c:16`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L16) `nt_token *nt_new(void)`
- `nt_ref` (function) [`src/nav_token.c:26`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L26) `nt_token *nt_ref(nt_token *t)`
- `nt_unref` (function) [`src/nav_token.c:31`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L31) `void nt_unref(nt_token **tp)`
- `nt_cancel` (function) [`src/nav_token.c:38`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L38) `void nt_cancel(nt_token *t)`
- `nt_cancelled` (function) [`src/nav_token.c:42`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L42) `int nt_cancelled(const nt_token *t)`
- `nt_set_foreground` (function) [`src/nav_token.c:47`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L47) `void nt_set_foreground(nt_token *t, int on)`
- `nt_foreground` (function) [`src/nav_token.c:51`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L51) `int nt_foreground(const nt_token *t)`
- `nt_id` (function) [`src/nav_token.c:56`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L56) `uint64_t nt_id(const nt_token *t)`
- `nt_route` (function) [`src/nav_token.c:58`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/nav_token.c#L58) `nt_route_kind nt_route(const nt_token *job, const nt_token *active, nt_token *const *parked,
    ...`

## src/net_guard.c
Depends on: [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/net_guard.h)
- `ng_v4_is_private` (function) [`src/net_guard.c:12`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L12) `static int ng_v4_is_private(const unsigned char o[NG_V4_LEN])`
- `ng_seg` (function) [`src/net_guard.c:29`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L29) `static unsigned ng_seg(const unsigned char a[NG_V6_LEN], int i)`
- `ng_v6_is_private` (function) [`src/net_guard.c:33`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L33) `static int ng_v6_is_private(const unsigned char a[NG_V6_LEN])`
- `decides` (function) [`src/net_guard.c:40`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L40) `* IPv4 decides (:: and ::1 embed 0.0.0.0 and 0.0.0.1, both in 0/8). */ if (head_zero && (s[5] == 0 || s[5] ==...`
- `ng_addr_is_private` (function) [`src/net_guard.c:63`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L63) `int ng_addr_is_private(int family, const unsigned char *addr, size_t len)`
- `ng_parse` (function) [`src/net_guard.c:71`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L71) `static int ng_parse(const char *text, int *family, unsigned char out[NG_V6_LEN])` -- if (s[0] == 0x2001 && s[1] == 0x0db8) return 1;              /* documentation if (s[0] == 0x3fff && (s[1] & 0xf000)...
- `ng_text_is_private` (function) [`src/net_guard.c:84`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L84) `int ng_text_is_private(const char *ip_text)`
- `ng_host_is_ip` (function) [`src/net_guard.c:91`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L91) `int ng_host_is_ip(const char *host)`
- `ng_ci_eq` (function) [`src/net_guard.c:97`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L97) `static int ng_ci_eq(const char *a, const char *b, size_t n)`
- `ng_host_is_local` (function) [`src/net_guard.c:107`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L107) `int ng_host_is_local(const char *host)`
- `ng_decide` (function) [`src/net_guard.c:121`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_guard.c#L121) `ng_verdict ng_decide(const ng_request *r, int peer_private)`

## src/net_realm.c
Depends on: [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/include/net_realm.h)
- `lower` (function) [`src/net_realm.c:17`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L17) `static char lower(char c)`
- `ends_with_realm` (function) [`src/net_realm.c:23`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L23) `static int ends_with_realm(const char *host, size_t n, const char *suffix)` -- True if the lowercased host (length n) ends with ".suffix" AND has at least one * non-empty label before the dot....
- `nr_classify_host` (function) [`src/net_realm.c:34`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L34) `nr_realm nr_classify_host(const char *host)`
- `host_of` (function) [`src/net_realm.c:52`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L52) `static int host_of(const char *url, char *out, size_t out_size)` -- Extracts the host of scheme://host[:port][/...] into out (lowercased not required * here; nr_classify_host lowercases).
- `nr_classify_url` (function) [`src/net_realm.c:68`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L68) `nr_realm nr_classify_url(const char *url)`
- `nr_route_for` (function) [`src/net_realm.c:74`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L74) `nr_route nr_route_for(const char *url, nr_config cfg)`
- `nr_realm_allows_http` (function) [`src/net_realm.c:88`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L88) `int nr_realm_allows_http(nr_realm r)`
- `nr_realm_name` (function) [`src/net_realm.c:94`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L94) `const char *nr_realm_name(nr_realm r)`
- `nr_route_name` (function) [`src/net_realm.c:103`](https://github.com/grisuno/FreeDom/blob/d78b7ad677ef877ed6495e7480c79f390e767ef6/src/net_realm.c#L103) `const char *nr_route_name(nr_route r)`


Next: [API_p14.md](Agent-API_p14)
