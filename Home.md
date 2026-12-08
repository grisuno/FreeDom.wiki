# Second Brain

*Last synthesized: 2026-12-08 | 536 files | 20 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `bui_window.h`, `css.h`, `tab_internal.h`. Architecturally it is 6 layers, dominant utility (341 files) across 20 import-based communities. Recorded risk surface: 0 security findings and 1 dependency cycles.

Surprising tissue lives between include: tab, src: tab_internal, src: css_internal: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (24% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 536 |
| Symbols | 11030 |
| Resolved imports | 930 |
| Languages | c, h, py, sh |
| Communities | 20 |
| Doc coverage | 24% (131/536 files) |
| Security findings | 0 |
| Estimated read cost | ~305841 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 2: `test_css.c`, `test_page_view.c` |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target freedom-0.0.3
```

## Concept Wiki

- [include: tab (84 files, cohesion 0.55)](community_0_include_tab)
- [src: tab_internal (70 files, cohesion 0.67)](community_1_src_tab_internal)
- [src: css_internal (57 files, cohesion 0.68)](community_2_src_css_internal)
- [src: text_shape (52 files, cohesion 0.56)](community_3_src_text_shape)
- [src: page_view_internal (48 files, cohesion 0.54)](community_4_src_page_view_internal)
- [include: bui_chrome (34 files, cohesion 0.62)](community_5_include_bui_chrome)
- [include: http_cache (28 files, cohesion 0.77)](community_6_include_http_cache)
- [include: freedom_config (27 files, cohesion 0.50)](community_7_include_freedom_config)
- [include: secure_fetch (24 files, cohesion 0.62)](community_8_include_secure_fetch)
- [gui (23 files, cohesion 0.96)](community_9_gui)
- [include: browser (18 files, cohesion 0.55)](community_10_include_browser)
- [src: media_decoder (14 files, cohesion 0.58)](community_11_src_media_decoder)
- [include: download (8 files, cohesion 0.78)](community_12_include_download)
- [include: fb_cmdline (7 files, cohesion 0.46)](community_13_include_fb_cmdline)
- [include: pres_hints (7 files, cohesion 0.60)](community_14_include_pres_hints)
- [include: media_probe (4 files, cohesion 0.75)](community_15_include_media_probe)
- [tools (4 files, cohesion 1.00)](community_16_tools)
- [include: sha2 (3 files, cohesion 0.67)](community_17_include_sha2)
- [include: subreq_batch (3 files, cohesion 0.67)](community_18_include_subreq_batch)
- [orphans (21 files, cohesion 0.00)](community_19_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`gui/bui_window.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_window.h) | 170.5 |
| [`include/css.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/include/css.h) | 104.8 |
| [`src/tab_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/tab_internal.h) | 99.6 |
| [`gui/bui_shared.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/gui/bui_shared.h) | 80.1 |
| [`src/css_internal.h`](https://github.com/grisuno/FreeDom/blob/12d4123d393c8d05dac55f30953d5a09daa82b2e/src/css_internal.h) | 67.5 |

## Strongest Connections

- 4 -> 2: depends_on (strength 0.9, EXTRACTED)
- 4 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 4: depends_on (strength 0.9, EXTRACTED)
- 5 -> 1: depends_on (strength 0.9, EXTRACTED)
- 5 -> 7: depends_on (strength 0.9, EXTRACTED)
- 9 -> 0: depends_on (strength 0.9, EXTRACTED)
- 4 -> 5: depends_on (strength 0.9, EXTRACTED)
- 5 -> 2: depends_on (strength 0.9, EXTRACTED)
- 0 -> 1: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
