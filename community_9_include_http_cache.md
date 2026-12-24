# include: http_cache

*Community 9 | 32 files | cohesion 0.76*

## Definition

This community groups 32 file(s) rooted at `include` with dominant language c (cohesion 0.76). Central symbols: `FREEDOM_DISK_STORE_H`, `FREEDOM_EXT_PERSIST_H`, `FREEDOM_HTTP_CACHE_H`, `FREEDOM_LAZY_LOAD_H`, `FREEDOM_LOCAL_STORE_H`, `FREEDOM_PQ_SEAL_H`, `FREEDOM_PREFS_H`, `FREEDOM_PROFILE_H`. Core file: [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/http_cache.c) (38 symbols).

## Files

### `include` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/disk_store.h) | h | data_access | 3 | no |
| [`include/ext_persist.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/ext_persist.h) | h | utility | 7 | no |
| [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/http_cache.h) | h | presentation | 19 | no |
| [`include/lazy_load.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/lazy_load.h) | h | utility | 1 | no |
| [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/local_store.h) | h | data_access | 11 | no |
| [`include/pq_seal.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/pq_seal.h) | h | utility | 8 | no |

### `src` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/disk_store.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/disk_store.c) | c | data_access | 6 | no |
| [`src/ext_persist.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/ext_persist.c) | c | utility | 5 | no |
| [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/http_cache.c) | c | presentation | 38 | no |
| [`src/local_store.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/local_store.c) | c | data_access | 31 | no |
| [`src/pq_seal.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/pq_seal.c) | c | utility | 11 | no |

### `tests` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_disk_store.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_disk_store.c) | c | testing | 16 | no |
| [`tests/test_ext_persist.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_ext_persist.c) | c | testing | 7 | no |
| [`tests/test_http_cache.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_http_cache.c) | c | testing | 17 | no |
| [`tests/test_local_store.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_local_store.c) | c | testing | 18 | no |
| [`tests/test_pq_seal.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_pq_seal.c) | c | testing | 7 | no |

### `gui` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/bui_ext.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c) | c | utility | 21 | no |
| [`gui/freedom_view.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/freedom_view.c) | c | presentation | 2 | no |
| [`gui/ui_render.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c) | c | presentation | 29 | no |

### `fuzz` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_prefs.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/fuzz/fuzz_prefs.c) | c | utility | 1 | no |

*... and 12 more files in this community.*


## Key Symbols

- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_prefs.c:21`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/fuzz/fuzz_prefs.c#L21)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `storage_restore` (function, [`gui/bui_ext.c:16`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L16)) `static void storage_restore(browser_window *w, size_t i)` - storage.local/sync of ext i from its sealed file (spec/ext_background.md 4b). A file that does * not
- `ext_storage_flush` (function, [`gui/bui_ext.c:30`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L30)) `int ext_storage_flush(browser_window *w, uint64_t now, int force)`
- `ext_bg_start` (function, [`gui/bui_ext.c:48`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L48)) `void ext_bg_start(browser_window *w)`
- `ext_bg_stop` (function, [`gui/bui_ext.c:84`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L84)) `void ext_bg_stop(browser_window *w)`
- `inject_answer` (function, [`gui/bui_ext.c:101`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L101)) `static void inject_answer(browser_window *w, xj_done *d)` - ext_icons_free(w); xh_group_free(w->xhosts); w->xhosts = NULL; free(w->xmr); w->xmr = NULL; xj_free(
- `inject_gone` (function, [`gui/bui_ext.c:111`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L111)) `static void inject_gone(browser_window *w, uint32_t uid, uint64_t id)` - static void trace(const char *what, unsigned ext, uint32_t uid, const char *d, size_t len); /* A fin
- `ext_inject_drop` (function, [`gui/bui_ext.c:162`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L162)) `int ext_inject_drop(browser_window *w, uint32_t uid, int ext, const char *d, siz` - Delivery (win_drain): the tab may have navigated since the call was checked. 1: the message is * an
- `ext_inject_lost` (function, [`gui/bui_ext.c:171`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L171)) `void ext_inject_lost(browser_window *w, uint32_t uid, const char *d, size_t len)` - Delivery (win_drain): the tab may have navigated since the call was checked. 1: the message is * an
- `trace` (function, [`gui/bui_ext.c:179`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L179)) `static void trace(const char *what, unsigned ext, uint32_t uid, const char *d, s` - if (ext >= 0 && ext <= 0xffff && xa_may_inject(w->xapi, (uint16_t)ext, uid)) return 0; ext_inject_lo
- `post_own_pages` (function, [`gui/bui_ext.c:185`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L185)) `static void post_own_pages(browser_window *w, uint16_t ext, const char *m, size_` - void ext_inject_lost(browser_window *w, uint32_t uid, const char *d, size_t len) { uint64_t id = 0;
- `ext_tabs_sync` (function, [`gui/bui_ext.c:200`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L200)) `void ext_tabs_sync(browser_window *w)` - The window's tabs as the extensions see them, and what changed since the last look as events * (spec
- `ext_action_clicked` (function, [`gui/bui_ext.c:234`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L234)) `void ext_action_clicked(browser_window *w, size_t ext)`
- `ext_menu_clicked` (function, [`gui/bui_ext.c:243`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L243)) `void ext_menu_clicked(browser_window *w, size_t ext, const char *id, const xu_ct`
- `is_tabs_call` (function, [`gui/bui_ext.c:256`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L256)) `static int is_tabs_call(const char *d, size_t len)` - void ext_menu_clicked(browser_window *w, size_t ext, const char *id, const xu_ctx *c) { if (w->xapi
- `tab_action` (function, [`gui/bui_ext.c:281`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L281)) `static void tab_action(browser_window *w, uint16_t ext, const xa_result *f)` - tabs.reload/update/create/remove, runtime.openOptionsPage (spec/ext_pages.md 8): queued for the loop
- `deliver` (function, [`gui/bui_ext.c:375`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L375)) `static void deliver(browser_window *w, xm_delivery *d)` - Hands one delivery to its end: a window through the cross-window queue (it may be parked or a * fram
- `notices` (function, [`gui/bui_ext.c:389`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L389)) `static void notices(browser_window *w, const xm_req *g, size_t n)`
- `ext_route_page` (function, [`gui/bui_ext.c:396`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L396)) `void ext_route_page(browser_window *w, uint32_t uid, uint32_t tab_uid, const cha`
- `ext_from_bg` (function, [`gui/bui_ext.c:423`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L423)) `void ext_from_bg(browser_window *w)`
- `ext_grant_active` (function, [`gui/bui_ext.c:445`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L445)) `void ext_grant_active(browser_window *w, size_t ext)`
- `ext_window_gone` (function, [`gui/bui_ext.c:452`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c#L452)) `void ext_window_gone(browser_window *w, uint32_t uid)`
- `_POSIX_C_SOURCE` (macro, [`gui/freedom_view.c:10`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/freedom_view.c#L10)) `#define _POSIX_C_SOURCE`
- `main` (function, [`gui/freedom_view.c:37`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/freedom_view.c#L37)) `int main(int argc, char **argv)`
- `_GNU_SOURCE` (macro, [`gui/ui_render.c:10`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c#L10)) `#define _GNU_SOURCE`
- `UI_FONT_SIZE` (macro, [`gui/ui_render.c:28`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c#L28)) `#define UI_FONT_SIZE`
- `UI_MARGIN` (macro, [`gui/ui_render.c:29`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c#L29)) `#define UI_MARGIN`
- `UI_TITLEBAR_H` (macro, [`gui/ui_render.c:30`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c#L30)) `#define UI_TITLEBAR_H`
- `UI_BTN_W` (macro, [`gui/ui_render.c:31`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c#L31)) `#define UI_BTN_W`
- `UI_BTN_LEFT` (macro, [`gui/ui_render.c:32`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c#L32)) `#define UI_BTN_LEFT`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 39
- Cross-boundary resolved imports (EXTRACTED): 12

## Connections

- [EXTRACTED] depends_on community 9 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/bui_ext.c imports gui/bui_shared.h.

## Risks

- [layer strict] [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/http_cache.h) (presentation) -> [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/local_store.h) (data_access)
- [layer strict] [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/http_cache.c) (presentation) -> [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/disk_store.h) (data_access)
- [layer strict] [`tests/test_http_cache.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_http_cache.c) (testing) -> [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/http_cache.h) (presentation)
- [layer strict] [`tests/test_ui.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/tests/test_ui.c) (testing) -> [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/ui.h) (presentation)

## Open Questions

- Why do 32 file(s) lack file-level docs (e.g. [`fuzz/fuzz_prefs.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/fuzz/fuzz_prefs.c))? What purpose do they serve?
- What would break if the most connected file in include: http_cache changed?
- Should include: http_cache be split, given cohesion 0.76?

## Sources

- [`fuzz/fuzz_prefs.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/fuzz/fuzz_prefs.c)
- [`gui/bui_ext.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/bui_ext.c)
- [`gui/freedom_view.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/freedom_view.c)
- [`gui/ui_render.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/gui/ui_render.c)
- [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/disk_store.h)
- [`include/ext_persist.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/ext_persist.h)
- [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/http_cache.h)
- [`include/lazy_load.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/lazy_load.h)
- [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/local_store.h)
- [`include/pq_seal.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/pq_seal.h)
- [`include/prefs.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/prefs.h)
- [`include/profile.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/profile.h)
- [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/ui.h)
- [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/include/zoom.h)
- [`src/disk_store.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/disk_store.c)
- [`src/ext_persist.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/ext_persist.c)
- [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/http_cache.c)
- [`src/local_store.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/local_store.c)
- [`src/pq_seal.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/pq_seal.c)
- [`src/prefs.c`](https://github.com/grisuno/FreeDom/blob/71f241d1da0e26a411aabb6975072f983a9c53d5/src/prefs.c)
- *... and 12 more*
