# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c) (score: 165.40)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/css.h) (score: 88.00, imported by 36 files)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/tab.c) (score: 66.20)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/freedom.c) (score: 58.80)
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/css.c) (score: 56.70)
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/page_view.c) (score: 54.80)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/html_parse.h) (score: 38.40, imported by 18 files)
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/page_view.h) (score: 37.10, imported by 11 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/css_color.h) -- 13 direct, 53 total dependents
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/css.h) -- 36 direct, 50 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/html_parse.h) -- 18 direct, 40 total dependents
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/dom.h) -- 16 direct, 36 total dependents
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/css_select.h) -- 14 direct, 28 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/url.h) -- 16 direct, 27 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/freebug.h) -- 11 direct, 20 total dependents
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/js_geom.h) -- 6 direct, 20 total dependents
- [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/anti_fp.h) -- 8 direct, 18 total dependents
- [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/js_sandbox.h) -- 15 direct, 18 total dependents

## Hotspots (complexity + centrality)

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c) -- complexity: 1.0, centrality: 1.0, combined: 1.0
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/tab.c) -- complexity: 0.2, centrality: 0.5, combined: 0.4
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/page_view.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/css.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/freedom.c) -- complexity: 0.1, centrality: 0.5, combined: 0.3
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/css.h) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`src/local_store.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/local_store.c) -- complexity: 0.5, centrality: 0.1, combined: 0.2
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/js_dom.c) -- complexity: 0.1, centrality: 0.2, combined: 0.2
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/page_view.h) -- complexity: 0.1, centrality: 0.1, combined: 0.1
- [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/secure_fetch.c) -- complexity: 0.1, centrality: 0.1, combined: 0.1

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/js_dom.h)

## Layer Violations

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/data_url.h) (data_access): presentation must not import data_access
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/web_storage.h) (data_access): presentation must not import data_access
- [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/http_cache.h) (presentation) -> [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/local_store.h) (data_access): presentation must not import data_access
- [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/http_cache.c) (presentation) -> [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/disk_store.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/include/page_view.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`gui/browser_ui.c:1493`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L1493) `gui_subresource_fetch` [UNCHECKED_ALLOC] `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [`gui/browser_ui.c:1657`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L1657) `first` [DEAD_STORE] `dg`: `dg` assigned at line 1657 but never read afterwards.
- [`gui/browser_ui.c:4357`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L4357) `flow_text` [DEAD_STORE] `space_w`: `space_w` assigned at line 4357 but never read afterwards.
- [`gui/browser_ui.c:4359`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L4359) `flow_text` [DEAD_STORE] `i`: `i` assigned at line 4359 but never read afterwards.
- [`gui/browser_ui.c:5393`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L5393) `table` [DEAD_STORE] `parent`: `parent` assigned at line 5393 but never read afterwards.
- [`gui/browser_ui.c:5394`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L5394) `table` [DEAD_STORE] `seen`: `seen` assigned at line 5394 but never read afterwards.
- [`gui/browser_ui.c:5396`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L5396) `table` [DEAD_STORE] `j`: `j` assigned at line 5396 but never read afterwards.
- [`gui/browser_ui.c:5696`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L5696) `nested_cont_basis` [DEAD_STORE] `total`: `total` assigned at line 5696 but never read afterwards.
- [`gui/browser_ui.c:5697`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L5697) `nested_cont_basis` [DEAD_STORE] `n_items`: `n_items` assigned at line 5697 but never read afterwards.
- [`gui/browser_ui.c:6769`](https://github.com/grisuno/FreeDom/blob/5bdb3531dba148169dd29b579a96af615e0c9f5c/gui/browser_ui.c#L6769) `builds` [DEAD_STORE] `sl`: `sl` assigned at line 6769 but never read afterwards.
