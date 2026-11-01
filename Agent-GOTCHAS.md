# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c) (score: 182.20)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/css.h) (score: 92.40, imported by 37 files)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/tab.c) (score: 76.90)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/freedom.c) (score: 63.00)
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/css.c) (score: 60.80)
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/page_view.c) (score: 56.70)
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/page_view.h) (score: 39.30, imported by 12 files)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/html_parse.h) (score: 38.40, imported by 18 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/css.h) -- 37 direct, 53 total dependents
- [`include/css_counter.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/css_counter.h) -- 3 direct, 52 total dependents
- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/css_color.h) -- 13 direct, 50 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/html_parse.h) -- 18 direct, 43 total dependents
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/dom.h) -- 16 direct, 39 total dependents
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/css_select.h) -- 14 direct, 29 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/url.h) -- 16 direct, 27 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/freebug.h) -- 13 direct, 25 total dependents
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/js_geom.h) -- 6 direct, 23 total dependents
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/page_view.h) -- 12 direct, 19 total dependents

## Hotspots (complexity + centrality)

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c) -- complexity: 1.0, centrality: 1.0, combined: 1.0
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/tab.c) -- complexity: 0.3, centrality: 0.5, combined: 0.4
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/css.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/page_view.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/freedom.c) -- complexity: 0.1, centrality: 0.4, combined: 0.3
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/css.h) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/page_view.h) -- complexity: 0.1, centrality: 0.1, combined: 0.1
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/js_dom.c) -- complexity: 0.1, centrality: 0.2, combined: 0.1
- [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/secure_fetch.c) -- complexity: 0.1, centrality: 0.1, combined: 0.1
- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/js_dom.h) -- complexity: 0.0, centrality: 0.2, combined: 0.1

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/js_dom.h)

## Layer Violations

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/data_url.h) (data_access): presentation must not import data_access
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/web_storage.h) (data_access): presentation must not import data_access
- [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/http_cache.h) (presentation) -> [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/local_store.h) (data_access): presentation must not import data_access
- [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/http_cache.c) (presentation) -> [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/disk_store.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/include/page_view.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`gui/browser_ui.c:1687`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L1687) `gui_subresource_fetch` [UNCHECKED_ALLOC] `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [`gui/browser_ui.c:1853`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L1853) `first` [DEAD_STORE] `dg`: `dg` assigned at line 1853 but never read afterwards.
- [`gui/browser_ui.c:4660`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L4660) `flow_text` [DEAD_STORE] `space_w`: `space_w` assigned at line 4660 but never read afterwards.
- [`gui/browser_ui.c:4662`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L4662) `flow_text` [DEAD_STORE] `i`: `i` assigned at line 4662 but never read afterwards.
- [`gui/browser_ui.c:5699`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L5699) `table` [DEAD_STORE] `parent`: `parent` assigned at line 5699 but never read afterwards.
- [`gui/browser_ui.c:5700`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L5700) `table` [DEAD_STORE] `seen`: `seen` assigned at line 5700 but never read afterwards.
- [`gui/browser_ui.c:5702`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L5702) `table` [DEAD_STORE] `j`: `j` assigned at line 5702 but never read afterwards.
- [`gui/browser_ui.c:5837`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L5837) `measure_item_w_at` [DEAD_STORE] `repl_max`: `repl_max` assigned at line 5837 but never read afterwards.
- [`gui/browser_ui.c:5838`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L5838) `measure_item_w_at` [DEAD_STORE] `atom_line_max`: `atom_line_max` assigned at line 5838 but never read afterwards.
- [`gui/browser_ui.c:5856`](https://github.com/grisuno/FreeDom/blob/3d332b15982256c6608944093e39d3250f7768a0/gui/browser_ui.c#L5856) `measure_item_w_at` [DEAD_STORE] `rw`: `rw` assigned at line 5856 but never read afterwards.
