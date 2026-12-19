# Second Brain

*Last synthesized: 2026-12-19 | 701 files | 23 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `bui_window.h`, `bui_shared.h`, `tab_internal.h`. Architecturally it is 6 layers, dominant utility (470 files) across 23 import-based communities. Recorded risk surface: 0 security findings and 1 dependency cycles.

Surprising tissue lives between src: tab_internal, include: tab, src: css_internal: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (28% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 701 |
| Symbols | 13770 |
| Resolved imports | 1225 |
| Languages | c, h, inc, js, py, sh |
| Communities | 23 |
| Doc coverage | 28% (196/701 files) |
| Security findings | 0 |
| Estimated read cost | ~396977 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 4: `test_css.c`, `test_js_dom.c`, `test_page_view.c`, `test_tab.c` |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target freedom-0.0.3
```

## Concept Wiki

- [src: tab_internal (104 files, cohesion 0.71)](community_0_src_tab_internal)
- [include: tab (104 files, cohesion 0.57)](community_1_include_tab)
- [src: css_internal (72 files, cohesion 0.70)](community_2_src_css_internal)
- [src: page_view_internal (61 files, cohesion 0.50)](community_3_src_page_view_internal)
- [src: ext_api (44 files, cohesion 0.66)](community_4_src_ext_api)
- [src: text_shape (36 files, cohesion 0.53)](community_5_src_text_shape)
- [src: secure_fetch (34 files, cohesion 0.70)](community_6_src_secure_fetch)
- [gui (34 files, cohesion 0.89)](community_7_gui)
- [include: http_cache (32 files, cohesion 0.78)](community_8_include_http_cache)
- [include: bui_chrome (27 files, cohesion 0.59)](community_9_include_bui_chrome)
- [src: page_view (25 files, cohesion 0.55)](community_10_src_page_view)
- [src: tab_parent (21 files, cohesion 0.67)](community_11_src_tab_parent)
- [src: prefetch (17 files, cohesion 0.55)](community_12_src_prefetch)
- [include: bui_settings (16 files, cohesion 0.70)](community_13_include_bui_settings)
- [include: mse_player (13 files, cohesion 0.67)](community_14_include_mse_player)
- [include: fb_cmdline (11 files, cohesion 0.42)](community_15_include_fb_cmdline)
- [src: tab_child_ev (7 files, cohesion 0.67)](community_16_src_tab_child_ev)
- [include: media_probe (4 files, cohesion 0.75)](community_17_include_media_probe)
- [include: sel_syntax (4 files, cohesion 0.75)](community_18_include_sel_syntax)
- [tools (4 files, cohesion 1.00)](community_19_tools)
- [include: sha2 (3 files, cohesion 0.67)](community_20_include_sha2)
- [include: subreq_batch (3 files, cohesion 0.67)](community_21_include_subreq_batch)
- [orphans (25 files, cohesion 0.00)](community_22_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/gui/bui_window.h) | 185.8 |
| [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/gui/bui_shared.h) | 118.1 |
| [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab_internal.h) | 115.4 |
| [`include/css.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/css.h) | 112.9 |
| [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/js_sandbox.h) | 85.8 |

## Strongest Connections

- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 3 -> 0: depends_on (strength 0.9, EXTRACTED)
- 4 -> 2: depends_on (strength 0.9, EXTRACTED)
- 10 -> 0: depends_on (strength 0.9, EXTRACTED)
- 1 -> 2: depends_on (strength 0.9, EXTRACTED)
- 12 -> 0: depends_on (strength 0.9, EXTRACTED)
- 7 -> 3: depends_on (strength 0.9, EXTRACTED)
- 9 -> 3: depends_on (strength 0.9, EXTRACTED)
- 9 -> 12: depends_on (strength 0.9, EXTRACTED)
- 8 -> 7: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
