# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c) (score: 150.40)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/css.h) (score: 87.80, imported by 36 files)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/tab.c) (score: 58.20)
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/css.c) (score: 54.40)
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/page_view.c) (score: 54.00)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/freedom.c) (score: 52.60)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/html_parse.h) (score: 48.40, imported by 23 files)
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/dom.h) (score: 40.80, imported by 18 files)
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/page_view.h) (score: 40.60, imported by 13 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/css_color.h) -- 13 direct, 55 total dependents
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/css.h) -- 36 direct, 51 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/html_parse.h) -- 23 direct, 45 total dependents
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/dom.h) -- 18 direct, 40 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/url.h) -- 18 direct, 28 total dependents
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/css_select.h) -- 15 direct, 24 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/freebug.h) -- 12 direct, 21 total dependents
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/js_geom.h) -- 8 direct, 21 total dependents
- [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/js_sandbox.h) -- 16 direct, 19 total dependents
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/page_view.h) -- 13 direct, 18 total dependents

## Hotspots (complexity + centrality)

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c) -- complexity: 1.0, centrality: 1.0, combined: 1.0
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/tab.c) -- complexity: 0.2, centrality: 0.5, combined: 0.4
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/page_view.c) -- complexity: 0.4, centrality: 0.3, combined: 0.4
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/css.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/freedom.c) -- complexity: 0.1, centrality: 0.5, combined: 0.3
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/css.h) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`src/local_store.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/local_store.c) -- complexity: 0.5, centrality: 0.1, combined: 0.2
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/page_view.h) -- complexity: 0.1, centrality: 0.2, combined: 0.2
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/js_dom.c) -- complexity: 0.1, centrality: 0.2, combined: 0.1
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/html_parse.h) -- complexity: 0.0, centrality: 0.2, combined: 0.1

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/js_dom.h)

## Layer Violations

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/data_url.h) (data_access): presentation must not import data_access
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/web_storage.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/tests/test_dom_debug.c) (testing) -> [`include/render_doc.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/render_doc.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/tests/test_dom_debug.c) (testing) -> [`include/render_policy.h`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/include/render_policy.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`gui/browser_ui.c:1569`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L1569) `gui_subresource_fetch` [UNCHECKED_ALLOC] `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [`gui/browser_ui.c:1734`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L1734) `first` [DEAD_STORE] `dg`: `dg` assigned at line 1734 but never read afterwards.
- [`gui/browser_ui.c:4332`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L4332) `flow_text` [DEAD_STORE] `space_w`: `space_w` assigned at line 4332 but never read afterwards.
- [`gui/browser_ui.c:4334`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L4334) `flow_text` [DEAD_STORE] `i`: `i` assigned at line 4334 but never read afterwards.
- [`gui/browser_ui.c:5339`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L5339) `table` [DEAD_STORE] `parent`: `parent` assigned at line 5339 but never read afterwards.
- [`gui/browser_ui.c:5340`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L5340) `table` [DEAD_STORE] `seen`: `seen` assigned at line 5340 but never read afterwards.
- [`gui/browser_ui.c:5342`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L5342) `table` [DEAD_STORE] `j`: `j` assigned at line 5342 but never read afterwards.
- [`gui/browser_ui.c:5642`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L5642) `nested_cont_basis` [DEAD_STORE] `total`: `total` assigned at line 5642 but never read afterwards.
- [`gui/browser_ui.c:5643`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L5643) `nested_cont_basis` [DEAD_STORE] `n_items`: `n_items` assigned at line 5643 but never read afterwards.
- [`gui/browser_ui.c:8365`](https://github.com/grisuno/FreeDom/blob/618feefae08e2ba9ce218802de3297f4fe7fe899/gui/browser_ui.c#L8365) `layout_float_band` [DEAD_STORE] `base_top`: `base_top` assigned at line 8365 but never read afterwards.
