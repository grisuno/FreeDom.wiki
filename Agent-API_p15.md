# API (page 15 of 20)
Previous: [API_p14.md](Agent-API_p14)

## src/js_sandbox.c
Depends on: [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/js_sandbox.h)
- `js_host_slot` (function) [`src/js_sandbox.c:78`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L78) `JSValue *js_host_slot(struct js_context *ctx)` -- int                  prof_on; struct timespec      prof_last; unsigned             prof_total; size_t...
- `rej_remove` (function) [`src/js_sandbox.c:84`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L84) `static void rej_remove(js_context *c, size_t i)`
- `js_rejection_cb` (function) [`src/js_sandbox.c:92`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L92) `static void js_rejection_cb(JSContext *jc, JSValueConst promise, JSValueConst reason,
           ...`
- `rej_report` (function) [`src/js_sandbox.c:111`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L111) `static void rej_report(js_context *c)` -- Hands each still-unhandled rejection to the page, oldest first.
- `jm_malloc` (function) [`src/js_sandbox.c:136`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L136) `static void *jm_malloc(void *opaque, size_t size)`
- `jm_calloc` (function) [`src/js_sandbox.c:144`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L144) `static void *jm_calloc(void *opaque, size_t count, size_t size)`
- `jm_free` (function) [`src/js_sandbox.c:154`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L154) `static void jm_free(void *opaque, void *ptr)`
- `jm_realloc` (function) [`src/js_sandbox.c:160`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L160) `static void *jm_realloc(void *opaque, void *ptr, size_t size)`
- `jm_usable_size` (function) [`src/js_sandbox.c:170`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L170) `static size_t jm_usable_size(const void *ptr)`
- `host_dup` (function) [`src/js_sandbox.c:180`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L180) `static char *host_dup(const char *src, size_t len)`
- `timespec_reached` (function) [`src/js_sandbox.c:189`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L189) `static int timespec_reached(const struct timespec *now, const struct timespec *deadline)`
- `timespec_diff_ms` (function) [`src/js_sandbox.c:194`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L194) `static long timespec_diff_ms(const struct timespec *a, const struct timespec *b)`
- `profile_sample` (function) [`src/js_sandbox.c:199`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L199) `static void profile_sample(js_context *c, unsigned weight_ms)` -- out[len] = '\0'; return out; } static int timespec_reached(const struct timespec *now, const struct timespec...
- `js_profile_enable` (function) [`src/js_sandbox.c:231`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L231) `void js_profile_enable(js_context *ctx)`
- `js_profile_report` (function) [`src/js_sandbox.c:237`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L237) `size_t js_profile_report(js_context *ctx, char *out, size_t cap, size_t top_n)`
- `throw_key` (function) [`src/js_sandbox.c:260`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L260) `static void throw_key(JSContext *ctx, JSValueConst obj, char *key, size_t cap)` -- if (!used[i] && (best == ctx->prof_n || ctx->prof[i].hits > ctx->prof[best].hits)) best = i; if (best ==...
- `throw_hook_cb` (function) [`src/js_sandbox.c:317`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L317) `static void throw_hook_cb(JSContext *ctx, JSValueConst obj, void *opaque)`
- `js_throws_enable` (function) [`src/js_sandbox.c:337`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L337) `void js_throws_enable(js_context *ctx)`
- `js_throws_report` (function) [`src/js_sandbox.c:343`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L343) `size_t js_throws_report(js_context *ctx, char *out, size_t cap, size_t top_n)`
- `m_fb_report` (function) [`src/js_sandbox.c:365`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L365) `static JSValue m_fb_report(JSContext *jsctx, JSValueConst this_val, int argc, JSValueConst *argv,...` -- for (size_t i = 0; i < ctx->thr_n; i++) if (!used[i] && (best == ctx->thr_n || ctx->thr[i].hits >...
- `js_devtools_enable` (function) [`src/js_sandbox.c:381`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L381) `void js_devtools_enable(js_context *ctx)`
- `js_devtools_expose` (function) [`src/js_sandbox.c:387`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L387) `js_status js_devtools_expose(js_context *ctx)`
- `js_interrupt_cb` (function) [`src/js_sandbox.c:403`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L403) `static int js_interrupt_cb(JSRuntime *rt, void *opaque)` -- uint64_t u = (uint64_t)(uintptr_t)ctx; static const char *const names[2] = { "__fbProfile", "__fbThrows" }; JSValue...
- `is_ascii_digit` (function) [`src/js_sandbox.c:427`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L427) `static int is_ascii_digit(char c)`
- `js_loc_from_stack` (function) [`src/js_sandbox.c:429`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L429) `int js_loc_from_stack(const char *stack, char *file_out, size_t file_cap,
                      i...`
- `undefined` (function) [`src/js_sandbox.c:527`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L527) `* yields undefined (or a getter throws), in which case we leave it unknown. */ JSValue st = JS_GetPropertyStr(ctx...`
- `js_stack_limit_for` (function) [`src/js_sandbox.c:554`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L554) `size_t js_stack_limit_for(size_t soft_stack)`
- `process_soft_stack` (function) [`src/js_sandbox.c:565`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L565) `static size_t process_soft_stack(void)`
- `js_prime_stack_limit` (function) [`src/js_sandbox.c:575`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L575) `void js_prime_stack_limit(void)`
- `js_limits_default` (function) [`src/js_sandbox.c:577`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L577) `js_limits js_limits_default(void)`
- `limits_resolve` (function) [`src/js_sandbox.c:586`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L586) `static js_limits limits_resolve(const js_limits *lim)`
- `js_validate_source` (function) [`src/js_sandbox.c:595`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L595) `js_status js_validate_source(const char *src, size_t len, const js_limits *lim)`
- `js_host_hide` (function) [`src/js_sandbox.c:608`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L608) `static JSValue js_host_hide(JSContext *c, JSValueConst this_val, int argc, JSValueConst *argv)` -- __hostHide(obj[, prefix]): the host marks one of its own objects (a node wrapper, the window) so its internal keys...
- `install_host_hide` (function) [`src/js_sandbox.c:619`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L619) `static int install_host_hide(JSContext *c)`
- `js_context_new` (function) [`src/js_sandbox.c:629`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L629) `js_status js_context_new(const js_limits *lim, js_context **out)`
- `js_set_memory_limit` (function) [`src/js_sandbox.c:677`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L677) `js_status js_set_memory_limit(js_context *ctx, size_t bytes)`
- `js_context_free` (function) [`src/js_sandbox.c:684`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L684) `void js_context_free(js_context *ctx)`
- `deadline_in` (function) [`src/js_sandbox.c:697`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L697) `static struct timespec deadline_in(uint64_t ms)`
- `arm_deadline` (function) [`src/js_sandbox.c:709`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L709) `static void arm_deadline(js_context *ctx, uint64_t budget_ms)`
- `js_task_begin` (function) [`src/js_sandbox.c:715`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L715) `void js_task_begin(js_context *ctx)`
- `disarm_deadline` (function) [`src/js_sandbox.c:724`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L724) `static void disarm_deadline(js_context *ctx)` -- ctx->deadline = deadline_in(budget_ms); ctx->interrupted = 0; ctx->has_deadline = 1; } void js_task_begin(js_context...
- `js_set_time_budget` (function) [`src/js_sandbox.c:733`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L733) `void js_set_time_budget(js_context *ctx, uint64_t budget_ms)`
- `js_eval` (function) [`src/js_sandbox.c:738`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L738) `js_status js_eval(js_context *ctx, const char *src, size_t len, js_result *res)`
- `js_eval_named` (function) [`src/js_sandbox.c:742`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L742) `js_status js_eval_named(js_context *ctx, const char *src, size_t len,
                        con...`
- `js_eval_named_at` (function) [`src/js_sandbox.c:747`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L747) `js_status js_eval_named_at(js_context *ctx, const char *src, size_t len,
                        ...`
- `js_pump_jobs` (function) [`src/js_sandbox.c:832`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L832) `int js_pump_jobs(js_context *ctx, int max_jobs)`
- `js_eval_once` (function) [`src/js_sandbox.c:851`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L851) `js_status js_eval_once(const char *src, size_t len, const js_limits *lim, js_result *res)`
- `js_result_free` (function) [`src/js_sandbox.c:864`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L864) `void js_result_free(js_result *res)`
- `js_set_current_script` (function) [`src/js_sandbox.c:892`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L892) `void js_set_current_script(js_context *ctx, const char *src, const char *type)`
- `js_context_raw` (function) [`src/js_sandbox.c:928`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L928) `void *js_context_raw(js_context *ctx)`
- `mod_set_meta` (function) [`src/js_sandbox.c:960`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L960) `static void mod_set_meta(JSContext *jc, JSValueConst compiled, const char *url)` -- size_t cap = nlen + JS_MODULE_URL_MAX; char *out = (char *)calloc(cap, 1); if (out == NULL) {...
- `mod_loader` (function) [`src/js_sandbox.c:969`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L969) `static JSModuleDef *mod_loader(JSContext *jc, const char *name, void *opaque)` -- free(out); return r; } /* Sets import.meta.url of a compiled module to its absolute URL. static void...
- `mod_normalize` (function) [`src/js_sandbox.c:1005`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1005) `static char *mod_normalize(JSContext *jc, const char *base, const char *name, void *opaque);`
- `js_set_module_host` (function) [`src/js_sandbox.c:1008`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1008) `void js_set_module_host(js_context *ctx, js_module_resolve_fn resolve,
                        js...`
- `mod_fail` (function) [`src/js_sandbox.c:1023`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1023) `static js_status mod_fail(js_context *ctx, js_result *res, JSValue reason, int use_reason,
      ...` -- Fills res from the pending exception (or the given rejection value, which is * thrown first so the one capture path...
- `js_eval_module` (function) [`src/js_sandbox.c:1038`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1038) `js_status js_eval_module(js_context *ctx, const char *src, size_t len, const char *name,
        ...`
- `realm_of` (function) [`src/js_sandbox.c:1105`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1105) `static JSContext *realm_of(js_context *c, JSValueConst g)` -- The owning js_context rides in each native's closure data, split into 32-bit * halves (no assumption about JS number...
- `throw_named` (function) [`src/js_sandbox.c:1118`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1118) `static JSValue throw_named(JSContext *ctx, const char *name, const char *msg)`
- `m_realm_new` (function) [`src/js_sandbox.c:1128`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1128) `static JSValue m_realm_new(JSContext *ctx, JSValueConst this_val, int argc,
                     ...`
- `m_realm_eval` (function) [`src/js_sandbox.c:1144`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1144) `static JSValue m_realm_eval(JSContext *ctx, JSValueConst this_val, int argc,
                    ...` -- __realmEval(global, code, name): a classic script in that realm.
- `m_realm_clone` (function) [`src/js_sandbox.c:1180`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1180) `static JSValue m_realm_clone(JSContext *ctx, JSValueConst this_val, int argc,
                   ...` -- __realmClone(value, global): structured copy into global's realm through the * serializer WITHOUT bytecode -- a...
- `js_install_realms` (function) [`src/js_sandbox.c:1202`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_sandbox.c#L1202) `js_status js_install_realms(js_context *ctx)`

## src/js_trusted.c
Depends on: [`include/js_trusted.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/js_trusted.h), [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/web_storage.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_native_internal.h)
- `jt_enable_open` (function) [`src/js_trusted.c:47`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L47) `jd_status jt_enable_open(js_context *ctx)`
- `jt_enable_observers` (function) [`src/js_trusted.c:143`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L143) `jd_status jt_enable_observers(js_context *ctx)`
- `jt_viewport_hint` (function) [`src/js_trusted.c:156`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L156) `jd_status jt_viewport_hint(js_context *ctx, int width, int height)`
- `jt_geometry_changed` (function) [`src/js_trusted.c:170`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L170) `jd_status jt_geometry_changed(js_context *ctx)`
- `jt_enable_windows` (function) [`src/js_trusted.c:238`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L238) `jd_status jt_enable_windows(js_context *ctx, int has_opener)`
- `jt_take_opens` (function) [`src/js_trusted.c:262`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L262) `char *jt_take_opens(js_context *ctx)`
- `jt_enable_ws` (function) [`src/js_trusted.c:339`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L339) `jd_status jt_enable_ws(js_context *ctx)`
- `jt_ws_ops_free` (function) [`src/js_trusted.c:350`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L350) `void jt_ws_ops_free(jt_ws_op *ops, size_t n)`
- `hex_nibble` (function) [`src/js_trusted.c:355`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L355) `static int hex_nibble(char c)`
- `ws_payload` (function) [`src/js_trusted.c:362`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L362) `static char *ws_payload(int kind, const char *s, size_t n, size_t *out_len)` -- } void jt_ws_ops_free(jt_ws_op *ops, size_t n) { if (ops == NULL) return; for (size_t i = 0; i < n; ++i) {...
- `jt_take_ws` (function) [`src/js_trusted.c:386`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L386) `size_t jt_take_ws(js_context *ctx, jt_ws_op *ops, size_t cap)`
- `jt_ws_event` (function) [`src/js_trusted.c:437`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L437) `int jt_ws_event(js_context *ctx, int id, int kind, int code, const char *data, size_t len)`
- `jt_enable_frames` (function) [`src/js_trusted.c:625`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L625) `jd_status jt_enable_frames(js_context *ctx, int frame_id)`
- `jt_seed_pair` (function) [`src/js_trusted.c:673`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L673) `static void jt_seed_pair(void *vctx, const char *k, size_t kl, const char *v, size_t vl)`
- `jt_enable_storage` (function) [`src/js_trusted.c:683`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L683) `jd_status jt_enable_storage(js_context *ctx, const char *blob, size_t len)`
- `jt_take_storage` (function) [`src/js_trusted.c:703`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L703) `int jt_take_storage(js_context *ctx, char **out, size_t *len)`
- `explicitly` (function) [`src/js_trusted.c:751`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L751) `* explicitly (no window, no document). Delivery is always a timer task. */
static const char JT_W...`
- `jt_enable_worker` (function) [`src/js_trusted.c:833`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_trusted.c#L833) `jd_status jt_enable_worker(js_context *ctx)`

## src/js_url.c
Depends on: [`include/js_url.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/js_url.h), [`include/url_whatwg.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/url_whatwg.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_native_internal.h)
- `parts` (function) [`src/js_url.c:77`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_url.c#L77) `static JSValue parts(JSContext *ctx, uw_status st, uw_url *u)` -- "    toJSON(){ return V(this)[HREF]; }\n" "    static canParse(url,base=undefined){ return...
- `ju_parse` (function) [`src/js_url.c:90`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_url.c#L90) `static JSValue ju_parse(JSContext *ctx, JSValueConst self, int argc, JSValueConst *argv)`
- `ju_set` (function) [`src/js_url.c:108`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_url.c#L108) `static JSValue ju_set(JSContext *ctx, JSValueConst self, int argc, JSValueConst *argv)` -- const char *s = JS_ToCStringLen(ctx, &n, argv[0]), *b = NULL; if (s == NULL) return JS_EXCEPTION; if (argc > 1 &&...
- `ju_install` (function) [`src/js_url.c:129`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_url.c#L129) `int ju_install(js_context *jc)`

## src/js_wasm.c
Depends on: [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/freedom_config.h), [`include/js_wasm.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/js_wasm.h), [`include/wamr_glue.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/wamr_glue.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_native_internal.h)
- `jw_throw` (function) [`src/js_wasm.c:64`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L64) `static JSValue jw_throw(JSContext *ctx, const char *name, const char *msg)`
- `jw_ready` (function) [`src/js_wasm.c:71`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L71) `static int jw_ready(void)`
- `mod_unref` (function) [`src/js_wasm.c:82`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L82) `static void mod_unref(jw_mod *m)`
- `inst_unref` (function) [`src/js_wasm.c:88`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L88) `static void inst_unref(JSRuntime *rt, jw_inst *in)`
- `mod_finalizer` (function) [`src/js_wasm.c:132`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L132) `static void mod_finalizer(JSRuntime *rt, JSValue v)`
- `inst_finalizer` (function) [`src/js_wasm.c:137`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L137) `static void inst_finalizer(JSRuntime *rt, JSValue v)`
- `inst_mark` (function) [`src/js_wasm.c:146`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L146) `static void inst_mark(JSRuntime *rt, JSValueConst v, JS_MarkFunc *mark)`
- `bytes_of` (function) [`src/js_wasm.c:159`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L159) `static int bytes_of(JSContext *ctx, JSValueConst v, const uint8_t **p, size_t *n)`
- `to_wasm` (function) [`src/js_wasm.c:182`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L182) `static int to_wasm(JSContext *ctx, JSValueConst v, wasm_valkind_t k, wasm_val_t *out)`
- `to_js` (function) [`src/js_wasm.c:194`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L194) `static JSValue to_js(JSContext *ctx, const wasm_val_t *v)`
- `name_js` (function) [`src/js_wasm.c:205`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L205) `static JSValue name_js(JSContext *ctx, const wasm_name_t *n)` -- } } static JSValue to_js(JSContext *ctx, const wasm_val_t *v) { switch (v->kind) { case WASM_I32: return...
- `kind_name` (function) [`src/js_wasm.c:212`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L212) `static const char *kind_name(wasm_externkind_t k)`
- `export_of` (function) [`src/js_wasm.c:223`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L223) `static wasm_extern_t *export_of(const jw_inst *in, int32_t idx, wasm_externkind_t k)` -- Export idx of `in` when it is of kind k (WAMR's wasm_extern_as_* do NOT check the kind: casting a * memory to a func...
- `n_validate` (function) [`src/js_wasm.c:231`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L231) `static JSValue n_validate(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_compile` (function) [`src/js_wasm.c:243`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L243) `static JSValue n_compile(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_mod_imports` (function) [`src/js_wasm.c:266`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L266) `static JSValue n_mod_imports(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- if (m == NULL) return jw_throw(ctx, "CompileError", "invalid WebAssembly module"); jw_mod *jm = (jw_mod *)calloc(1...
- `n_mod_exports` (function) [`src/js_wasm.c:287`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L287) `static JSValue n_mod_exports(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- for (size_t i = 0; i < v.num_elems && i < FC_WASM_MAX_IMPORTS; ++i) { const wasm_importtype_t *it = v.data[i]...
- `n_call` (function) [`src/js_wasm.c:347`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L347) `static JSValue n_call(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv,
      ...` -- results->num_elems = h->nres; } JS_FreeValue(ctx, r); if (in->has_pending) { wasm_message_t msg...
- `inst_arg` (function) [`src/js_wasm.c:503`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L503) `static jw_inst *inst_arg(JSContext *ctx, int argc, JSValueConst *argv)`
- `n_mem_buffer` (function) [`src/js_wasm.c:510`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L510) `static JSValue n_mem_buffer(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- wasm_exporttype_vec_delete(&ev); JSValue pair = JS_NewArray(ctx); JS_SetPropertyUint32(ctx, pair, 0, obj)...
- `n_mem_grow` (function) [`src/js_wasm.c:525`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L525) `static JSValue n_mem_grow(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `global_arg` (function) [`src/js_wasm.c:536`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L536) `static wasm_global_t *global_arg(JSContext *ctx, jw_inst *in, int argc, JSValueConst *argv)`
- `n_global_get` (function) [`src/js_wasm.c:544`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L544) `static JSValue n_global_get(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_global_set` (function) [`src/js_wasm.c:556`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L556) `static JSValue n_global_set(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_table_len` (function) [`src/js_wasm.c:573`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L573) `static JSValue n_table_len(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `jw_install` (function) [`src/js_wasm.c:676`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_wasm.c#L676) `jd_status jw_install(js_context *ctx)`

## src/js_webauthn.c
Depends on: [`include/js_webauthn.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/js_webauthn.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_native_internal.h)
- `jwa_install` (function) [`src/js_webauthn.c:102`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webauthn.c#L102) `int jwa_install(js_context *jc)`

## src/js_webgl.c
Depends on: [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/gl_wire.h), [`include/js_webgl.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/js_webgl.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_native_internal.h), [`src/js_webgl_consts.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl_consts.h)
- `jgl_finalizer` (function) [`src/js_webgl.c:26`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L26) `static void jgl_finalizer(JSRuntime *rt, JSValue val)`
- `st_of` (function) [`src/js_webgl.c:35`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L35) `static jgl_state *st_of(JSValueConst v)`
- `stream_of` (function) [`src/js_webgl.c:37`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L37) `static jgl_stream *stream_of(JSContext *ctx, jgl_state *st, JSValueConst id)`
- `n_create` (function) [`src/js_webgl.c:44`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L44) `static JSValue n_create(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- for (uint32_t i = 0; i < GLW_MAX_CONTEXTS; ++i) free(st->s[i].b); free(st); } static JSClassDef JGL_CLASS = {...
- `blob_of` (function) [`src/js_webgl.c:61`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L61) `static int blob_of(JSContext *ctx, JSValueConst v, const uint8_t **p, size_t *n, const char **tmp)` -- The bytes of a blob argument: undefined/null = none, a string = its UTF-8, an ArrayBuffer or a typed array view =...
- `n_op` (function) [`src/js_webgl.c:88`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L88) `static JSValue n_op(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- N.op(id, op, [args], blob) -> 0, or the glw_status that refused the record (nothing kept).
- `n_size` (function) [`src/js_webgl.c:130`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L130) `static JSValue n_size(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `jgl_install` (function) [`src/js_webgl.c:479`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/js_webgl.c#L479) `jd_status jgl_install(js_context *ctx, jgl_exec_fn exec, void *user)`

## src/json_lite.c
Depends on: [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/json_lite.h)
- `grow` (function) [`src/json_lite.c:35`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L35) `static int grow(void **p, size_t *cap, size_t need, size_t elem, size_t max)`
- `arena_put` (function) [`src/json_lite.c:48`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L48) `static int arena_put(jsl_doc *d, const char *b, size_t len)`
- `new_node` (function) [`src/json_lite.c:56`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L56) `static int new_node(jsl_doc *d, jsl_type t, int parent)`
- `skip_ws` (function) [`src/json_lite.c:73`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L73) `static void skip_ws(parser *p)`
- `put_utf8` (function) [`src/json_lite.c:91`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L91) `static int put_utf8(jsl_doc *d, uint32_t cp)`
- `hex4` (function) [`src/json_lite.c:106`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L106) `static int hex4(parser *p, uint32_t *out)`
- `parse_string` (function) [`src/json_lite.c:123`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L123) `static int parse_string(parser *p, size_t *off, size_t *len)` -- for (int k = 0; k < 4; ++k) { char c = p->s[p->i + (size_t)k]; v <<= 4; if (c >= '0' && c <= '9') v |= (uint32_t)(c...
- `parse_number` (function) [`src/json_lite.c:179`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L179) `static int parse_number(parser *p, double *out)`
- `lit` (function) [`src/json_lite.c:211`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L211) `static int lit(parser *p, const char *w)`
- `parse_value` (function) [`src/json_lite.c:219`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L219) `static int parse_value(parser *p)` -- memcpy(buf, p->s + st, len); buf[len] = '\0'; out = strtod(buf, NULL); return 0; } static int lit(parser *p, const...
- `jsl_parse` (function) [`src/json_lite.c:302`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L302) `jsl_doc *jsl_parse(const char *text, size_t len, unsigned flags)`
- `at` (function) [`src/json_lite.c:314`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L314) `static const jsl_node *at(const jsl_doc *d, int node)`
- `jsl_root` (function) [`src/json_lite.c:319`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L319) `int jsl_root(const jsl_doc *d)`
- `jsl_type_of` (function) [`src/json_lite.c:321`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L321) `jsl_type jsl_type_of(const jsl_doc *d, int node)`
- `jsl_str` (function) [`src/json_lite.c:326`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L326) `const char *jsl_str(const jsl_doc *d, int node, size_t *len)`
- `jsl_num` (function) [`src/json_lite.c:333`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L333) `double jsl_num(const jsl_doc *d, int node)`
- `jsl_len` (function) [`src/json_lite.c:338`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L338) `size_t jsl_len(const jsl_doc *d, int node)`
- `jsl_at` (function) [`src/json_lite.c:343`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L343) `int jsl_at(const jsl_doc *d, int node, size_t i)`
- `jsl_first` (function) [`src/json_lite.c:351`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L351) `int jsl_first(const jsl_doc *d, int node)`
- `jsl_next` (function) [`src/json_lite.c:357`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L357) `int jsl_next(const jsl_doc *d, int child)`
- `jsl_key_of` (function) [`src/json_lite.c:362`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L362) `const char *jsl_key_of(const jsl_doc *d, int child, size_t *len)`
- `jsl_key_at` (function) [`src/json_lite.c:369`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L369) `const char *jsl_key_at(const jsl_doc *d, int node, size_t i, size_t *len)`
- `jsl_get` (function) [`src/json_lite.c:377`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L377) `int jsl_get(const jsl_doc *d, int node, const char *key)`
- `jsl_get_str` (function) [`src/json_lite.c:389`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L389) `const char *jsl_get_str(const jsl_doc *d, int node, const char *key)`
- `wput` (function) [`src/json_lite.c:399`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L399) `static void wput(wbuf *w, const char *s, size_t len)`
- `wstr` (function) [`src/json_lite.c:408`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L408) `static void wstr(wbuf *w, const char *s, size_t len)`
- `wnum` (function) [`src/json_lite.c:430`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L430) `static void wnum(wbuf *w, double v)`
- `jsl_write` (function) [`src/json_lite.c:438`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L438) `char *jsl_write(const jsl_doc *d, int node, size_t *len)`
- `jsl_free` (function) [`src/json_lite.c:479`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/json_lite.c#L479) `void jsl_free(jsl_doc *d)`

## src/link_nav.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/link_nav.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/url.h)
- `clean_href` (function) [`src/link_nav.c:19`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L19) `static int clean_href(const char *href, char *out, size_t outsz)` -- Removes tab/newline/CR anywhere and trims leading/trailing spaces, in place * into out.
- `ci_prefix` (function) [`src/link_nav.c:38`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L38) `static int ci_prefix(const char *s, const char *prefix)` -- if (o + 1 >= outsz) return -1; out[o++] = (char)c; } out[o] = '\0'; size_t start = 0; while (out[start] == ' ')...
- `classify_block` (function) [`src/link_nav.c:62`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L62) `static ln_block_reason classify_block(const char *ref)` -- Splits the fragment (everything after the first '#') out of ref: copies the fragment id (without '#') into frag...
- `file_dir_len` (function) [`src/link_nav.c:69`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L69) `static size_t file_dir_len(const char *base)` -- const char *f = hash + 1; size_t fl = strlen(f); if (fl + 1 <= fragsz) memcpy(frag, f, fl + 1); hash = '\0'; } /*...
- `last_seg_is_dotdot` (function) [`src/link_nav.c:79`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L79) `static int last_seg_is_dotdot(const char *body, size_t blen)` -- return LN_BLOCK_UNSUPPORTED; } /* Length of base up to and including the last '/'; 0 when base has no '/'. static...
- `append_seg` (function) [`src/link_nav.c:86`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L86) `static int append_seg(char *body, size_t bodysz, size_t *blen,
                      const char *...` -- for (size_t i = 0; base[i] != '\0'; ++i) { if (base[i] == '/') { last = i; found = 1; } } return found ? last + 1...
- `pop_seg` (function) [`src/link_nav.c:98`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L98) `static void pop_seg(char *body, size_t *blen)` -- /* Appends seg to body (with a '/' separator when non-empty).
- `resolve_file` (function) [`src/link_nav.c:149`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L149) `static int resolve_file(const char *base, const char *ref, char *out, size_t outsz)` -- Resolves a local file reference (relative or absolute path) against base into * out.
- `ln_resolve` (function) [`src/link_nav.c:172`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L172) `ln_status ln_resolve(const char *base, const char *href, ln_result *out)`
- `ln_block_reason_text` (function) [`src/link_nav.c:241`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_nav.c#L241) `const char *ln_block_reason_text(ln_block_reason reason)`

## src/link_preview.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/link_nav.h), [`include/link_preview.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/link_preview.h)
- `put_raw` (function) [`src/link_preview.c:17`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_preview.c#L17) `static void put_raw(lp_sink *s, const char *src, size_t n)`
- `put_escaped` (function) [`src/link_preview.c:22`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_preview.c#L22) `static void put_escaped(lp_sink *s, const char *src, size_t n)`
- `host_span` (function) [`src/link_preview.c:37`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_preview.c#L37) `static void host_span(const char *s, size_t n, size_t *off, size_t *len)` -- static const char hex[] = "0123456789ABCDEF"; for (size_t i = 0; i < n; ++i) { unsigned char c = (unsigned...
- `fit` (function) [`src/link_preview.c:64`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_preview.c#L64) `static void fit(const char *s, size_t n, size_t hoff, size_t hlen, lp_preview *out)` -- Copies s[0..n) into out->text, eliding the middle of the path when it does not fit * and keeping scheme + host (+...
- `frag_free_len` (function) [`src/link_preview.c:100`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_preview.c#L100) `static size_t frag_free_len(const char *base)`
- `lp_describe` (function) [`src/link_preview.c:105`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_preview.c#L105) `lp_status lp_describe(const char *base, const char *href, lp_preview *out)`

## src/link_sheets.c
Depends on: [`include/link_sheets.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/link_sheets.h)
- `lower` (function) [`src/link_sheets.c:17`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L17) `static char lower(char c)`
- `is_space` (function) [`src/link_sheets.c:19`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L19) `static int is_space(char c)`
- `has_token` (function) [`src/link_sheets.c:24`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L24) `static int has_token(const char *list, const char *want)` -- struct lks_set { lks_entry e[LKS_MAX]; size_t    n; uint32_t  next_id; }; static char lower(char c) { return (c >=...
- `lks_classify` (function) [`src/link_sheets.c:36`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L36) `lks_kind lks_classify(const char *rel, const char *href, const char *as)`
- `entry_clear` (function) [`src/link_sheets.c:46`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L46) `static void entry_clear(lks_entry *e)`
- `lks_new` (function) [`src/link_sheets.c:53`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L53) `lks_set *lks_new(void)`
- `lks_free` (function) [`src/link_sheets.c:59`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L59) `void lks_free(lks_set *s)`
- `same_text` (function) [`src/link_sheets.c:65`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L65) `static int same_text(const char *a, const char *b)`
- `lks_applies` (function) [`src/link_sheets.c:69`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L69) `int lks_applies(const lks_entry *e)`
- `find_entry` (function) [`src/link_sheets.c:73`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L73) `static size_t find_entry(const lks_set *s, const lks_item *it, const unsigned char *used, size_t ...`
- `composition_differs` (function) [`src/link_sheets.c:83`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L83) `static int composition_differs(const lks_entry *a, size_t na, const lks_entry *b, size_t nb)` -- int lks_applies(const lks_entry *e) { return e != NULL && e->kind == LKS_SHEET && e->state == LKS_READY &&...
- `lks_sync` (function) [`src/link_sheets.c:95`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L95) `int lks_sync(lks_set *s, const lks_item *items, size_t n)`
- `lks_count` (function) [`src/link_sheets.c:143`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L143) `size_t lks_count(const lks_set *s)`
- `lks_at` (function) [`src/link_sheets.c:145`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L145) `const lks_entry *lks_at(const lks_set *s, size_t i)`
- `lks_take_new` (function) [`src/link_sheets.c:149`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L149) `const lks_entry *lks_take_new(lks_set *s)`
- `lks_deliver` (function) [`src/link_sheets.c:158`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/link_sheets.c#L158) `int lks_deliver(lks_set *s, uint32_t id, const char *text, size_t len)`

## src/local_store.c
Depends on: [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/local_store.h)
- `cipher_for` (function) [`src/local_store.c:69`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L69) `static const EVP_CIPHER *cipher_for(ls_aead aead)`
- `argon2id_derive` (function) [`src/local_store.c:79`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L79) `static ls_status argon2id_derive(const uint8_t *pass, size_t pass_len,
                          ...`
- `ls_derive_key` (function) [`src/local_store.c:108`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L108) `ls_status ls_derive_key(const uint8_t *passphrase, size_t pass_len,
                        const...`
- `aead_encrypt` (function) [`src/local_store.c:117`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L117) `static ls_status aead_encrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `aead_decrypt` (function) [`src/local_store.c:143`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L143) `static ls_status aead_decrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `seal_core` (function) [`src/local_store.c:171`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L171) `static ls_status seal_core(const uint8_t *key, ls_aead aead, uint8_t kdf_id,
                    ...`
- `decrypt_blob` (function) [`src/local_store.c:208`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L208) `static ls_status decrypt_blob(const uint8_t *key, const uint8_t *blob, size_t blob_len,
         ...`
- `ls_seal` (function) [`src/local_store.c:239`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L239) `ls_status ls_seal(const uint8_t key[LS_KEY_LEN], ls_aead aead,
                  const uint8_t *p...`
- `ls_open` (function) [`src/local_store.c:252`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L252) `ls_status ls_open(const uint8_t key[LS_KEY_LEN],
                  const uint8_t *blob, size_t bl...`
- `ls_seal_passphrase` (function) [`src/local_store.c:263`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L263) `ls_status ls_seal_passphrase(const uint8_t *passphrase, size_t pass_len, ls_aead aead,
          ...`
- `ls_open_passphrase` (function) [`src/local_store.c:284`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L284) `ls_status ls_open_passphrase(const uint8_t *passphrase, size_t pass_len,
                        ...`
- `ls_free` (function) [`src/local_store.c:304`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/local_store.c#L304) `void ls_free(uint8_t *buf, size_t len)`

## src/mask_cache.c
Depends on: [`include/mask_cache.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/mask_cache.h)
- `key_eq` (function) [`src/mask_cache.c:22`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L22) `static int key_eq(const mkc_key *a, const mkc_key *b)` -- mkc_key        key; unsigned char *buf; size_t         bytes; int            stride; uint64_t       tick; }...
- `drop` (function) [`src/mask_cache.c:28`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L28) `static void drop(mkc_cache *c, mkc_entry *e)`
- `find` (function) [`src/mask_cache.c:36`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L36) `static mkc_entry *find(mkc_cache *c, const mkc_key *k)`
- `oldest` (function) [`src/mask_cache.c:42`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L42) `static mkc_entry *oldest(mkc_cache *c)`
- `mkc_new` (function) [`src/mask_cache.c:49`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L49) `mkc_cache *mkc_new(size_t byte_budget, size_t max_entries)`
- `mkc_clear` (function) [`src/mask_cache.c:60`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L60) `void mkc_clear(mkc_cache *c)`
- `mkc_free` (function) [`src/mask_cache.c:65`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L65) `void mkc_free(mkc_cache *c)`
- `mkc_get` (function) [`src/mask_cache.c:72`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L72) `const unsigned char *mkc_get(mkc_cache *c, const mkc_key *k, int *stride)`
- `mkc_put` (function) [`src/mask_cache.c:81`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L81) `unsigned char *mkc_put(mkc_cache *c, const mkc_key *k, int stride)`
- `mkc_bytes` (function) [`src/mask_cache.c:111`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L111) `size_t mkc_bytes(const mkc_cache *c)`
- `mkc_count` (function) [`src/mask_cache.c:113`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mask_cache.c#L113) `size_t mkc_count(const mkc_cache *c)`

## src/media_convert.c
Depends on: [`include/media_convert.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_convert.h)
- `dim_ok` (function) [`src/media_convert.c:15`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L15) `static int dim_ok(int v)`
- `row_stride` (function) [`src/media_convert.c:17`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L17) `static size_t row_stride(int w)`
- `mcv_video_bytes` (function) [`src/media_convert.c:21`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L21) `size_t mcv_video_bytes(int w, int h)`
- `mcv_video` (function) [`src/media_convert.c:26`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L26) `int mcv_video(struct SwsContext **sws, const AVFrame *f, uint8_t *dst, int w, int h)`
- `mcv_pcm_bytes` (function) [`src/media_convert.c:43`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L43) `size_t mcv_pcm_bytes(int samples, int channels)`
- `to_s16` (function) [`src/media_convert.c:48`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L48) `static int16_t to_s16(float v)`
- `mcv_audio` (function) [`src/media_convert.c:55`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_convert.c#L55) `void mcv_audio(const AVFrame *f, uint8_t *dst, int channels)`

## src/media_decoder.c
Depends on: [`include/media_convert.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_convert.h), [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_decoder.h), [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/os_sandbox.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/util.h)
- `send_error` (function) [`src/media_decoder.c:46`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L46) `static void send_error(int fd, const char *msg)` -- #include <signal.h> #include <stdint.h> #include <stdio.h> #include <stdlib.h> #include <string.h> #include...
- `mem_read` (function) [`src/media_decoder.c:58`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L58) `static int mem_read(void *o, uint8_t *buf, int n)`
- `mem_seek` (function) [`src/media_decoder.c:68`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L68) `static int64_t mem_seek(void *o, int64_t off, int whence)`
- `mem_pb_free` (function) [`src/media_decoder.c:81`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L81) `static void mem_pb_free(AVIOContext *pb)` -- Frees what mem_open attached to a context (the copy and the AVIO); the context itself is the * caller's (avformat...
- `mem_close` (function) [`src/media_decoder.c:89`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L89) `static void mem_close(AVFormatContext **f)`
- `mem_open` (function) [`src/media_decoder.c:97`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L97) `static AVFormatContext *mem_open(const uint8_t *data, size_t len)` -- mem_src *m = (mem_src *)pb->opaque; if (m != NULL) { free(m->d); free(m); } av_freep(&pb->buffer)...
- `decoder_close` (function) [`src/media_decoder.c:150`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L150) `static void decoder_close(decoder_ctx *dc)` -- AVFrame         *audio_frame; /* decoded audio frame struct SwsContext *sws;  /* colour converter AVPacket...
- `video_init` (function) [`src/media_decoder.c:166`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L166) `static int video_init(decoder_ctx *dc)` -- free(dc->rgb); av_frame_free(&dc->frame); av_frame_free(&dc->audio_frame)...
- `decoder_init` (function) [`src/media_decoder.c:189`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L189) `static int decoder_init(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Initialises the decoder from the first TS segment bytes.
- `frame_pts_us` (function) [`src/media_decoder.c:250`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L250) `static int64_t frame_pts_us(const AVFrame *f, AVRational tb, int64_t fallback)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `av_rescale_q` (function) [`src/media_decoder.c:252`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L252) `return av_rescale_q(f->pts, tb, (AVRational)`
- `shifted` (function) [`src/media_decoder.c:256`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L256) `static int64_t shifted(int64_t pts_us, int64_t by_us)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `send_video_frame` (function) [`src/media_decoder.c:262`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L262) `static void send_video_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->frame (YUV) to BGRA and sends it as MD_FRAME with * the given PTS in microseconds.
- `send_audio_frame` (function) [`src/media_decoder.c:280`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L280) `static void send_audio_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->audio_frame to interleaved S16LE PCM and sends it as MD_AUDIO_FRAME with the given PTS in...
- `decode_segment` (function) [`src/media_decoder.c:303`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L303) `static int decode_segment(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Decodes one segment of TS data and sends frames.
- `dropped` (function) [`src/media_decoder.c:388`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L388) `* the codec in permanent EOF state: every segment after the first decoded * one was silently dropped ("plays a...`
- `drain` (function) [`src/media_decoder.c:397`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L397) `static void drain(decoder_ctx *dc)` -- v2: NO per-segment codec drain. v1 sent a NULL packet here, which put the codec in permanent EOF state: every...
- `restart` (function) [`src/media_decoder.c:417`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L417) `static void restart(decoder_ctx *dc)` -- dc->pts_offset_us = pts + 40000; av_frame_unref(dc->frame); } } if (dc->audio_codec_ctx != NULL) {...
- `decoder_confine` (function) [`src/media_decoder.c:434`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L434) `static int decoder_confine(void)`
- `media_decoder_run` (function) [`src/media_decoder.c:446`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L446) `void media_decoder_run(int out_fd, int cmd_fd)`
- `media_decoder_spawn` (function) [`src/media_decoder.c:511`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L511) `int media_decoder_spawn(pid_t *pid, int *out_fd, int *cmd_fd)`
- `fd` (function) [`src/media_decoder.c:531`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_decoder.c#L531) `* prevent the Wayland display fd (inherited from the parent) from * surviving the exec. An inherited Wayland fd...`

## src/media_frames.c
Depends on: [`include/media_frames.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_frames.h)
- `mf_init` (function) [`src/media_frames.c:10`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L10) `void mf_init(mf_set *s)`
- `mf_free` (function) [`src/media_frames.c:14`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L14) `void mf_free(mf_set *s)`
- `frame_bytes` (function) [`src/media_frames.c:20`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L20) `static size_t frame_bytes(uint32_t w, uint32_t h)`
- `mf_admit` (function) [`src/media_frames.c:22`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L22) `int mf_admit(const mf_set *s, int64_t pts_us, uint32_t w, uint32_t h)`
- `mf_push` (function) [`src/media_frames.c:32`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L32) `int mf_push(mf_set *s, int64_t pts_us, uint32_t w, uint32_t h, uint8_t *argb)`
- `mf_at` (function) [`src/media_frames.c:40`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L40) `int mf_at(const mf_set *s, int64_t t_us)`
- `mf_write` (function) [`src/media_frames.c:48`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L48) `int mf_write(mf_io_fn wr, void *ctx, const mf_set *s)`
- `mf_read` (function) [`src/media_frames.c:63`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames.c#L63) `int mf_read(mf_io_fn rd, void *ctx, mf_set *out)`

## src/media_frames_run.c
Depends on: [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_decoder.h), [`include/media_frames.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_frames.h)
- `now_ms` (function) [`src/media_frames_run.c:20`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames_run.c#L20) `static int64_t now_ms(void)`
- `rd_until` (function) [`src/media_frames_run.c:27`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames_run.c#L27) `static int rd_until(int fd, void *dst, size_t n, int64_t deadline)` -- #include <string.h> #include <sys/wait.h> #include <time.h> #include <unistd.h> #include "media_decoder.h" static...
- `wr_all` (function) [`src/media_frames_run.c:48`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames_run.c#L48) `static int wr_all(int fd, const void *src, size_t n)`
- `collect` (function) [`src/media_frames_run.c:60`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames_run.c#L60) `static void collect(int fd, mf_set *out, int64_t deadline)` -- } static int wr_all(int fd, const void *src, size_t n) { const uint8_t *p = (const uint8_t *)src; while (n > 0) {...
- `mf_decode_media` (function) [`src/media_frames_run.c:93`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_frames_run.c#L93) `int mf_decode_media(const uint8_t *bytes, size_t len, mf_set *out)`

## src/media_probe.c
Depends on: [`include/media_probe.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_probe.h)
- `be32` (function) [`src/media_probe.c:9`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L9) `static uint32_t be32(const uint8_t *p)`
- `be64` (function) [`src/media_probe.c:12`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L12) `static uint64_t be64(const uint8_t *p)`
- `set_duration` (function) [`src/media_probe.c:16`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L16) `static void set_duration(mpr_info *o, double d)`
- `set_dims` (function) [`src/media_probe.c:19`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L19) `static void set_dims(mpr_info *o, uint32_t w, uint32_t h)`
- `mp4_walk` (function) [`src/media_probe.c:28`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L28) `static void mp4_walk(walk *wk, const uint8_t *p, size_t n, int depth, uint32_t *tw, uint32_t *th,...` -- typedef struct walk { int boxes; mpr_info *out; int have_meta; } walk; static void set_duration(mpr_info *o, double...
- `is_mp4` (function) [`src/media_probe.c:77`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L77) `static int is_mp4(const uint8_t *d, size_t n)`
- `vint` (function) [`src/media_probe.c:87`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L87) `static size_t vint(const uint8_t *p, size_t n, uint64_t *v, int keep_marker, int *unknown)` -- off += (size_t)size; } } static int is_mp4(const uint8_t *d, size_t n) { if (n < 8) return 0; const uint8_t *t = d +...
- `ebml_uint` (function) [`src/media_probe.c:101`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L101) `static uint64_t ebml_uint(const uint8_t *p, size_t n)`
- `ebml_float` (function) [`src/media_probe.c:107`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L107) `static double ebml_float(const uint8_t *p, size_t n)`
- `mkv_walk` (function) [`src/media_probe.c:115`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L115) `static void mkv_walk(walk *wk, mkv *m, const uint8_t *p, size_t n, int depth,
                   ...`
- `mpr_probe` (function) [`src/media_probe.c:161`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/media_probe.c#L161) `mpr_status mpr_probe(const uint8_t *data, size_t len, mpr_info *out)`

## src/mse_player.c
Depends on: [`include/audio_sink.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/audio_sink.h), [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/media_decoder.h), [`include/mse_player.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/mse_player.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/util.h)
- `now_ns` (function) [`src/mse_player.c:75`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L75) `static uint64_t now_ns(void)`
- `raw_pos` (function) [`src/mse_player.c:83`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L83) `static int64_t raw_pos(const player *p, uint64_t t)`
- `set_pos` (function) [`src/mse_player.c:90`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L90) `static void set_pos(player *p, int64_t us, uint64_t t)`
- `run` (function) [`src/mse_player.c:92`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L92) `static void run(player *p, int on, uint64_t t)`
- `data_end` (function) [`src/mse_player.c:101`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L101) `static int64_t data_end(const player *p, int64_t pos)` -- Where playback from pos must stop for lack of data: the nearest end of a buffered range.
- `tracks_ready` (function) [`src/mse_player.c:122`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L122) `static int tracks_ready(const player *p)`
- `pic_free` (function) [`src/mse_player.c:128`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L128) `static void pic_free(pic *c)`
- `show` (function) [`src/mse_player.c:130`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L130) `static void show(player *p, track *k)`
- `step` (function) [`src/mse_player.c:140`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L140) `static void step(player *p, uint64_t t)` -- } static void pic_free(pic *c) { free(c->argb); memset(c, 0, sizeof *c); } static void show(player *p, track *k) {...
- `wait_ms` (function) [`src/mse_player.c:171`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L171) `static void wait_ms(msp_hub *h, int ms)`
- `put` (function) [`src/mse_player.c:179`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L179) `static int put(int fd, uint8_t cmd, const void *p, size_t n)`
- `feeder_main` (function) [`src/mse_player.c:183`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L183) `static void *feeder_main(void *arg)`
- `scale_pcm` (function) [`src/mse_player.c:237`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L237) `static void scale_pcm(uint8_t *b, size_t len, int volume)`
- `play_pcm` (function) [`src/mse_player.c:248`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L248) `static void play_pcm(track *k, int64_t pts, uint8_t *b, size_t len, int rate, int ch)` -- return NULL; } static void scale_pcm(uint8_t *b, size_t len, int volume) { if (volume == MW_RATE_ONE) return; for...
- `queue_pic` (function) [`src/mse_player.c:280`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L280) `static void queue_pic(track *k, pic c)` -- continue; } if (p->running) wait_ms(h, (int)((ahead - AUDIO_LEAD_US) / 1000) + 1); else pthread_cond_wait(&h->cv...
- `read_msg` (function) [`src/mse_player.c:299`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L299) `static int read_msg(track *k)` -- pthread_mutex_unlock(&h->mu); free(c.argb); return; } k->q[k->nq++] = c; k->last_us = c.pts; k->ready = 1...
- `queue_pic` (function) [`src/mse_player.c:312`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L312) `queue_pic(k, (pic)`
- `reader_main` (function) [`src/mse_player.c:338`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L338) `static void *reader_main(void *arg)`
- `track_down` (function) [`src/mse_player.c:350`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L350) `static void track_down(track *k)`
- `track_up` (function) [`src/mse_player.c:372`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L372) `static void track_up(track *k, int64_t from_us)`
- `seek` (function) [`src/mse_player.c:396`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L396) `static void seek(player *p, int64_t us)`
- `player_close` (function) [`src/mse_player.c:406`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L406) `static void player_close(player *p)`
- `player_open` (function) [`src/mse_player.c:421`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L421) `static void player_open(player *p, int node)`
- `store` (function) [`src/mse_player.c:428`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L428) `static int store(player *p, track *k, const mw_req *q)`
- `serve` (function) [`src/mse_player.c:436`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L436) `static void serve(msp_hub *h, const mw_req *q, mw_rep *rep)` -- player_close(p); p->used = 1; p->node = node; p->rate = p->volume = MW_RATE_ONE; } static int store(player *p, track...
- `msp_request` (function) [`src/mse_player.c:487`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L487) `void msp_request(msp_hub *h, const mw_req *q, mw_rep *rep)`
- `msp_advance` (function) [`src/mse_player.c:499`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L499) `int msp_advance(msp_hub *h)`
- `msp_next_ms` (function) [`src/mse_player.c:515`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L515) `int msp_next_ms(msp_hub *h)`
- `msp_lock_frame` (function) [`src/mse_player.c:539`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L539) `const uint8_t *msp_lock_frame(msp_hub *h, int node, int *w, int *h_px)`
- `msp_video_size` (function) [`src/mse_player.c:553`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L553) `int msp_video_size(msp_hub *h, int node, int *w, int *h_px)`
- `msp_size_serial` (function) [`src/mse_player.c:559`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L559) `unsigned msp_size_serial(msp_hub *h)`
- `msp_unlock_frame` (function) [`src/mse_player.c:567`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L567) `void msp_unlock_frame(msp_hub *h)`
- `msp_new` (function) [`src/mse_player.c:569`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L569) `msp_hub *msp_new(int audio)`
- `msp_ref` (function) [`src/mse_player.c:584`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L584) `msp_hub *msp_ref(msp_hub *h)`
- `stop_locked` (function) [`src/mse_player.c:593`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L593) `static void stop_locked(msp_hub *h)` -- h->refs = 1; for (int i = 0; i < MW_MAX_PLAYERS; ++i) h->p[i].hub = h; return h; } msp_hub *msp_ref(msp_hub *h) { if...
- `msp_stop` (function) [`src/mse_player.c:599`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L599) `void msp_stop(msp_hub *h)`
- `msp_unref` (function) [`src/mse_player.c:606`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_player.c#L606) `void msp_unref(msp_hub *h)`

## src/mse_store.c
Depends on: [`include/mse_store.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/mse_store.h)
- `mst_open` (function) [`src/mse_store.c:9`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L9) `void mst_open(mst_store *s, size_t max_bytes)`
- `mst_close` (function) [`src/mse_store.c:15`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L15) `void mst_close(mst_store *s)`
- `copy` (function) [`src/mse_store.c:23`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L23) `static uint8_t *copy(const uint8_t *d, size_t len)`
- `free_init_slot` (function) [`src/mse_store.c:30`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L30) `static long free_init_slot(const mst_store *s)` -- if (s == NULL) return; for (uint32_t i = 0; i < s->ninit; ++i) free(s->init[i].d); for (size_t i = 0; i < s->n; ++i)...
- `mst_set_init` (function) [`src/mse_store.c:40`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L40) `mst_status mst_set_init(mst_store *s, const uint8_t *d, size_t len)`
- `drop` (function) [`src/mse_store.c:55`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L55) `static void drop(mst_store *s, size_t from, size_t to)`
- `lower` (function) [`src/mse_store.c:63`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L63) `static size_t lower(const mst_store *s, int64_t t)` -- else s->ninit++; s->init[at] = (mst_init){ c, len }; s->cur_init = (uint32_t)at; return MST_OK; } static void...
- `mst_add` (function) [`src/mse_store.c:72`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L72) `mst_status mst_add(mst_store *s, int64_t start_us, int64_t end_us, int64_t offset_us,
           ...`
- `mst_remove` (function) [`src/mse_store.c:98`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L98) `void mst_remove(mst_store *s, int64_t a_us, int64_t b_us)`
- `mst_find` (function) [`src/mse_store.c:105`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L105) `long mst_find(const mst_store *s, int64_t t_us)`
- `mst_ranges` (function) [`src/mse_store.c:114`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_store.c#L114) `size_t mst_ranges(const mst_store *s, mst_range *out, size_t max)`

## src/mse_wire.c
Depends on: [`include/mse_wire.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/mse_wire.h)
- `time_ok` (function) [`src/mse_wire.c:9`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L9) `static int time_ok(int64_t t)`
- `mw_req_ok` (function) [`src/mse_wire.c:11`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L11) `int mw_req_ok(const mw_req *q)`
- `head` (function) [`src/mse_wire.c:31`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L31) `static int head(mw_io io, void *ctx, mw_req *q)`
- `mw_write_req` (function) [`src/mse_wire.c:36`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L36) `int mw_write_req(mw_io w, void *ctx, const mw_req *q)`
- `mw_read_req` (function) [`src/mse_wire.c:43`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L43) `int mw_read_req(mw_io r, void *ctx, mw_req *q)`
- `rep_ok` (function) [`src/mse_wire.c:55`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L55) `static int rep_ok(const mw_rep *p)`
- `rep_head` (function) [`src/mse_wire.c:61`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L61) `static int rep_head(mw_io io, void *ctx, mw_rep *p)`
- `mw_write_rep` (function) [`src/mse_wire.c:66`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L66) `int mw_write_rep(mw_io w, void *ctx, const mw_rep *p)`
- `mw_read_rep` (function) [`src/mse_wire.c:73`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/mse_wire.c#L73) `int mw_read_rep(mw_io r, void *ctx, mw_rep *p)`

## src/msg_port.c
Depends on: [`include/msg_port.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/msg_port.h)
- `mp_init` (function) [`src/msg_port.c:9`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L9) `void mp_init(mp_table *t)`
- `find` (function) [`src/msg_port.c:13`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L13) `static mp_chan *find(mp_table *t, uint64_t gid)`
- `ok_ref` (function) [`src/msg_port.c:19`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L19) `static int ok_ref(uint64_t gid, int side)`
- `mp_transfer` (function) [`src/msg_port.c:23`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L23) `int mp_transfer(mp_table *t, uint32_t from, uint32_t to, uint64_t gid, int side)`
- `mp_route` (function) [`src/msg_port.c:39`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L39) `int mp_route(const mp_table *t, uint32_t from, uint64_t gid, int side, uint32_t *dest)`
- `mp_close` (function) [`src/msg_port.c:47`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L47) `void mp_close(mp_table *t, uint32_t from, uint64_t gid, int side)`
- `mp_gone` (function) [`src/msg_port.c:53`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L53) `void mp_gone(mp_table *t, uint32_t uid)`
- `mp_parse` (function) [`src/msg_port.c:60`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/msg_port.c#L60) `int mp_parse(const char *s, size_t n, mp_ref *out, size_t cap)`

## src/nav_token.c
Depends on: [`include/nav_token.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/nav_token.h)
- `nt_new` (function) [`src/nav_token.c:16`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L16) `nt_token *nt_new(void)`
- `nt_ref` (function) [`src/nav_token.c:26`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L26) `nt_token *nt_ref(nt_token *t)`
- `nt_unref` (function) [`src/nav_token.c:31`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L31) `void nt_unref(nt_token **tp)`
- `nt_cancel` (function) [`src/nav_token.c:38`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L38) `void nt_cancel(nt_token *t)`
- `nt_cancelled` (function) [`src/nav_token.c:42`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L42) `int nt_cancelled(const nt_token *t)`
- `nt_set_foreground` (function) [`src/nav_token.c:47`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L47) `void nt_set_foreground(nt_token *t, int on)`
- `nt_foreground` (function) [`src/nav_token.c:51`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L51) `int nt_foreground(const nt_token *t)`
- `nt_id` (function) [`src/nav_token.c:56`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L56) `uint64_t nt_id(const nt_token *t)`
- `nt_route` (function) [`src/nav_token.c:58`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/nav_token.c#L58) `nt_route_kind nt_route(const nt_token *job, const nt_token *active, nt_token *const *parked,
    ...`

## src/net_guard.c
Depends on: [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/net_guard.h)
- `ng_v4_is_private` (function) [`src/net_guard.c:12`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L12) `static int ng_v4_is_private(const unsigned char o[NG_V4_LEN])`
- `ng_seg` (function) [`src/net_guard.c:29`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L29) `static unsigned ng_seg(const unsigned char a[NG_V6_LEN], int i)`
- `ng_v6_is_private` (function) [`src/net_guard.c:33`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L33) `static int ng_v6_is_private(const unsigned char a[NG_V6_LEN])`
- `decides` (function) [`src/net_guard.c:40`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L40) `* IPv4 decides (:: and ::1 embed 0.0.0.0 and 0.0.0.1, both in 0/8). */ if (head_zero && (s[5] == 0 || s[5] ==...`
- `ng_addr_is_private` (function) [`src/net_guard.c:63`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L63) `int ng_addr_is_private(int family, const unsigned char *addr, size_t len)`
- `ng_parse` (function) [`src/net_guard.c:71`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L71) `static int ng_parse(const char *text, int *family, unsigned char out[NG_V6_LEN])` -- if (s[0] == 0x2001 && s[1] == 0x0db8) return 1;              /* documentation if (s[0] == 0x3fff && (s[1] & 0xf000)...
- `ng_text_is_private` (function) [`src/net_guard.c:84`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L84) `int ng_text_is_private(const char *ip_text)`
- `ng_host_is_ip` (function) [`src/net_guard.c:91`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L91) `int ng_host_is_ip(const char *host)`
- `ng_ci_eq` (function) [`src/net_guard.c:97`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L97) `static int ng_ci_eq(const char *a, const char *b, size_t n)`
- `ng_host_is_local` (function) [`src/net_guard.c:107`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L107) `int ng_host_is_local(const char *host)`
- `ng_decide` (function) [`src/net_guard.c:121`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_guard.c#L121) `ng_verdict ng_decide(const ng_request *r, int peer_private)`

## src/net_realm.c
Depends on: [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/net_realm.h)
- `lower` (function) [`src/net_realm.c:17`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L17) `static char lower(char c)`
- `ends_with_realm` (function) [`src/net_realm.c:23`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L23) `static int ends_with_realm(const char *host, size_t n, const char *suffix)` -- True if the lowercased host (length n) ends with ".suffix" AND has at least one * non-empty label before the dot....
- `nr_classify_host` (function) [`src/net_realm.c:34`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L34) `nr_realm nr_classify_host(const char *host)`
- `host_of` (function) [`src/net_realm.c:52`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L52) `static int host_of(const char *url, char *out, size_t out_size)` -- Extracts the host of scheme://host[:port][/...] into out (lowercased not required * here; nr_classify_host lowercases).
- `nr_classify_url` (function) [`src/net_realm.c:68`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L68) `nr_realm nr_classify_url(const char *url)`
- `nr_route_for` (function) [`src/net_realm.c:74`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L74) `nr_route nr_route_for(const char *url, nr_config cfg)`
- `nr_realm_allows_http` (function) [`src/net_realm.c:88`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L88) `int nr_realm_allows_http(nr_realm r)`
- `nr_realm_name` (function) [`src/net_realm.c:94`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L94) `const char *nr_realm_name(nr_realm r)`
- `nr_route_name` (function) [`src/net_realm.c:103`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/net_realm.c#L103) `const char *nr_route_name(nr_route r)`

## src/os_sandbox.c
Depends on: [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/os_sandbox.h)
- `os_decoder_soft_denies` (function) [`src/os_sandbox.c:63`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L63) `int os_decoder_soft_denies(long syscall_nr)`
- `os_policy_allows` (function) [`src/os_sandbox.c:69`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L69) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:76`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L76) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:82`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L82) `int os_prot_allowed(long syscall_nr, unsigned long prot)` -- W^X mirror: mmap/mprotect keep their membership but lose any request that asks * for executable memory.
- `os_no_dump` (function) [`src/os_sandbox.c:92`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L92) `os_status os_no_dump(void)` -- Anti-dump defense in depth: undumpable + no core file, so neither a crash nor a foreign ptrace can exfiltrate worker...
- `os_cap_memory` (function) [`src/os_sandbox.c:110`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L110) `os_status os_cap_memory(size_t bytes)` -- under a pre-existing lower hard cap, so its failure is non-fatal. struct rlimit rl = { .rlim_cur = 0, .rlim_max = 0...
- `excluded` (function) [`src/os_sandbox.c:129`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L129) `* intentionally excluded (they need /proc remounting and a post-unshare fork). */
int os_namespac...`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:134`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L134) `os_status os_isolate_namespaces(void)`
- `os_policy_allows` (function) [`src/os_sandbox.c:146`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L146) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:147`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L147) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:148`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L148) `int os_prot_allowed(long syscall_nr, unsigned long prot)`
- `os_no_dump` (function) [`src/os_sandbox.c:151`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L151) `os_status os_no_dump(void)`
- `os_cap_memory` (function) [`src/os_sandbox.c:152`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L152) `os_status os_cap_memory(size_t bytes)`
- `os_harden` (function) [`src/os_sandbox.c:154`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L154) `os_status os_harden(os_violation action)`
- `os_harden_decoder` (function) [`src/os_sandbox.c:155`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L155) `os_status os_harden_decoder(void)`
- `os_namespace_flags` (function) [`src/os_sandbox.c:157`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L157) `int os_namespace_flags(void)`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:158`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L158) `os_status os_isolate_namespaces(void)`
- `os_helper_denies` (function) [`src/os_sandbox.c:159`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L159) `int os_helper_denies(long syscall_nr)`
- `os_helper_harden` (function) [`src/os_sandbox.c:160`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L160) `os_status os_helper_harden(void)`
- `harden_filter` (function) [`src/os_sandbox.c:189`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L189) `static os_status harden_filter(os_violation action, int soft_open)`
- `number` (function) [`src/os_sandbox.c:201`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L201) `* number (x32/i386 on x86_64, AArch32 on aarch64). */ prog[n++] = (struct sock_filter)BPF_STMT(BPF_LD | BPF_W |...`
- `headroom` (function) [`src/os_sandbox.c:256`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L256) `* wide headroom (room for ~125 allowed syscalls). */ prog[at_mmap].jt = (unsigned char)(prot_check - (at_mmap + 1));`
- `os_harden` (function) [`src/os_sandbox.c:269`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L269) `os_status os_harden(os_violation action)`
- `os_harden_decoder` (function) [`src/os_sandbox.c:271`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L271) `os_status os_harden_decoder(void)`
- `os_helper_denies` (function) [`src/os_sandbox.c:291`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L291) `int os_helper_denies(long syscall_nr)`
- `os_helper_harden` (function) [`src/os_sandbox.c:297`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L297) `os_status os_helper_harden(void)`
- `os_helper_denies` (function) [`src/os_sandbox.c:329`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L329) `int os_helper_denies(long syscall_nr)`
- `os_helper_harden` (function) [`src/os_sandbox.c:330`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L330) `os_status os_helper_harden(void)`
- `os_harden_decoder` (function) [`src/os_sandbox.c:336`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L336) `os_status os_harden_decoder(void)`
- `ll_create_ruleset` (function) [`src/os_sandbox.c:354`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L354) `static long ll_create_ruleset(const struct landlock_ruleset_attr *attr,
                         ...`
- `ll_add_rule` (function) [`src/os_sandbox.c:359`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L359) `static long ll_add_rule(int fd, enum landlock_rule_type type,
                        const void ...`
- `ll_restrict_self` (function) [`src/os_sandbox.c:364`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L364) `static long ll_restrict_self(int fd, uint32_t flags)`
- `ll_handled` (function) [`src/os_sandbox.c:380`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L380) `static uint64_t ll_handled(int abi)` -- The set of FS rights the ruleset handles, masked to what this ABI supports so * landlock_create_ruleset does not...
- `ll_read_access` (function) [`src/os_sandbox.c:394`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L394) `static uint64_t ll_read_access(uint64_t handled)`
- `ll_file_access` (function) [`src/os_sandbox.c:400`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L400) `static uint64_t ll_file_access(uint64_t handled)`
- `os_landlock_abi` (function) [`src/os_sandbox.c:411`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L411) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:417`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L417) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`
- `fields` (function) [`src/os_sandbox.c:429`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L429) `* long as the unknown trailing fields (net/scoped) are zero, which they are. */ int rfd =...`
- `os_landlock_abi` (function) [`src/os_sandbox.c:460`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L460) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:461`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/os_sandbox.c#L461) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`


Next: [API_p16.md](Agent-API_p16)
