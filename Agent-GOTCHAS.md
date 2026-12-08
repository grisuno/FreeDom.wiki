# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_window.h) (score: 170.50, imported by 1 files)
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/css.h) (score: 104.80, imported by 42 files)
- [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/tab_internal.h) (score: 99.60, imported by 5 files)
- [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_shared.h) (score: 80.10, imported by 21 files)
- [`src/css_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/css_internal.h) (score: 67.50, imported by 6 files)
- [`src/page_view_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/page_view_internal.h) (score: 65.40, imported by 6 files)
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/freedom.c) (score: 63.00)
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/html_parse.h) (score: 54.50, imported by 26 files)
- [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/dom.h) (score: 51.50, imported by 23 files)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/js_geom.h) -- 11 direct, 70 total dependents
- [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/freebug.h) -- 15 direct, 68 total dependents
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/page_view.h) -- 17 direct, 66 total dependents
- [`include/url.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/url.h) -- 20 direct, 66 total dependents
- [`include/css_decl.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/css_decl.h) -- 12 direct, 58 total dependents
- [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/flex_layout.h) -- 13 direct, 57 total dependents
- [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/freedom_config.h) -- 15 direct, 57 total dependents
- [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/css_color.h) -- 15 direct, 56 total dependents
- [`include/css_counter.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/css_counter.h) -- 4 direct, 54 total dependents
- [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/html_parse.h) -- 26 direct, 53 total dependents

## Hotspots (complexity + centrality)

- [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_window.h) -- complexity: 0.2, centrality: 1.0, combined: 0.7
- [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_shared.h) -- complexity: 1.0, centrality: 0.1, combined: 0.5
- [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/tab_internal.h) -- complexity: 0.3, centrality: 0.5, combined: 0.4
- [`src/page_view_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/page_view_internal.h) -- complexity: 0.5, centrality: 0.3, combined: 0.4
- [`src/css_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/css_internal.h) -- complexity: 0.5, centrality: 0.2, combined: 0.4
- [`include/css.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/css.h) -- complexity: 0.4, centrality: 0.3, combined: 0.3
- [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/freedom.c) -- complexity: 0.1, centrality: 0.3, combined: 0.3
- [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/page_view.h) -- complexity: 0.3, centrality: 0.1, combined: 0.2
- [`src/secure_fetch.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/secure_fetch.c) -- complexity: 0.2, centrality: 0.1, combined: 0.2
- [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/js_dom.c) -- complexity: 0.2, centrality: 0.1, combined: 0.2

## Dependency Cycles

Circular dependencies. Refactor to break the cycle.

- [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/js_dom.h) -> [`include/js_location.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/js_location.h) -> [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/js_dom.h)

## Layer Violations

- [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/http_cache.h) (presentation) -> [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/local_store.h) (data_access): presentation must not import data_access
- [`src/http_cache.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/http_cache.c) (presentation) -> [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/disk_store.h) (data_access): presentation must not import data_access
- [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/data_url.h) (data_access): presentation must not import data_access
- [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/data_url.h) (data_access): presentation must not import data_access
- [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/tests/test_about_page.c) (testing) -> [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/about_page.h) (presentation): testing must not import presentation
- [`tests/test_box_tree.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/tests/test_box_tree.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/page_view.h) (presentation): testing must not import presentation
- [`tests/test_chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/tests/test_chrome_layout.c) (testing) -> [`include/chrome_layout.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/chrome_layout.h) (presentation): testing must not import presentation
- [`tests/test_css.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/tests/test_css.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/tests/test_dom_debug.c) (testing) -> [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/flex_layout.h) (presentation): testing must not import presentation
- [`tests/test_dom_debug.c`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/tests/test_dom_debug.c) (testing) -> [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/page_view.h) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`fuzz/fuzz_fb_cmdline.c:7`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/fuzz/fuzz_fb_cmdline.c#L7) `LLVMFuzzerTestOneInput` [UNCHECKED_ALLOC] `cut`: Result of allocator stored in `cut` is never checked against NULL.
- [`fuzz/fuzz_fb_cmdline.c:7`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/fuzz/fuzz_fb_cmdline.c#L7) `LLVMFuzzerTestOneInput` [UNCHECKED_ALLOC] `t`: Result of allocator stored in `t` is never checked against NULL.
- [`gui/bui_boxes.c:869`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_boxes.c#L869) `reconcile_boxes_below` [DEAD_STORE] `n`: `n` assigned at line 869 but never read afterwards.
- [`gui/bui_container.c:1024`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_container.c#L1024) `descriptor` [DEAD_STORE] `sb`: `sb` assigned at line 1024 but never read afterwards.
- [`gui/bui_container.c:1025`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_container.c#L1025) `descriptor` [DEAD_STORE] `sr`: `sr` assigned at line 1025 but never read afterwards.
- [`gui/bui_container.c:1231`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_container.c#L1231) `own` [DEAD_STORE] `ih`: `ih` assigned at line 1231 but never read afterwards.
- [`gui/bui_docflow.c:287`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_docflow.c#L287) `position_boxes` [DEAD_STORE] `gx`: `gx` assigned at line 287 but never read afterwards.
- [`gui/bui_docflow.c:288`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_docflow.c#L288) `position_boxes` [DEAD_STORE] `gy`: `gy` assigned at line 288 but never read afterwards.
- [`gui/bui_docflow.c:290`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_docflow.c#L290) `position_boxes` [DEAD_STORE] `gh`: `gh` assigned at line 290 but never read afterwards.
- [`gui/bui_docflow.c:318`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_docflow.c#L318) `position_boxes` [DEAD_STORE] `default_h`: `default_h` assigned at line 318 but never read afterwards.
