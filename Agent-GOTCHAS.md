# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) (score: 180.20)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/css.h) (score: 88.00, imported by 36 files)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/tab.c) (score: 68.70)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/freedom.c) (score: 60.80)
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/css.c) (score: 56.70)
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/page_view.c) (score: 55.50)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/html_parse.h) (score: 38.40, imported by 18 files)
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/page_view.h) (score: 37.10, imported by 11 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/css.h) -- 36 direct, 51 total dependents
- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/css_color.h) -- 13 direct, 51 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/html_parse.h) -- 18 direct, 43 total dependents
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/dom.h) -- 16 direct, 39 total dependents
- [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/css_select.h) -- 14 direct, 28 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/url.h) -- 16 direct, 27 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/freebug.h) -- 13 direct, 25 total dependents
- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/js_geom.h) -- 6 direct, 23 total dependents
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/page_view.h) -- 11 direct, 19 total dependents
- [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/anti_fp.h) -- 8 direct, 18 total dependents

## Hotspots (complexity + centrality)

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) -- complexity: 1.0, centrality: 1.0, combined: 1.0
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/tab.c) -- complexity: 0.2, centrality: 0.5, combined: 0.4
- [`src/page_view.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/page_view.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/css.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/css.c) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/freedom.c) -- complexity: 0.1, centrality: 0.4, combined: 0.3
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/css.h) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`src/local_store.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/local_store.c) -- complexity: 0.5, centrality: 0.1, combined: 0.3
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/js_dom.c) -- complexity: 0.1, centrality: 0.2, combined: 0.1
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/page_view.h) -- complexity: 0.1, centrality: 0.1, combined: 0.1
- [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/secure_fetch.c) -- complexity: 0.1, centrality: 0.1, combined: 0.1

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/js_dom.h)

## Layer Violations

- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/data_url.h) (data_access): presentation must not import data_access
- [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c) (presentation) -> [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/web_storage.h) (data_access): presentation must not import data_access
- [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/http_cache.h) (presentation) -> [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/local_store.h) (data_access): presentation must not import data_access
- [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/http_cache.c) (presentation) -> [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/disk_store.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/include/page_view.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`gui/browser_ui.c:1587`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L1587) `gui_subresource_fetch` [UNCHECKED_ALLOC] `out_ctype`: Result of allocator stored in `out_ctype` is never checked against NULL.
- [`gui/browser_ui.c:1753`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L1753) `first` [DEAD_STORE] `dg`: `dg` assigned at line 1753 but never read afterwards.
- [`gui/browser_ui.c:4464`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L4464) `flow_text` [DEAD_STORE] `space_w`: `space_w` assigned at line 4464 but never read afterwards.
- [`gui/browser_ui.c:4466`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L4466) `flow_text` [DEAD_STORE] `i`: `i` assigned at line 4466 but never read afterwards.
- [`gui/browser_ui.c:5500`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5500) `table` [DEAD_STORE] `parent`: `parent` assigned at line 5500 but never read afterwards.
- [`gui/browser_ui.c:5501`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5501) `table` [DEAD_STORE] `seen`: `seen` assigned at line 5501 but never read afterwards.
- [`gui/browser_ui.c:5503`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5503) `table` [DEAD_STORE] `j`: `j` assigned at line 5503 but never read afterwards.
- [`gui/browser_ui.c:5803`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5803) `nested_cont_basis` [DEAD_STORE] `total`: `total` assigned at line 5803 but never read afterwards.
- [`gui/browser_ui.c:5804`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L5804) `nested_cont_basis` [DEAD_STORE] `n_items`: `n_items` assigned at line 5804 but never read afterwards.
- [`gui/browser_ui.c:6876`](https://github.com/grisuno/FreeDom/blob/7bf0a88f8590240670ea03513e145cbea251b770/gui/browser_ui.c#L6876) `builds` [DEAD_STORE] `sl`: `sl` assigned at line 6876 but never read afterwards.
