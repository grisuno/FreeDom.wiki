# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c) (score: 160.60)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/css.h) (score: 88.00, imported by 36 files)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/tab.c) (score: 62.60)
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/css.c) (score: 56.70)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/freedom.c) (score: 56.70)
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/page_view.c) (score: 54.80)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/html_parse.h) (score: 38.40, imported by 18 files)
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/page_view.h) (score: 37.10, imported by 11 files)
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/dom.h) (score: 36.90, imported by 16 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/css.h) -- 36 direct, 51 total dependents
- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/css_color.h) -- 13 direct, 50 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/html_parse.h) -- 18 direct, 40 total dependents
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/dom.h) -- 16 direct, 36 total dependents
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/css_select.h) -- 14 direct, 28 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/url.h) -- 16 direct, 27 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/freebug.h) -- 11 direct, 20 total dependents
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/js_geom.h) -- 6 direct, 20 total dependents
- [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/js_sandbox.h) -- 15 direct, 18 total dependents
- [`include/css_decl.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/css_decl.h) -- 12 direct, 17 total dependents

## Hotspots (complexity + centrality)

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c) -- complexity: 1.0, centrality: 1.0, combined: 1.0
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/tab.c) -- complexity: 0.2, centrality: 0.5, combined: 0.4
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/page_view.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/css.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/freedom.c) -- complexity: 0.1, centrality: 0.5, combined: 0.3
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/css.h) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`src/local_store.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/local_store.c) -- complexity: 0.5, centrality: 0.1, combined: 0.2
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/js_dom.c) -- complexity: 0.1, centrality: 0.2, combined: 0.2
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/page_view.h) -- complexity: 0.2, centrality: 0.1, combined: 0.1
- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/js_dom.h) -- complexity: 0.0, centrality: 0.2, combined: 0.1

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/js_dom.h)

## Layer Violations

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/data_url.h) (data_access): presentation must not import data_access
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/web_storage.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/tests/test_dom_debug.c) (testing) -> [`include/render_doc.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/render_doc.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/tests/test_dom_debug.c) (testing) -> [`include/render_policy.h`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/include/render_policy.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`gui/browser_ui.c:1468`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L1468) `gui_subresource_fetch` [UNCHECKED_ALLOC] `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [`gui/browser_ui.c:1633`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L1633) `first` [DEAD_STORE] `dg`: `dg` assigned at line 1633 but never read afterwards.
- [`gui/browser_ui.c:4253`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L4253) `flow_text` [DEAD_STORE] `space_w`: `space_w` assigned at line 4253 but never read afterwards.
- [`gui/browser_ui.c:4255`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L4255) `flow_text` [DEAD_STORE] `i`: `i` assigned at line 4255 but never read afterwards.
- [`gui/browser_ui.c:5271`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L5271) `table` [DEAD_STORE] `parent`: `parent` assigned at line 5271 but never read afterwards.
- [`gui/browser_ui.c:5272`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L5272) `table` [DEAD_STORE] `seen`: `seen` assigned at line 5272 but never read afterwards.
- [`gui/browser_ui.c:5274`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L5274) `table` [DEAD_STORE] `j`: `j` assigned at line 5274 but never read afterwards.
- [`gui/browser_ui.c:5574`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L5574) `nested_cont_basis` [DEAD_STORE] `total`: `total` assigned at line 5574 but never read afterwards.
- [`gui/browser_ui.c:5575`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L5575) `nested_cont_basis` [DEAD_STORE] `n_items`: `n_items` assigned at line 5575 but never read afterwards.
- [`gui/browser_ui.c:6647`](https://github.com/grisuno/FreeDom/blob/815de7330e33dfd4b871d9997e2647d7791dc5ed/gui/browser_ui.c#L6647) `builds` [DEAD_STORE] `sl`: `sl` assigned at line 6647 but never read afterwards.
