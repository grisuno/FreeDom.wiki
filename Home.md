# Second Brain

*Last synthesized: 2026-12-12 | 585 files | 21 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `bui_window.h`, `css.h`, `tab_internal.h`. Architecturally it is 6 layers, dominant utility (380 files) across 21 import-based communities. Recorded risk surface: 0 security findings and 1 dependency cycles.

Surprising tissue lives between src: tab_internal, include: tab, src: page_view_internal: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (27% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 585 |
| Symbols | 11608 |
| Resolved imports | 1020 |
| Languages | c, h, py, sh |
| Communities | 21 |
| Doc coverage | 27% (160/585 files) |
| Security findings | 0 |
| Estimated read cost | ~326599 tokens (chars/4, offline so $0) |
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

- [src: tab_internal (84 files, cohesion 0.70)](community_0_src_tab_internal)
- [include: tab (84 files, cohesion 0.54)](community_1_include_tab)
- [src: page_view_internal (68 files, cohesion 0.54)](community_2_src_page_view_internal)
- [src: css_internal (57 files, cohesion 0.68)](community_3_src_css_internal)
- [include: secure_fetch (38 files, cohesion 0.62)](community_4_include_secure_fetch)
- [src: tab_parent (33 files, cohesion 0.67)](community_5_src_tab_parent)
- [src: bui_chrome (29 files, cohesion 0.59)](community_6_src_bui_chrome)
- [src: frame_host (29 files, cohesion 0.56)](community_7_src_frame_host)
- [include: http_cache (28 files, cohesion 0.77)](community_8_include_http_cache)
- [gui (27 files, cohesion 0.96)](community_9_gui)
- [src: freedom_config (25 files, cohesion 0.50)](community_10_src_freedom_config)
- [src: text_shape (17 files, cohesion 0.49)](community_11_src_text_shape)
- [include: browser (11 files, cohesion 0.67)](community_12_include_browser)
- [include: download (8 files, cohesion 0.78)](community_13_include_download)
- [include: pres_hints (7 files, cohesion 0.60)](community_14_include_pres_hints)
- [src: page_view (5 files, cohesion 0.80)](community_15_src_page_view)
- [include: media_probe (4 files, cohesion 0.75)](community_16_include_media_probe)
- [tools (4 files, cohesion 1.00)](community_17_tools)
- [include: sha2 (3 files, cohesion 0.67)](community_18_include_sha2)
- [include: subreq_batch (3 files, cohesion 0.67)](community_19_include_subreq_batch)
- [orphans (21 files, cohesion 0.00)](community_20_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_window.h) | 171.0 |
| [`include/css.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/css.h) | 104.9 |
| [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/tab_internal.h) | 101.9 |
| [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_shared.h) | 90.1 |
| [`src/page_view_internal.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/page_view_internal.h) | 69.9 |

## Strongest Connections

- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 10 -> 0: depends_on (strength 0.9, EXTRACTED)
- 10 -> 2: depends_on (strength 0.9, EXTRACTED)
- 6 -> 0: depends_on (strength 0.9, EXTRACTED)
- 6 -> 10: depends_on (strength 0.9, EXTRACTED)
- 6 -> 4: depends_on (strength 0.9, EXTRACTED)
- 9 -> 1: depends_on (strength 0.9, EXTRACTED)
- 2 -> 6: depends_on (strength 0.9, EXTRACTED)
- 6 -> 3: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
