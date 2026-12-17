# API (page 19 of 20)
Previous: [API_p18.md](Agent-API_p18)

## src/tab_parent.c
Depends on: [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/gl_wire.h), [`include/gpu_proc.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/gpu_proc.h), [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_internal.h)
- `tab_async_join` (function) [`src/tab_parent.c:21`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L21) `static void tab_async_join(tab *t);`
- `tab_batch_run_stable` (function) [`src/tab_parent.c:28`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L28) `static int tab_batch_run_stable(void *vn, const sqb_req *rq, sqb_res *out)`
- `tab_batch_run` (function) [`src/tab_parent.c:36`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L36) `static int tab_batch_run(void *vt, const sqb_req *rq, sqb_res *out)`
- `tab_batch` (function) [`src/tab_parent.c:46`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L46) `static sqb *tab_batch(tab *t)` -- The batch, created on first use: with a stable fetcher it owns a copy of the pair and its * requests may be...
- `tab_submit_async` (function) [`src/tab_parent.c:69`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L69) `static int tab_submit_async(tab *t, int net_granted, int css_granted)` -- TAG_SUBREQ_ASYNC: reads and gates the frame like tab_serve_subreq, then starts the fetch on a batch thread and goes...
- `tab_serve_netwait` (function) [`src/tab_parent.c:95`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L95) `static int tab_serve_netwait(tab *t)` -- TAG_NETWAIT [wait_ms:uint32]: waits up to wait_ms (everything, without a stable fetcher) and writes [k:uint32] plus...
- `tab_serve_media` (function) [`src/tab_parent.c:126`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L126) `static int tab_serve_media(tab *t, int net_granted)` -- TAG_MEDIA: decodes the worker's media bytes only on a load the parent granted network to and * with a decoder...
- `tab_serve_gl` (function) [`src/tab_parent.c:148`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L148) `static int tab_serve_gl(tab *t, int net_granted)` -- TAG_GL: a WebGL command stream, run in this tab's GPU process only on a load the parent granted network to...
- `fd_read_io` (function) [`src/tab_parent.c:174`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L174) `static int fd_read_io(void *c, void *buf, size_t n)`
- `tab_serve_mse` (function) [`src/tab_parent.c:177`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L177) `static int tab_serve_mse(tab *t, int net_granted)` -- if (t->in_op) t->op_net_us += (int64_t)(f1.tv_sec - f0.tv_sec) * 1000000 + (f1.tv_nsec - f0.tv_nsec) / 1000; } }...
- `tab_take_preview` (function) [`src/tab_parent.c:188`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L188) `static int tab_take_preview(tab *t)`
- `tab_serve_tag` (function) [`src/tab_parent.c:203`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L203) `static int tab_serve_tag(tab *t, uint8_t tag, int net_granted, int css_granted)` -- Serves the frame kinds the worker may send while it runs: 1 = served, 0 = not a subrequest * tag, -1 = pipe/protocol...
- `tab_batch_discard` (function) [`src/tab_parent.c:215`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L215) `static void tab_batch_discard(tab *t)` -- Serves the frame kinds the worker may send while it runs: 1 = served, 0 = not a subrequest * tag, -1 = pipe/protocol...
- `hist_ops_free` (function) [`src/tab_parent.c:223`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L223) `static void hist_ops_free(tab_hist_op *ops, size_t n)`
- `is_activation_event` (function) [`src/tab_parent.c:288`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L288) `static int is_activation_event(const char *type)` -- HTML 6.4.2 activation-triggering input events: only these let a page open a * window.
- `open_urls_free` (function) [`src/tab_parent.c:297`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L297) `static void open_urls_free(char **u, size_t n)`
- `read_opens` (function) [`src/tab_parent.c:308`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L308) `static tab_status read_opens(tab *t, const char *page_url, int gesture,
                         ...` -- Reads the window.open block (see write_opens): "token\turl" lines.
- `ws_ops_free` (function) [`src/tab_parent.c:354`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L354) `static void ws_ops_free(tab_ws_op *ops, size_t n)`
- `read_ws` (function) [`src/tab_parent.c:363`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L363) `static tab_status read_ws(tab *t, tab_ws_op **out, size_t *nout)` -- Reads the WebSocket block (see write_ws), bounded by JT_WS_MAX_OPS ops and JT_WS_MAX_BYTES of payload.
- `read_scroll` (function) [`src/tab_parent.c:431`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L431) `static tab_status read_scroll(tab *t, tab_page *out)` -- Reads the scroll block of a response (see write_scroll) into out->scroll / out->scroll_handles.
- `gate_js_nav` (function) [`src/tab_parent.c:461`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L461) `static char *gate_js_nav(const char *page_url, const char *navreq, size_t nlen, int *oom,
       ...` -- Gates a raw JS navigation request against the page URL in the trusted parent (Zero Trust: a compromised worker...
- `tab_load` (function) [`src/tab_parent.c:483`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L483) `tab_status tab_load(tab *t, const char *html, size_t len, tab_page *out)`
- `tab_set_preview` (function) [`src/tab_parent.c:487`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L487) `void tab_set_preview(tab *t, tab_preview_fn fn, void *ctx)`
- `tab_set_cancel` (function) [`src/tab_parent.c:493`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L493) `void tab_set_cancel(tab *t, int (*cancelled)(void *ctx), void *ctx)`
- `wait_reply` (function) [`src/tab_parent.c:498`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L498) `static int wait_reply(tab *t)`
- `tab_load_ex` (function) [`src/tab_parent.c:510`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L510) `tab_status tab_load_ex(tab *t, const char *html, size_t len, int run_js, tab_page *out)`
- `tab_load_full` (function) [`src/tab_parent.c:514`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L514) `tab_status tab_load_full(tab *t, const char *html, size_t len, const char *page_url,
            ...`
- `tab_click` (function) [`src/tab_parent.c:740`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L740) `tab_status tab_click(tab *t, dom_node_id node_id, tab_page *out)`
- `do_click_at` (function) [`src/tab_parent.c:744`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L744) `static tab_status do_click_at(tab *t, dom_node_id node_id, int client_x, int client_y, tab_page *...`
- `tab_click_at` (function) [`src/tab_parent.c:759`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L759) `tab_status tab_click_at(tab *t, dom_node_id node_id, int client_x, int client_y, tab_page *out)`
- `tab_tick` (function) [`src/tab_parent.c:764`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L764) `tab_status tab_tick(tab *t, int elapsed_ms, tab_page *out)`
- `do_submit` (function) [`src/tab_parent.c:774`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L774) `static tab_status do_submit(tab *t, dom_node_id node_id, int *prevented)` -- Dispatches a submit event on the form enclosing node_id.
- `tab_submit` (function) [`src/tab_parent.c:802`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L802) `tab_status tab_submit(tab *t, dom_node_id node_id, int *prevented)`
- `tab_dispatch_event` (function) [`src/tab_parent.c:850`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L850) `tab_status tab_dispatch_event(tab *t, dom_node_id node_id,
                              const ch...`
- `tab_dispatch_mouse` (function) [`src/tab_parent.c:894`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L894) `tab_status tab_dispatch_mouse(tab *t, dom_node_id node_id,
                              const ch...`
- `tab_read_view` (function) [`src/tab_parent.c:904`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L904) `tab_status tab_read_view(tab *t, tab_page *out)` -- Reads the TAG_RESULT + TAG_VIEW response into *out (titles + view + console). * Used by tab_mutation_request...
- `tab_await_result` (function) [`src/tab_parent.c:908`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L908) `static tab_status tab_await_result(tab *t)`
- `tab_await_result_inner` (function) [`src/tab_parent.c:916`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L916) `static tab_status tab_await_result_inner(tab *t)`
- `tab_read_view_ex` (function) [`src/tab_parent.c:925`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L925) `static tab_status tab_read_view_ex(tab *t, tab_page *out, int gesture)`
- `tab_eval` (function) [`src/tab_parent.c:1047`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1047) `tab_status tab_eval(tab *t, const char *js, size_t len, tab_eval_result *out)`
- `tab_decode_image_op` (function) [`src/tab_parent.c:1088`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1088) `static tab_status tab_decode_image_op(tab *t, uint8_t op, const char *bytes, size_t len,
        ...` -- Shared by tab_decode_image and tab_decode_image_data_url: sends `bytes` under opcode `op` and parses the...
- `tab_decode_image` (function) [`src/tab_parent.c:1135`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1135) `tab_status tab_decode_image(tab *t, const uint8_t *bytes, size_t len, tab_image *out)`
- `tab_decode_image_data_url` (function) [`src/tab_parent.c:1142`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1142) `tab_status tab_decode_image_data_url(tab *t, const char *data_url, tab_image *out)`
- `tab_alive` (function) [`src/tab_parent.c:1156`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1156) `int tab_alive(const tab *t)`
- `tab_child_pid` (function) [`src/tab_parent.c:1162`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1162) `pid_t tab_child_pid(const tab *t)`
- `tab_close` (function) [`src/tab_parent.c:1166`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1166) `void tab_close(tab *t)`
- `dispose_main` (function) [`src/tab_parent.c:1189`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1189) `static void *dispose_main(void *arg)`
- `tab_dispose` (function) [`src/tab_parent.c:1191`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1191) `void tab_dispose(tab *t)`
- `tab_page_free` (function) [`src/tab_parent.c:1199`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1199) `void tab_page_free(tab_page *p)`
- `tab_eval_result_free` (function) [`src/tab_parent.c:1235`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1235) `void tab_eval_result_free(tab_eval_result *r)`
- `tab_image_free` (function) [`src/tab_parent.c:1244`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1244) `void tab_image_free(tab_image *img)`
- `tab_geometry_send` (function) [`src/tab_parent.c:1256`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1256) `static tab_status tab_geometry_send(tab *t, const int32_t *buf, size_t words)` -- Writes one encoded geometry table and waits for its acknowledgement (serving any network the * observer callbacks it...
- `tab_write_full` (function) [`src/tab_parent.c:1261`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1261) `&& tab_write_full(t->req_fd, &words, sizeof words) == 0 && tab_write_full(t->req_fd, buf, words * sizeof *buf) == 0);`
- `geometry_encode` (function) [`src/tab_parent.c:1274`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1274) `static int32_t *geometry_encode(const jg_table *g, size_t *words_out)`
- `tab_set_geometry` (function) [`src/tab_parent.c:1284`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1284) `tab_status tab_set_geometry(tab *t, const jg_table *g)`
- `job_discard` (function) [`src/tab_parent.c:1298`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1298) `static void job_discard(tab *t)`
- `tab_async_sync` (function) [`src/tab_parent.c:1311`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1311) `static void tab_async_sync(tab *t)` -- Waits for a running job and DISCARDS its result: any other worker call is about to change * the page, so the...
- `deliver_input` (function) [`src/tab_parent.c:1333`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1333) `static tab_status deliver_input(tab *t, const iq_item *in, tab_page *out)` -- One queued event, on the job's thread.
- `job_main` (function) [`src/tab_parent.c:1351`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1351) `static void *job_main(void *arg)`
- `tab_async_fd` (function) [`src/tab_parent.c:1370`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1370) `int tab_async_fd(tab *t)`
- `tab_async_busy` (function) [`src/tab_parent.c:1379`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1379) `int tab_async_busy(const tab *t)`
- `tab_async_done` (function) [`src/tab_parent.c:1383`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1383) `int tab_async_done(const tab *t)`
- `job_start` (function) [`src/tab_parent.c:1390`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1390) `static tab_status job_start(tab *t)`
- `tab_tick_async` (function) [`src/tab_parent.c:1403`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1403) `tab_status tab_tick_async(tab *t, int elapsed_ms)`
- `tab_input_async` (function) [`src/tab_parent.c:1413`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1413) `tab_status tab_input_async(tab *t, iq_item *in)`
- `tab_geometry_async` (function) [`src/tab_parent.c:1428`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1428) `tab_status tab_geometry_async(tab *t, const jg_table *g)`
- `tab_async_finish` (function) [`src/tab_parent.c:1443`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1443) `tab_status tab_async_finish(tab *t, tab_page *out, tab_status *job_status, int *was_tick)`
- `tab_popstate` (function) [`src/tab_parent.c:1465`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1465) `tab_status tab_popstate(tab *t, int index, tab_page *out)`
- `do_ws_event` (function) [`src/tab_parent.c:1472`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1472) `static tab_status do_ws_event(tab *t, int id, int kind, int code, const char *data, size_t len,
 ...`
- `tab_ws_event` (function) [`src/tab_parent.c:1491`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1491) `tab_status tab_ws_event(tab *t, int id, int kind, int code, const char *data, size_t len,
       ...`
- `tab_set_storage` (function) [`src/tab_parent.c:1497`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1497) `void tab_set_storage(tab *t, const char *blob, size_t len)`
- `tab_anchor_free` (function) [`src/tab_parent.c:1510`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1510) `void tab_anchor_free(tab_anchor *a)`
- `tab_anchor_query` (function) [`src/tab_parent.c:1516`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1516) `tab_status tab_anchor_query(tab *t, const char *fragment, const char *push_url,
                 ...`
- `tab_anchor_query_ex` (function) [`src/tab_parent.c:1521`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tab_parent.c#L1521) `tab_status tab_anchor_query_ex(tab *t, const char *fragment, const char *push_url,
              ...`

## src/table_layout.c
Depends on: [`include/table_layout.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/table_layout.h)
- `tl_spread` (function) [`src/table_layout.c:14`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/table_layout.c#L14) `static void tl_spread(double *w, const double *weight, size_t c0, size_t c1, double extra)` -- A width from the caller: non-finite or negative reads as 0, and anything past TL_WIDTH_MAX * is capped so sums over...
- `tl_measure` (function) [`src/table_layout.c:23`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/table_layout.c#L23) `static void tl_measure(const tl_cell *cells, size_t n, size_t ncols, double gap,
                ...` -- if (!isfinite(v) || v <= 0.0) return 0.0; return (v > TL_WIDTH_MAX) ?
- `tl_intrinsic` (function) [`src/table_layout.c:78`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/table_layout.c#L78) `void tl_intrinsic(const tl_cell *cells, size_t n, size_t ncols, double gap,
                  dou...`
- `tl_distribute` (function) [`src/table_layout.c:98`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/table_layout.c#L98) `static void tl_distribute(const double *minw, const double *maxw, const int *sized,
             ...` -- Shares `used` px among the columns with take[c] != 0 (CSS 2.1 17.5.2.2, css-tables-3 3.9): above the sum of their...
- `tl_columns` (function) [`src/table_layout.c:134`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/table_layout.c#L134) `double tl_columns(const tl_cell *cells, size_t n, size_t ncols, double gap,
                  dou...`

## src/text_case.c
Depends on: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/css.h), [`include/text_case.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/text_case.h)
- `pair_parity` (function) [`src/text_case.c:8`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L8) `static int pair_parity(uint32_t cp)` -- Latin Extended-A and the Cyrillic historic block pair letters on adjacent code points, uppercase first.
- `tc_upper` (function) [`src/text_case.c:18`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L18) `uint32_t tc_upper(uint32_t cp)`
- `tc_lower` (function) [`src/text_case.c:37`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L37) `uint32_t tc_lower(uint32_t cp)`
- `tc_is_lower` (function) [`src/text_case.c:54`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L54) `int tc_is_lower(uint32_t cp)`
- `utf8_decode` (function) [`src/text_case.c:61`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L61) `static size_t utf8_decode(const unsigned char *s, size_t n, uint32_t *cp)` -- Decodes one UTF-8 code point of s[0,n) into *cp.
- `utf8_put` (function) [`src/text_case.c:79`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L79) `static void utf8_put(uint32_t cp, size_t len, unsigned char *out)` -- if ((c >> 5) == 0x6) { if (n < 2 || (s[1] & 0xC0) != 0x80) return 0; cp = ((c & 0x1Fu) << 6) | (s[1] & 0x3Fu)...
- `utf8_len_of` (function) [`src/text_case.c:91`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L91) `static size_t utf8_len_of(uint32_t cp)`
- `tc_transform` (function) [`src/text_case.c:95`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L95) `size_t tc_transform(const char *s, size_t n, int transform, int word_start,
                    c...`
- `tc_smallcaps_runs` (function) [`src/text_case.c:117`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_case.c#L117) `size_t tc_smallcaps_runs(const char *s, size_t n, tc_run *out, size_t cap)`

## src/text_shape.c
Depends on: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/css.h), [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/text_shape.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webfont.h)
- `entry_opsz_for` (function) [`src/text_shape.c:57`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L57) `static int entry_opsz_for(const tsh_entry *e, double px)` -- The optical size a face is set at for a font size of px (CSS Fonts 4 section 8.1, * font-optical-sizing:auto): the...
- `entry_apply_size` (function) [`src/text_shape.c:66`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L66) `static void entry_apply_size(tsh_entry *e, double px)` -- Points the entry's HarfBuzz font at the instance for this size.
- `generic_name` (function) [`src/text_shape.c:93`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L93) `static const char *generic_name(int family)`
- `lib_unref` (function) [`src/text_shape.c:113`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L113) `static void lib_unref(ft_lib *l)`
- `backend_init` (function) [`src/text_shape.c:119`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L119) `static int backend_init(void)`
- `read_font_file` (function) [`src/text_shape.c:139`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L139) `static unsigned char *read_font_file(const char *path, long *out_n)`
- `ft_owned_free` (function) [`src/text_shape.c:161`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L161) `static void ft_owned_free(void *p)`
- `cairo_owning` (function) [`src/text_shape.c:170`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L170) `static cairo_font_face_t *cairo_owning(FT_Face ft, unsigned char *bytes)` -- FT_Face        face; unsigned char *bytes; ft_lib        *lib; } ft_owned; static void ft_owned_free(void *p) {...
- `characters` (function) [`src/text_shape.c:190`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L190) `* hold characters ('-', ':') that the pattern syntax treats specially. */ static int load_entry_file(tsh_entry *e...`
- `load_entry_named` (function) [`src/text_shape.c:193`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L193) `static int load_entry_named(tsh_entry *e, const char *fam, int bold, int italic)`
- `load_entry_file` (function) [`src/text_shape.c:223`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L223) `static int load_entry_file(tsh_entry *e, const char *path, int index)` -- Loads face `index` of the font file at `path` into e (FreeType + cairo + * HarfBuzz over one owned copy of the bytes).
- `load_entry` (function) [`src/text_shape.c:252`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L252) `static int load_entry(tsh_entry *e, int family, int bold, int italic)`
- `get_entry` (function) [`src/text_shape.c:256`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L256) `static tsh_entry *get_entry(int family, int bold, int italic)`
- `web_entry_free` (function) [`src/text_shape.c:284`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L284) `static void web_entry_free(tsh_web *w)`
- `slice` (function) [`src/text_shape.c:294`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L294) `* woff2 slice (spec/webfont.md);`
- `web_magic_ok` (function) [`src/text_shape.c:295`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L295) `static int web_magic_ok(const unsigned char *b, size_t n)` -- True for font programs FreeType parses without new decoders: wOFF/TrueType/ CFF-OpenType (and the mac aliases). wOF2...
- `web_make_entry` (function) [`src/text_shape.c:352`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L352) `static int web_make_entry(tsh_entry *e, const unsigned char *bytes, size_t nbytes, int bold,
    ...`
- `blob` (function) [`src/text_shape.c:371`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L371) `* blob (it shaped every character to .notdef): its face is built over the tables * FreeType already decoded. A bare...`
- `tsh_face_generation` (function) [`src/text_shape.c:407`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L407) `unsigned tsh_face_generation(void)`
- `tsh_webfont_register` (function) [`src/text_shape.c:409`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L409) `int tsh_webfont_register(const char *name,
                         const unsigned char *bytes, s...`
- `tsh_webfont_clear` (function) [`src/text_shape.c:466`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L466) `void tsh_webfont_clear(void)`
- `web_find` (function) [`src/text_shape.c:472`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L472) `static tsh_entry *web_find(unsigned h, int bold, int italic)`
- `entry_free` (function) [`src/text_shape.c:484`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L484) `static void entry_free(tsh_entry *e)`
- `ascii_ieq` (function) [`src/text_shape.c:495`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L495) `static int ascii_ieq(const char *a, const char *b)`
- `tsh_family_is_generic` (function) [`src/text_shape.c:504`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L504) `int tsh_family_is_generic(const char *name)`
- `tsh_pick_from_list` (function) [`src/text_shape.c:516`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L516) `int tsh_pick_from_list(const char *list, tsh_name_resolver resolve, void *ctx,
                  ...`
- `tsh_pick_family` (function) [`src/text_shape.c:537`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L537) `const char *tsh_pick_family(const char *req, const char *const *subs, const int *strong,
        ...`
- `fc_installed` (function) [`src/text_shape.c:550`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L550) `static int fc_installed(const char *name, void *ctx)` -- const char *tsh_pick_family(const char *req, const char *const *subs, const int *strong, size_t n, int...
- `fc_resolve` (function) [`src/text_shape.c:593`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L593) `static int fc_resolve(const char *name, char *out, size_t cap, void *ctx)`
- `local_clear` (function) [`src/text_shape.c:638`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L638) `static void local_clear(void)`
- `lfam_index` (function) [`src/text_shape.c:649`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L649) `static int lfam_index(const char *fam)`
- `tsh_local_handle` (function) [`src/text_shape.c:657`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L657) `int tsh_local_handle(const char *list)`
- `local_entry` (function) [`src/text_shape.c:676`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L676) `static tsh_entry *local_entry(int handle, int bold, int italic)`
- `get_entry_ex` (function) [`src/text_shape.c:696`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L696) `static tsh_entry *get_entry_ex(const tsh_font *f)` -- Entry for a full font selector: a registered @font-face wins over the local bucket stack; a set-but-unregistered...
- `tsh_ready` (function) [`src/text_shape.c:708`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L708) `int tsh_ready(void)`
- `tsh_shape` (function) [`src/text_shape.c:713`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L713) `tsh_status tsh_shape(const tsh_font *f, double px, const char *text, size_t len,
                ...`
- `utf8_next` (function) [`src/text_shape.c:763`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L763) `static unsigned utf8_next(const char *s, size_t n, size_t *len)` -- Decodes one UTF-8 sequence at s[0..n): the code point (U+FFFD for a malformed * sequence) and its byte length (>= 1...
- `is_private_use` (function) [`src/text_shape.c:782`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L782) `static int is_private_use(unsigned cp)` -- if (l > n) l = 1; if (l == 1) { *len = 1; return (c < 0x80) ? c : 0xFFFDu; } unsigned cp = c & (0x7fu >> l); for...
- `rides_previous` (function) [`src/text_shape.c:787`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L787) `static int rides_previous(unsigned cp)` -- cp = (cp << 6) | (u[k] & 0x3fu); } len = l; return cp; } #define TSH_BLANK_GLYPH ((unsigned long)-1) /* Private Use...
- `tsh_segment` (function) [`src/text_shape.c:795`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L795) `int tsh_segment(const char *text, size_t len, tsh_cover_fn cover, void *ctx,
                tsh_...`
- `fb_clear` (function) [`src/text_shape.c:848`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L848) `static void fb_clear(void)`
- `fb_match_covering` (function) [`src/text_shape.c:868`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L868) `static FcPattern *fb_match_covering(FcPattern *pat, FcCharSet *cs)` -- Best fontconfig match for `pat` among the installed fonts that contain every code point of `cs`.
- `fb_entry` (function) [`src/text_shape.c:890`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L890) `static tsh_entry *fb_entry(unsigned cp, int bold)`
- `fb_entry_uncached` (function) [`src/text_shape.c:907`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L907) `static tsh_entry *fb_entry_uncached(unsigned cp, int bold)`
- `cover_cp` (function) [`src/text_shape.c:977`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L977) `static int cover_cp(unsigned cp, void *vctx)` -- cover callback: 0 when the requested face has the glyph (or nothing else * does), else the id of the fallback face...
- `shape_entry` (function) [`src/text_shape.c:991`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L991) `static tsh_status shape_entry(tsh_entry *e, double px, const char *text, size_t len,
            ...` -- static int cover_cp(unsigned cp, void *vctx) { tsh_cover_ctx *c = (tsh_cover_ctx *)vctx; hb_codepoint_t g; if (cp ==...
- `shape_runs` (function) [`src/text_shape.c:1028`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L1028) `static tsh_status shape_runs(cairo_t *cr, const tsh_font *f, double px, double x,
               ...` -- Measures (cr == NULL) or draws [text,len) run by run, each with the face that * has its glyphs.
- `tsh_measure` (function) [`src/text_shape.c:1109`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L1109) `double tsh_measure(const tsh_font *f, double px, const char *text, size_t len)`
- `tsh_draw` (function) [`src/text_shape.c:1144`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L1144) `tsh_status tsh_draw(cairo_t *cr, const tsh_font *f, double px,
                    double x, doub...`
- `tsh_face` (function) [`src/text_shape.c:1151`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L1151) `cairo_font_face_t *tsh_face(const tsh_font *f)`
- `tsh_shutdown` (function) [`src/text_shape.c:1157`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/text_shape.c#L1157) `void tsh_shutdown(void)`

## src/textfield.c
Depends on: [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/textfield.h)
- `whole` (function) [`src/textfield.c:6`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L6) `* the buffer is rejected whole (fail closed), never applied partially.
 */

#include "textfield.h...`
- `tf_clear` (function) [`src/textfield.c:20`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L20) `void tf_clear(tf_field *f)`
- `tf_set` (function) [`src/textfield.c:24`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L24) `tf_status tf_set(tf_field *f, const char *s)`
- `tf_insert` (function) [`src/textfield.c:35`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L35) `tf_status tf_insert(tf_field *f, char c)`
- `tf_backspace` (function) [`src/textfield.c:47`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L47) `void tf_backspace(tf_field *f)`
- `tf_delete` (function) [`src/textfield.c:55`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L55) `void tf_delete(tf_field *f)`
- `tf_move` (function) [`src/textfield.c:62`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L62) `void tf_move(tf_field *f, long delta)`
- `tf_home` (function) [`src/textfield.c:73`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L73) `void tf_home(tf_field *f)`
- `tf_end` (function) [`src/textfield.c:78`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L78) `void tf_end(tf_field *f)`
- `tf_text` (function) [`src/textfield.c:83`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L83) `const char *tf_text(const tf_field *f)`
- `tf_len` (function) [`src/textfield.c:87`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L87) `size_t tf_len(const tf_field *f)`
- `tf_cursor` (function) [`src/textfield.c:91`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/textfield.c#L91) `size_t tf_cursor(const tf_field *f)`

## src/tls_impersonate.c
Depends on: [`include/tls_impersonate.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/tls_impersonate.h)
- `ti_should_impersonate` (function) [`src/tls_impersonate.c:18`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L18) `int ti_should_impersonate(int host_in_allowlist, int host_js_enabled,
                          i...`
- `bounded_len` (function) [`src/tls_impersonate.c:25`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L25) `static size_t bounded_len(const char *s, size_t max)`
- `put_u8` (function) [`src/tls_impersonate.c:35`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L35) `static void put_u8(ti_wr *w, uint8_t v)`
- `put_u32` (function) [`src/tls_impersonate.c:40`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L40) `static void put_u32(ti_wr *w, uint32_t v)`
- `put_u64` (function) [`src/tls_impersonate.c:48`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L48) `static void put_u64(ti_wr *w, uint64_t v)`
- `put_blob` (function) [`src/tls_impersonate.c:53`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L53) `static void put_blob(ti_wr *w, const uint8_t *b, size_t n)`
- `get_u8` (function) [`src/tls_impersonate.c:65`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L65) `static uint8_t get_u8(ti_rd *r)`
- `get_u32` (function) [`src/tls_impersonate.c:70`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L70) `static uint32_t get_u32(ti_rd *r)`
- `get_u64` (function) [`src/tls_impersonate.c:80`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L80) `static uint64_t get_u64(ti_rd *r)`
- `get_bytes` (function) [`src/tls_impersonate.c:89`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L89) `static void get_bytes(ti_rd *r, size_t cap, uint8_t **out, size_t *out_len)` -- | ((uint32_t)r->p[r->off + 3] << 24); r->off += 4; return v; } static uint64_t get_u64(ti_rd *r) { if (r->err ||...
- `get_str` (function) [`src/tls_impersonate.c:103`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L103) `static char *get_str(ti_rd *r, size_t cap)` -- static void get_bytes(ti_rd *r, size_t cap, uint8_t **out, size_t *out_len) { out = NULL; *out_len = 0; uint32_t n =...
- `valid_profile` (function) [`src/tls_impersonate.c:116`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L116) `static int valid_profile(int p)`
- `ti_encode_req` (function) [`src/tls_impersonate.c:122`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L122) `size_t ti_encode_req(const ti_req *r, uint8_t *out, size_t out_cap)`
- `ti_decode_req` (function) [`src/tls_impersonate.c:140`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L140) `int ti_decode_req(const uint8_t *in, size_t len, ti_req *out)`
- `ti_req_free` (function) [`src/tls_impersonate.c:166`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L166) `void ti_req_free(ti_req *r)`
- `ti_encode_resp` (function) [`src/tls_impersonate.c:177`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L177) `size_t ti_encode_resp(const ti_resp *r, uint8_t *out, size_t out_cap)`
- `ti_decode_resp` (function) [`src/tls_impersonate.c:196`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L196) `int ti_decode_resp(const uint8_t *in, size_t len, ti_resp *out)`
- `ti_resp_free` (function) [`src/tls_impersonate.c:230`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/tls_impersonate.c#L230) `void ti_resp_free(ti_resp *r)`

## src/ui_layout.c
Depends on: [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/ui.h)
- `layout_push` (function) [`src/ui_layout.c:13`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/ui_layout.c#L13) `static int layout_push(ui_layout *lay, size_t offset, size_t len)`
- `ui_wrap_text` (function) [`src/ui_layout.c:27`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/ui_layout.c#L27) `ui_status ui_wrap_text(const char *text, size_t len, size_t max_cols, ui_layout *out)`
- `ui_layout_free` (function) [`src/ui_layout.c:91`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/ui_layout.c#L91) `void ui_layout_free(ui_layout *lay)`
- `ui_clamp_scroll` (function) [`src/ui_layout.c:99`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/ui_layout.c#L99) `size_t ui_clamp_scroll(size_t desired, size_t total_lines, size_t viewport_lines)`

## src/url.c
Depends on: [`include/url.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/url.h)
- `ci_prefix` (function) [`src/url.c:20`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L20) `static int ci_prefix(const char *haystack, const char *prefix)` -- produced; every assembly is bounded and reports overflow rather than truncate.  #define _POSIX_C_SOURCE 200809L...
- `copy_checked` (function) [`src/url.c:32`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L32) `static int copy_checked(char *out, size_t outsz, const char *src)` -- /* Case-insensitive: does haystack start with prefix? static int ci_prefix(const char *haystack, const char *prefix)...
- `cat_checked` (function) [`src/url.c:40`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L40) `static int cat_checked(char *out, size_t outsz, const char *src)` -- +haystack; ++prefix; } return 1; } /* Bounded copy: out gets src (NUL-terminated).
- `ncat_checked` (function) [`src/url.c:49`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L49) `static int ncat_checked(char *out, size_t outsz, const char *src, size_t n)` -- memcpy(out, src, n + 1); return 0; } /* Bounded append: out += src.
- `url_has_scheme` (function) [`src/url.c:59`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L59) `int url_has_scheme(const char *s)`
- `url_is_https` (function) [`src/url.c:73`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L73) `int url_is_https(const char *s)`
- `url_validate_https` (function) [`src/url.c:80`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L80) `url_status url_validate_https(const char *url)`
- `url_authority_len` (function) [`src/url.c:91`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L91) `size_t url_authority_len(const char *url)`
- `out_pop_segment` (function) [`src/url.c:102`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L102) `static void out_pop_segment(char *out, size_t *olen)` -- RFC 3986 3.2: the authority ends at the first '/', '?' or '#'.
- `url_remove_dot_segments` (function) [`src/url.c:109`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L109) `url_status url_remove_dot_segments(const char *path, char *out, size_t outsz)`
- `dir_len` (function) [`src/url.c:159`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L159) `static size_t dir_len(const char *base)` -- Length of base up to and including the last path '/', ignoring query/fragment. * If the path carries no slash...
- `url_resolve_https` (function) [`src/url.c:170`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L170) `url_status url_resolve_https(const char *base, const char *ref,
                             char...`
- `is_space` (function) [`src/url.c:218`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L218) `static int is_space(int c)`
- `is_unreserved` (function) [`src/url.c:222`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L222) `static int is_unreserved(int c)`
- `append_query_encoded` (function) [`src/url.c:229`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L229) `static int append_query_encoded(char *out, size_t outsz, const char *src)` -- Percent-encodes src into a query value appended to out (space -> '+', every * non-unreserved byte -> %XX).
- `assumed` (function) [`src/url.c:254`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L254) `* assumed (the caller already routed whitespace to search). */
static int looks_like_host(const c...`
- `build_search` (function) [`src/url.c:303`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L303) `static url_status build_search(const char *query, char *out, size_t outsz)`
- `url_omnibox` (function) [`src/url.c:309`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L309) `url_status url_omnibox(const char *input, url_omni_kind *kind, char *out, size_t outsz)`
- `host_equals` (function) [`src/url.c:378`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L378) `static int host_equals(const url_parts *p, const char *want)` -- Any remaining explicit scheme is never executed nor downgraded: search for it * (so "javascript:...", "file:..."...
- `query_find_q` (function) [`src/url.c:393`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L393) `static const char *query_find_q(const char *search, size_t len, size_t *vlen)` -- Returns a pointer to the value of the "q" parameter within a "?a=b&q=v&..." search span, with its length in *vlen...
- `url_search_rewrite` (function) [`src/url.c:411`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L411) `url_status url_search_rewrite(const char *url, char *out, size_t outsz)`
- `url_extract_userinfo` (function) [`src/url.c:431`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L431) `url_status url_extract_userinfo(const char *url, char *out, size_t outsz,
                       ...`
- `url_is_file` (function) [`src/url.c:525`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L525) `int url_is_file(const char *s)`
- `url_file_path` (function) [`src/url.c:531`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L531) `const char *url_file_path(const char *s)`
- `url_resolve_file` (function) [`src/url.c:535`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L535) `url_status url_resolve_file(const char *base, const char *ref, char *out, size_t outsz)`
- `url_split` (function) [`src/url.c:584`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L584) `url_status url_split(const char *url, url_parts *out)`
- `copy_bounded` (function) [`src/url.c:645`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L645) `static url_status copy_bounded(char *out, size_t outsz, const char *a, size_t alen,
             ...`
- `url_history_target` (function) [`src/url.c:654`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L654) `url_status url_history_target(const char *base, const char *ref, char *out, size_t outsz)`
- `url_split_location` (function) [`src/url.c:688`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L688) `url_status url_split_location(const char *url, url_parts *out)`
- `url_is_extension` (function) [`src/url.c:718`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L718) `int url_is_extension(const char *s)`
- `url_resolve_extension` (function) [`src/url.c:725`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url.c#L725) `url_status url_resolve_extension(const char *base, const char *ref, char *out, size_t outsz)`

## src/url_whatwg.c
Depends on: [`include/url.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/url.h), [`include/url_whatwg.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/url_whatwg.h)
- `put` (function) [`src/url_whatwg.c:16`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L16) `static void put(sink *k, const char *d, size_t n)`
- `sink_cb` (function) [`src/url_whatwg.c:31`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L31) `static lxb_status_t sink_cb(const lxb_char_t *data, size_t len, void *ctx)`
- `is_hex` (function) [`src/url_whatwg.c:46`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L46) `static int is_hex(char c)`
- `lone_percent` (function) [`src/url_whatwg.c:50`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L50) `static int lone_percent(const char *s, size_t n, size_t i)`
- `has_lone` (function) [`src/url_whatwg.c:54`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L54) `static int has_lone(const char *s, size_t n)`
- `contains` (function) [`src/url_whatwg.c:60`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L60) `static int contains(const char *s, size_t n, const char *pat, size_t pn)`
- `mark_pick` (function) [`src/url_whatwg.c:67`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L67) `static int mark_pick(mark *m, const char *a, size_t an, const char *b, size_t bn)` -- static int has_lone(const char *s, size_t n) { for (size_t i = 0; i < n; ++i) if (lone_percent(s, n, i)) return 1...
- `marked` (function) [`src/url_whatwg.c:86`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L86) `static char *marked(const mark *m, const char *s, size_t n, size_t *out_n)` -- const unsigned char u[3] = { 0xEE, 0x80, (unsigned char)(0x80u + k) }; for (int i = 0; i < 3; ++i) { m->raw[i] =...
- `unmark` (function) [`src/url_whatwg.c:100`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L100) `static void unmark(const mark *m, sink *k)`
- `valid_utf8` (function) [`src/url_whatwg.c:113`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L113) `static int valid_utf8(const char *s, size_t n)` -- static void unmark(const mark *m, sink *k) { if (m == NULL || m->raw[0] == 0 || k->s == NULL) return; size_t w = 0...
- `emit` (function) [`src/url_whatwg.c:128`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L128) `static int emit(sink *k, const mark *m, uw_span *out)`
- `has_tuple_origin` (function) [`src/url_whatwg.c:136`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L136) `static int has_tuple_origin(const uw_span *proto)`
- `origin_of` (function) [`src/url_whatwg.c:143`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L143) `static int origin_of(uw_url *u, int nested)`
- `fill` (function) [`src/url_whatwg.c:164`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L164) `static uw_status fill(const lxb_url_t *url, const mark *m, uw_url *out)` -- } else { uw_url in; const uw_span *path = &u->part[UW_PATHNAME]; if (!nested && strcmp(p->s, "blob:") == 0 &&...
- `parser_open` (function) [`src/url_whatwg.c:200`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L200) `static lxb_url_parser_t *parser_open(void)`
- `parser_close` (function) [`src/url_whatwg.c:206`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L206) `static void parser_close(lxb_url_parser_t *p)`
- `uw_parse` (function) [`src/url_whatwg.c:212`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L212) `uw_status uw_parse(const char *in, size_t in_len, const char *base, size_t base_len, uw_url *out)`
- `uw_set` (function) [`src/url_whatwg.c:241`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L241) `uw_status uw_set(uw_url *u, uw_part part, const char *v, size_t n)`
- `uw_free` (function) [`src/url_whatwg.c:292`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/url_whatwg.c#L292) `void uw_free(uw_url *u)`

## src/video_controls.c
Depends on: [`include/video_controls.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/video_controls.h)
- `finite4` (function) [`src/video_controls.c:7`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L7) `static int finite4(double a, double b, double c, double d)`
- `in_rect` (function) [`src/video_controls.c:11`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L11) `static int in_rect(const vcl_rect *r, double px, double py)`
- `vcl_layout` (function) [`src/video_controls.c:15`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L15) `int vcl_layout(double x, double y, double w, double h, vcl_geom *g)`
- `vcl_clamp_frac` (function) [`src/video_controls.c:34`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L34) `double vcl_clamp_frac(double f)`
- `vcl_hit` (function) [`src/video_controls.c:39`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L39) `vcl_hit_kind vcl_hit(const vcl_geom *g, const vcl_rect *video, double px, double py,
            ...`
- `vcl_seg_duration` (function) [`src/video_controls.c:54`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L54) `double vcl_seg_duration(double d)`
- `vcl_total` (function) [`src/video_controls.c:59`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L59) `double vcl_total(const hls_playlist *pl)`
- `vcl_segment_at` (function) [`src/video_controls.c:66`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L66) `size_t vcl_segment_at(const hls_playlist *pl, double t, double *start)`
- `vcl_segment_start` (function) [`src/video_controls.c:82`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L82) `double vcl_segment_start(const hls_playlist *pl, size_t idx)`
- `vcl_position` (function) [`src/video_controls.c:90`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L90) `double vcl_position(double base_s, int64_t pts0_us, int64_t pts_us, double total)`
- `vcl_format_time` (function) [`src/video_controls.c:99`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_controls.c#L99) `size_t vcl_format_time(double seconds, char *buf, size_t cap)`

## src/video_pick.c
Depends on: [`include/video_pick.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/video_pick.h)
- `vpk_first_video` (function) [`src/video_pick.c:15`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_pick.c#L15) `const char *vpk_first_video(const pv_view *v)`
- `vpk_own_player` (function) [`src/video_pick.c:26`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_pick.c#L26) `int vpk_own_player(const pv_view *v)`
- `vpk_for_frame` (function) [`src/video_pick.c:35`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_pick.c#L35) `const char *vpk_for_frame(const pv_view *frame_view, const char *frame_video, const char *top_video)`

## src/video_scan.c
Depends on: [`include/video_scan.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/video_scan.h)
- `vsc_document` (function) [`src/video_scan.c:11`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/video_scan.c#L11) `int vsc_document(const char *body, size_t blen, char *out, size_t outsz)` -- Scans a body buffer for `.m3u8` (HLS) or `.mp4` (progressive) video URLs.

## src/wamr_glue.c
Depends on: [`include/wamr_glue.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/wamr_glue.h)
- `configuration` (function) [`src/wamr_glue.c:3`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L3) `* configuration (WAMR_CFLAGS);`
- `rt_of` (function) [`src/wamr_glue.c:16`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L16) `static wasm_module_inst_t rt_of(struct wasm_instance_t *inst)`
- `wg_set_budget` (function) [`src/wamr_glue.c:20`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L20) `int wg_set_budget(struct wasm_instance_t *inst, int instructions)`
- `wg_memory` (function) [`src/wamr_glue.c:29`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L29) `int wg_memory(struct wasm_instance_t *inst, uint8_t **base, size_t *size)`
- `wg_memory_grow` (function) [`src/wamr_glue.c:42`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L42) `int64_t wg_memory_grow(struct wasm_instance_t *inst, uint32_t delta)`
- `wg_quiet` (function) [`src/wamr_glue.c:53`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L53) `void wg_quiet(void)`
- `wg_prime_stack` (function) [`src/wamr_glue.c:57`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L57) `void wg_prime_stack(void)`
- `wg_malloc` (function) [`src/wamr_glue.c:67`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L67) `static void *wg_malloc(unsigned int size)`
- `memcpy` (function) [`src/wamr_glue.c:71`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L71) `memcpy(p, &(size_t)`
- `wg_free` (function) [`src/wamr_glue.c:76`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L76) `static void wg_free(void *ptr)`
- `wg_realloc` (function) [`src/wamr_glue.c:85`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L85) `static void *wg_realloc(void *ptr, unsigned int size)`
- `memcpy` (function) [`src/wamr_glue.c:94`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L94) `memcpy(q, &(size_t)`
- `wg_engine_new` (function) [`src/wamr_glue.c:99`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L99) `struct wasm_engine_t *wg_engine_new(size_t budget)`
- `wg_heap_used` (function) [`src/wamr_glue.c:109`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/wamr_glue.c#L109) `size_t wg_heap_used(void)`

## src/web_storage.c
Depends on: [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/web_storage.h)
- `get_u32` (function) [`src/web_storage.c:25`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L25) `static uint32_t get_u32(const unsigned char *p)`
- `utf8_ok` (function) [`src/web_storage.c:32`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L32) `static int utf8_ok(const unsigned char *s, size_t n)` -- Well-formed UTF-8, allowing encoded surrogates (WTF-8): a JS string may hold a lone surrogate and rejecting it would...
- `key_cmp` (function) [`src/web_storage.c:56`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L56) `static int key_cmp(const void *a, const void *b)`
- `check` (function) [`src/web_storage.c:65`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L65) `static int check(const char *blob, size_t len, size_t *bytes_out)` -- return 1; } typedef struct key_ref { const unsigned char *p; uint32_t n; } key_ref; static int key_cmp(const void...
- `wst_decode_check` (function) [`src/web_storage.c:101`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L101) `int wst_decode_check(const char *blob, size_t len)`
- `wst_new` (function) [`src/web_storage.c:105`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L105) `wst_db *wst_new(void)`
- `wst_free` (function) [`src/web_storage.c:109`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L109) `void wst_free(wst_db *db)`
- `find` (function) [`src/web_storage.c:118`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L118) `static wst_origin *find(const wst_db *db, const char *origin)`
- `wst_encode` (function) [`src/web_storage.c:125`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L125) `int wst_encode(const wst_db *db, const char *origin, char **out, size_t *len)`
- `wst_replace` (function) [`src/web_storage.c:140`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L140) `int wst_replace(wst_db *db, const char *origin, const char *blob, size_t len)`
- `wst_origin_bytes` (function) [`src/web_storage.c:175`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L175) `size_t wst_origin_bytes(const wst_db *db, const char *origin)`
- `wst_foreach` (function) [`src/web_storage.c:181`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L181) `int wst_foreach(const char *blob, size_t len,
                void (*fn)(void *ctx, const char *k...`
- `put_u32` (function) [`src/web_storage.c:201`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L201) `static void put_u32(char *b, uint32_t v)`
- `wst_pack` (function) [`src/web_storage.c:206`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/web_storage.c#L206) `int wst_pack(const char *const *keys, const size_t *klens,
             const char *const *vals, ...`

## src/webcaps.c
Depends on: [`include/webcaps.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webcaps.h)
- `wc_safe` (function) [`src/webcaps.c:12`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcaps.c#L12) `wc_caps wc_safe(void)`
- `wc_derive` (function) [`src/webcaps.c:17`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcaps.c#L17) `wc_caps wc_derive(wc_input in)`
- `wc_from_flags` (function) [`src/webcaps.c:46`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcaps.c#L46) `wc_caps wc_from_flags(bool js, bool css, bool images)`
- `wc_render_caps` (function) [`src/webcaps.c:57`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcaps.c#L57) `rdp_caps wc_render_caps(wc_caps c)`
- `wc_tick_quota` (function) [`src/webcaps.c:64`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcaps.c#L64) `int wc_tick_quota(const wc_caps *c)`

## src/webcrypto.c
Depends on: [`include/webcrypto.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webcrypto.h)
- `wcr_scalar_len` (function) [`src/webcrypto.c:21`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L21) `size_t wcr_scalar_len(wcr_curve c)`
- `wcr_point_len` (function) [`src/webcrypto.c:22`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L22) `size_t wcr_point_len(wcr_curve c)`
- `wcr_hash_len` (function) [`src/webcrypto.c:23`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L23) `size_t wcr_hash_len(wcr_hash h)`
- `wcr_random` (function) [`src/webcrypto.c:25`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L25) `int wcr_random(uint8_t *out, size_t n)`
- `ec_key` (function) [`src/webcrypto.c:31`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L31) `static EVP_PKEY *ec_key(wcr_curve c, const uint8_t *d, const uint8_t *q)` -- static const size_t SCALAR[WCR_CURVE_COUNT] = { 32, 48, 66 }; static const char *const HASH_NAME[WCR_HASH_COUNT] = {...
- `ec_parts` (function) [`src/webcrypto.c:60`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L60) `static int ec_parts(EVP_PKEY *pkey, wcr_curve c, uint8_t *d, uint8_t *q)` -- OSSL_PARAM_free(params); OSSL_PARAM_BLD_free(b); BN_clear_free(bn); EVP_PKEY_CTX_free(ctx); if (pkey == NULL) return...
- `curve_of` (function) [`src/webcrypto.c:76`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L76) `static wcr_curve curve_of(EVP_PKEY *pkey)` -- if (q != NULL && (EVP_PKEY_get_octet_string_param(pkey, OSSL_PKEY_PARAM_PUB_KEY, q, 1 + 2 * SCALAR[c], &ql) != 1 ||...
- `wcr_ec_generate` (function) [`src/webcrypto.c:88`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L88) `int wcr_ec_generate(wcr_curve c, uint8_t *d, uint8_t *q)`
- `wcr_ec_check` (function) [`src/webcrypto.c:96`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L96) `int wcr_ec_check(wcr_curve c, const uint8_t *q, size_t qlen)`
- `wcr_ec_pair_check` (function) [`src/webcrypto.c:103`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L103) `int wcr_ec_pair_check(wcr_curve c, const uint8_t *d, const uint8_t *q)`
- `wcr_ecdh` (function) [`src/webcrypto.c:110`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L110) `int wcr_ecdh(wcr_curve c, const uint8_t *d, const uint8_t *peer_q, uint8_t *z)`
- `p1363_from_der` (function) [`src/webcrypto.c:142`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L142) `static int p1363_from_der(const uint8_t *der, size_t n, size_t sl, uint8_t *sig)` -- EVP_PKEY_CTX_free(fc); int rc = -1; EVP_PKEY_CTX *ctx = (own != NULL) ?
- `wcr_ecdsa_sign` (function) [`src/webcrypto.c:153`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L153) `int wcr_ecdsa_sign(wcr_curve c, wcr_hash h, const uint8_t *d, const uint8_t *q,
                 ...`
- `wcr_ecdsa_verify` (function) [`src/webcrypto.c:170`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L170) `int wcr_ecdsa_verify(wcr_curve c, wcr_hash h, const uint8_t *q, const uint8_t *msg, size_t n,
   ...`
- `wcr_hmac` (function) [`src/webcrypto.c:200`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L200) `int wcr_hmac(wcr_hash h, const uint8_t *key, size_t klen, const uint8_t *msg, size_t n, uint8_t *...`
- `aes` (function) [`src/webcrypto.c:209`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L209) `static const EVP_CIPHER *aes(size_t klen, const char *mode)`
- `wcr_aes_gcm` (function) [`src/webcrypto.c:218`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L218) `int wcr_aes_gcm(int enc, const uint8_t *key, size_t klen, const uint8_t *iv, size_t ivlen,
      ...`
- `wcr_aes_cbc` (function) [`src/webcrypto.c:259`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L259) `int wcr_aes_cbc(int enc, const uint8_t *key, size_t klen, const uint8_t *iv, const uint8_t *in, s...`
- `wcr_aes_ctr` (function) [`src/webcrypto.c:277`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L277) `int wcr_aes_ctr(const uint8_t *key, size_t klen, const uint8_t *counter, unsigned ctr_bits,
     ...`
- `wcr_hkdf` (function) [`src/webcrypto.c:303`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L303) `int wcr_hkdf(wcr_hash h, const uint8_t *ikm, size_t n, const uint8_t *salt, size_t sn,
          ...`
- `wcr_pbkdf2` (function) [`src/webcrypto.c:323`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L323) `int wcr_pbkdf2(wcr_hash h, const uint8_t *pw, size_t pn, const uint8_t *salt, size_t sn,
        ...`
- `wcr_spki_encode` (function) [`src/webcrypto.c:335`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L335) `int wcr_spki_encode(wcr_curve c, const uint8_t *q, uint8_t *out, size_t cap, size_t *len)`
- `wcr_spki_decode` (function) [`src/webcrypto.c:348`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L348) `int wcr_spki_decode(const uint8_t *der, size_t n, wcr_curve *c, uint8_t *q)`
- `wcr_pkcs8_encode` (function) [`src/webcrypto.c:363`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L363) `int wcr_pkcs8_encode(wcr_curve c, const uint8_t *d, const uint8_t *q, uint8_t *out, size_t cap, s...`
- `wcr_pkcs8_decode` (function) [`src/webcrypto.c:377`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L377) `int wcr_pkcs8_decode(const uint8_t *der, size_t n, wcr_curve *c, uint8_t *d, uint8_t *q)`
- `wcr_prime` (function) [`src/webcrypto.c:395`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webcrypto.c#L395) `void wcr_prime(void)`

## src/webext.c
Depends on: [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/json_lite.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webext.h)
- `dup_n` (function) [`src/webext.c:16`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L16) `static char *dup_n(const char *s, size_t n)`
- `lower` (function) [`src/webext.c:25`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L25) `static char lower(char c)`
- `eq_ci` (function) [`src/webext.c:27`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L27) `static int eq_ci(const char *a, size_t al, const char *b, size_t bl)`
- `list_free` (function) [`src/webext.c:33`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L33) `static void list_free(wx_list *l)`
- `star_match` (function) [`src/webext.c:41`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L41) `static int star_match(const char *p, size_t pl, const char *s, size_t sl, int qmark)` -- static int eq_ci(const char *a, size_t al, const char *b, size_t bl) { if (al != bl) return 0; for (size_t i = 0; i...
- `wx_path_ok` (function) [`src/webext.c:55`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L55) `int wx_path_ok(const char *rel)`
- `split_url` (function) [`src/webext.c:80`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L80) `static int split_url(const char *url, url_parts *u)`
- `scheme_is` (function) [`src/webext.c:108`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L108) `static int scheme_is(const url_parts *u, const char *s)`
- `web_scheme` (function) [`src/webext.c:110`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L110) `static int web_scheme(const url_parts *u)`
- `wx_match_pattern` (function) [`src/webext.c:114`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L114) `int wx_match_pattern(const char *pattern, const char *url)`
- `wx_glob` (function) [`src/webext.c:161`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L161) `int wx_glob(const char *glob, const char *url)`
- `url_no_fragment` (function) [`src/webext.c:166`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L166) `static size_t url_no_fragment(const char *url)`
- `any_pattern` (function) [`src/webext.c:168`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L168) `static int any_pattern(const wx_list *l, const char *url)`
- `any_glob` (function) [`src/webext.c:173`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L173) `static int any_glob(const wx_list *l, const char *url)`
- `wx_cscript_applies` (function) [`src/webext.c:182`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L182) `int wx_cscript_applies(const wx_cscript *cs, const char *url, int is_frame)`
- `cscript_free` (function) [`src/webext.c:220`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L220) `static void cscript_free(wx_cscript *c)`
- `read_cscript` (function) [`src/webext.c:226`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L226) `static int read_cscript(const jsl_doc *d, int o, wx_cscript *c)`
- `sanitized_id` (function) [`src/webext.c:248`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L248) `static char *sanitized_id(const char *s, int braces)`
- `text_field` (function) [`src/webext.c:262`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L262) `static char *text_field(const jsl_doc *d, int root, const char *key)`
- `gecko_id` (function) [`src/webext.c:269`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L269) `static const char *gecko_id(const jsl_doc *d, int root)`
- `wx_manifest_free` (function) [`src/webext.c:279`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L279) `void wx_manifest_free(wx_manifest *m)`
- `has_permission` (function) [`src/webext.c:290`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L290) `static int has_permission(const jsl_doc *d, int root, const char *a, const char *b)`
- `read_dnr` (function) [`src/webext.c:301`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L301) `static int read_dnr(const jsl_doc *d, int root, wx_list *l)` -- memset(m, 0, sizeof *m); } static int has_permission(const jsl_doc *d, int root, const char *a, const char *b) { int...
- `wx_manifest_parse` (function) [`src/webext.c:345`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L345) `wx_status wx_manifest_parse(const char *text, size_t len, const char *fallback_id, wx_manifest *out)`
- `name_char` (function) [`src/webext.c:387`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L387) `static int name_char(char c)`
- `message_of` (function) [`src/webext.c:391`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L391) `static const char *message_of(const jsl_doc *d, const char *name, size_t nl)`
- `wx_i18n_expand` (function) [`src/webext.c:401`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L401) `char *wx_i18n_expand(const char *text, const char *messages, size_t mlen)`
- `le32` (function) [`src/webext.c:432`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L432) `static void le32(uint8_t *p, uint32_t v)`
- `rd32` (function) [`src/webext.c:433`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L433) `static uint32_t rd32(const uint8_t *p)`
- `wx_buf_init` (function) [`src/webext.c:435`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L435) `void wx_buf_init(wx_buf *b)`
- `wx_buf_free` (function) [`src/webext.c:437`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L437) `void wx_buf_free(wx_buf *b)`
- `wx_buf_add` (function) [`src/webext.c:439`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L439) `int wx_buf_add(wx_buf *b, wx_item_kind kind, wx_run_at run_at, uint16_t ext, const char *data, si...`
- `wx_buf_mark` (function) [`src/webext.c:467`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L467) `size_t wx_buf_mark(const wx_buf *b, uint32_t *count)`
- `wx_buf_rollback` (function) [`src/webext.c:472`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L472) `void wx_buf_rollback(wx_buf *b, size_t mark, uint32_t count)`
- `wx_buf_take` (function) [`src/webext.c:478`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L478) `uint8_t *wx_buf_take(wx_buf *b, size_t *len)`
- `wx_bundle_ext_mask` (function) [`src/webext.c:489`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L489) `uint64_t wx_bundle_ext_mask(const uint8_t *p, size_t n)`
- `wx_bundle_decode` (function) [`src/webext.c:506`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L506) `int wx_bundle_decode(const uint8_t *p, size_t n, wx_item *items, size_t cap, size_t *count)`
- `sput` (function) [`src/webext.c:661`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L661) `static void sput(sbuf *s, const char *t, size_t l)`
- `ident_ok` (function) [`src/webext.c:679`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L679) `static int ident_ok(const char *c)`
- `wx_js_program_ch` (function) [`src/webext.c:688`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L688) `char *wx_js_program_ch(const wx_item *items, size_t n, uint16_t ext, wx_run_at run_at,
          ...`
- `SLIT` (function) [`src/webext.c:701`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L701) `SLIT(&s, "(function()`
- `wx_js_program` (function) [`src/webext.c:729`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext.c#L729) `char *wx_js_program(const wx_item *items, size_t n, uint16_t ext, wx_run_at run_at, size_t *len)`

## src/webext_store.c
Depends on: [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/json_lite.h), [`include/req_meta.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/req_meta.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webext.h), [`include/webext_store.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webext_store.h), [`include/zip_read.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/zip_read.h)
- `read_beneath` (function) [`src/webext_store.c:70`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L70) `static char *read_beneath(int dirfd, const char *rel, size_t cap, size_t *len)` -- Opens rel (a wx_path_ok path) beneath dirfd without following any symlink, and reads it * whole when it is a regular...
- `src_read` (function) [`src/webext_store.c:115`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L115) `static char *src_read(const wxs_src *s, const char *rel, size_t cap, size_t *len)`
- `files_free` (function) [`src/webext_store.c:124`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L124) `static void files_free(wxs_file *f, size_t n)`
- `entries_free` (function) [`src/webext_store.c:132`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L132) `static void entries_free(wxs_entry *en, const wx_manifest *m)`
- `dyn_free` (function) [`src/webext_store.c:140`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L140) `static void dyn_free(wxs_dyn *d)`
- `ext_free` (function) [`src/webext_store.c:147`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L147) `static void ext_free(wxs_ext *x)`
- `read_list` (function) [`src/webext_store.c:161`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L161) `static wxs_file *read_list(const wxs_src *src, const wx_list *l)`
- `messages_of` (function) [`src/webext_store.c:174`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L174) `static char *messages_of(const wxs_src *src, const wx_manifest *m, size_t *len)` -- static wxs_file *read_list(const wxs_src *src, const wx_list *l) { if (l->n == 0) return NULL; wxs_file *f =...
- `package_suffix` (function) [`src/webext_store.c:191`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L191) `static const char *package_suffix(const char *name)`
- `src_close` (function) [`src/webext_store.c:228`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L228) `static void src_close(wxs_src *src, char *pkg)`
- `load_dnr` (function) [`src/webext_store.c:236`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L236) `static void load_dnr(wxs_store *s, const wxs_src *src, const char *name, int ext, wxs_ext *x)` -- The extension's enabled rulesets into the store's engine as extension ext, and the files * its redirects name.
- `load_one` (function) [`src/webext_store.c:264`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L264) `static int load_one(wxs_store *s, int rootfd, const char *name, wxs_ext *x)`
- `name_cmp` (function) [`src/webext_store.c:328`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L328) `static int name_cmp(const void *a, const void *b)`
- `load_into` (function) [`src/webext_store.c:330`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L330) `static void load_into(wxs_store *s, const char *root)`
- `store_new` (function) [`src/webext_store.c:352`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L352) `static wxs_store *store_new(void)`
- `wxs_load_root` (function) [`src/webext_store.c:364`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L364) `wxs_store *wxs_load_root(const char *root)`
- `wxs_load_dirs` (function) [`src/webext_store.c:372`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L372) `wxs_store *wxs_load_dirs(const hcf_dirs *dirs)`
- `wxs_count` (function) [`src/webext_store.c:385`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L385) `size_t wxs_count(const wxs_store *s)`
- `wxs_id` (function) [`src/webext_store.c:386`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L386) `const char *wxs_id(const wxs_store *s, size_t i)`
- `wxs_name` (function) [`src/webext_store.c:387`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L387) `const char *wxs_name(const wxs_store *s, size_t i)`
- `wxs_bundle_for` (function) [`src/webext_store.c:407`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L407) `uint8_t *wxs_bundle_for(const wxs_store *s, const char *url, int is_frame, size_t *len)`
- `wxs_styles` (function) [`src/webext_store.c:428`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L428) `int wxs_styles(const wxs_store *s, const char *url, int is_frame)`
- `wxs_ext_applies` (function) [`src/webext_store.c:439`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L439) `int wxs_ext_applies(const wxs_store *s, size_t ext, const char *url, int is_frame)`
- `wxs_manifest_json` (function) [`src/webext_store.c:448`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L448) `const char *wxs_manifest_json(const wxs_store *s, size_t ext, size_t *len)`
- `wxs_set_dynamic` (function) [`src/webext_store.c:455`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L455) `int wxs_set_dynamic(wxs_store *s, size_t ext, const char *scripts, size_t len)`
- `dnr_type_of` (function) [`src/webext_store.c:491`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L491) `static dnr_type dnr_type_of(int dest)`
- `wxs_net_decide` (function) [`src/webext_store.c:507`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L507) `dnr_result wxs_net_decide(const wxs_store *s, const char *url, const char *initiator, int dest, c...`
- `wxs_redirect_body` (function) [`src/webext_store.c:512`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L512) `const char *wxs_redirect_body(const wxs_store *s, int ext, const char *path, size_t *len)`
- `wxs_mime_of` (function) [`src/webext_store.c:521`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L521) `const char *wxs_mime_of(const char *path)`
- `wxs_net_rule_count` (function) [`src/webext_store.c:537`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L537) `size_t wxs_net_rule_count(const wxs_store *s)`
- `wxs_free` (function) [`src/webext_store.c:539`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L539) `void wxs_free(wxs_store *s)`
- `wxs_ext_id` (function) [`src/webext_store.c:550`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L550) `const char *wxs_ext_id(const wxs_store *s, size_t ext)`
- `wxs_read` (function) [`src/webext_store.c:554`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L554) `char *wxs_read(const wxs_store *s, size_t ext, const char *path, size_t *len)`
- `wxs_bg_bundle` (function) [`src/webext_store.c:563`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L563) `uint8_t *wxs_bg_bundle(const wxs_store *s, size_t ext, size_t *len)`
- `wxs_bg_doc` (function) [`src/webext_store.c:580`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webext_store.c#L580) `char *wxs_bg_doc(const wxs_store *s, size_t ext, size_t *len)`

## src/webfont.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/data_url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/include/webfont.h)
- `candidates` (function) [`src/webfont.c:7`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L7) `* understanding just far enough to find candidates (family + first url() per * src entry + weight/style descriptors);`
- `is_ws` (function) [`src/webfont.c:19`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L19) `static int is_ws(char c)`
- `lower_ch` (function) [`src/webfont.c:23`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L23) `static int lower_ch(char c)`
- `ci_eq_span` (function) [`src/webfont.c:28`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L28) `static int ci_eq_span(const char *s, size_t n, const char *kw)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> static int is_ws(char c) { return c == ' ' || c == '\t'...
- `wf_list_free` (function) [`src/webfont.c:49`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L49) `void wf_list_free(wf_list *l)`
- `wf_ref_move` (function) [`src/webfont.c:64`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L64) `void wf_ref_move(wf_ref *dst, wf_ref *src)`
- `wf_supported_format` (function) [`src/webfont.c:74`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L74) `int wf_supported_format(const char *fmt)`
- `emit_slot` (function) [`src/webfont.c:86`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L86) `static wf_ref *emit_slot(wf_list *out)` -- The base token: `woff2-variations` and `woff2 supports variations` (which the * scanner may have truncated) name the...
- `emit_family_format` (function) [`src/webfont.c:101`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L101) `static void emit_family_format(wf_ref *r, const char *family, const char *format)`
- `span_is_data` (function) [`src/webfont.c:117`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L117) `static int span_is_data(const char *span, size_t slen)` -- if (fl >= WF_FAMILY_MAX) fl = WF_FAMILY_MAX - 1; memcpy(r->family, family, fl); r->family[fl] = '\0'; if (format !=...
- `emit` (function) [`src/webfont.c:129`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L129) `static void emit(wf_list *out, const char *family,
                 const char *url, size_t ulen,...` -- /* True when span[0,slen) is a data: URL (case-insensitive scheme). static int span_is_data(const char *span, size_t...
- `emit_data` (function) [`src/webfont.c:145`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L145) `static void emit_data(wf_list *out, const char *family,
                      const char *span, s...` -- Appends one data: ref, decoding the bytes NOW (a data: URL never fits url[]; * the bytes ride the ref instead).
- `scan_face_block` (function) [`src/webfont.c:182`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L182) `static void scan_face_block(const char *s, size_t bstart, size_t bend,
                          ...` -- Parses one @font-face {...} body (bstart..bend, braces excluded) into the block's family/weight/style, then emits...
- `lower_ch` (function) [`src/webfont.c:313`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L313) `&& lower_ch(s[k]) == 's' && k + 3 < bend
                && lower_ch(s[k + 1]) == 'r' && lower_ch...`
- `wf_scan` (function) [`src/webfont.c:429`](https://github.com/grisuno/FreeDom/blob/9e24269c9176c14caeb43954310b044c7dc7b9ca/src/webfont.c#L429) `int wf_scan(const char *css, size_t len, wf_list *out)`


Next: [API_p20.md](Agent-API_p20)
