# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c) (score: 185.50)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css.h) (score: 100.80, imported by 40 files)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/tab.c) (score: 84.00)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/freedom.c) (score: 63.00)
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/page_view.c) (score: 63.00)
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/css.c) (score: 61.30)
- [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/js_sandbox.h) (score: 41.70, imported by 19 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css.h) -- 40 direct, 54 total dependents
- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css_color.h) -- 14 direct, 54 total dependents
- [`include/css_counter.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css_counter.h) -- 3 direct, 51 total dependents
- [`include/css_mq.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css_mq.h) -- 4 direct, 51 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/html_parse.h) -- 19 direct, 44 total dependents
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/dom.h) -- 17 direct, 40 total dependents
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css_select.h) -- 15 direct, 31 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/url.h) -- 16 direct, 28 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/freebug.h) -- 13 direct, 26 total dependents
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/js_geom.h) -- 6 direct, 24 total dependents

## Hotspots (complexity + centrality)

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c) -- complexity: 1.0, centrality: 1.0, combined: 1.0
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/tab.c) -- complexity: 0.3, centrality: 0.5, combined: 0.4
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/page_view.c) -- complexity: 0.4, centrality: 0.3, combined: 0.4
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/css.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/freedom.c) -- complexity: 0.1, centrality: 0.4, combined: 0.3
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/css.h) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/js_dom.c) -- complexity: 0.1, centrality: 0.2, combined: 0.2
- [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/secure_fetch.c) -- complexity: 0.1, centrality: 0.2, combined: 0.1
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/page_view.h) -- complexity: 0.2, centrality: 0.1, combined: 0.1
- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/js_dom.h) -- complexity: 0.0, centrality: 0.2, combined: 0.1

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/js_dom.h)

## Layer Violations

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/data_url.h) (data_access): presentation must not import data_access
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/web_storage.h) (data_access): presentation must not import data_access
- [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/http_cache.h) (presentation) -> [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/local_store.h) (data_access): presentation must not import data_access
- [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/http_cache.c) (presentation) -> [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/disk_store.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/include/page_view.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`gui/browser_ui.c:1693`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L1693) `gui_subresource_fetch` [UNCHECKED_ALLOC] `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [`gui/browser_ui.c:1859`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L1859) `first` [DEAD_STORE] `dg`: `dg` assigned at line 1859 but never read afterwards.
- [`gui/browser_ui.c:4710`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L4710) `flow_text` [DEAD_STORE] `space_w`: `space_w` assigned at line 4710 but never read afterwards.
- [`gui/browser_ui.c:4712`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L4712) `flow_text` [DEAD_STORE] `i`: `i` assigned at line 4712 but never read afterwards.
- [`gui/browser_ui.c:5784`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L5784) `table` [DEAD_STORE] `parent`: `parent` assigned at line 5784 but never read afterwards.
- [`gui/browser_ui.c:5785`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L5785) `table` [DEAD_STORE] `seen`: `seen` assigned at line 5785 but never read afterwards.
- [`gui/browser_ui.c:5787`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L5787) `table` [DEAD_STORE] `j`: `j` assigned at line 5787 but never read afterwards.
- [`gui/browser_ui.c:5941`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L5941) `measure_item_w_at` [DEAD_STORE] `atom_line_max`: `atom_line_max` assigned at line 5941 but never read afterwards.
- [`gui/browser_ui.c:5959`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L5959) `measure_item_w_at` [DEAD_STORE] `rw`: `rw` assigned at line 5959 but never read afterwards.
- [`gui/browser_ui.c:6170`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/gui/browser_ui.c#L6170) `nested_cont_basis` [DEAD_STORE] `total`: `total` assigned at line 6170 but never read afterwards.
