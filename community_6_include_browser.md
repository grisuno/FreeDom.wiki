# include: browser

*Community 6 | 27 files | cohesion 0.59*

## Definition

This community groups 27 file(s) rooted at `include` with dominant language c (cohesion 0.59). Central symbols: `BROWSER_CLOSED_MAX`, `BROWSER_STATUS_DURATION_MS`, `BROWSER_STATUS_MAX`, `BROWSER_URL_MAX`, `FREEDOM_ABOUT_PAGE_H`, `FREEDOM_BROWSER_H`, `FREEDOM_HOSTBLOCK_H`, `FREEDOM_HOST_CONF_H`. Core file: [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/browser.c) (51 symbols). Documented purpose: libFuzzer harness for settings_page + about_page (spec/settings_page.md,.

## Files

### `include` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h) | h | presentation | 4 | no |
| [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h) | h | utility | 28 | no |
| [`include/host_conf.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/host_conf.h) | h | utility | 9 | no |
| [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/hostblock.h) | h | utility | 10 | no |
| [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/media_decoder.h) | h | utility | 12 | no |
| [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/os_sandbox.h) | h | utility | 12 | no |

### `src` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/about_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/about_page.c) | c | presentation | 6 | no |
| [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/browser.c) | c | utility | 51 | no |
| [`src/host_conf.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/host_conf.c) | c | utility | 9 | no |
| [`src/hostblock.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/hostblock.c) | c | utility | 19 | no |
| [`src/media_decoder.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c) | c | utility | 15 | no |
| [`src/os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c) | c | utility | 31 | no |

### `tests` (8 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_about_page.c) | c | testing | 5 | yes |
| [`tests/test_browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_browser.c) | c | testing | 28 | no |
| [`tests/test_host_conf.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_host_conf.c) | c | testing | 8 | no |
| [`tests/test_hostblock.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_hostblock.c) | c | testing | 24 | no |
| [`tests/test_media_decoder.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_media_decoder.c) | c | testing | 6 | no |
| [`tests/test_os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_os_sandbox.c) | c | testing | 19 | no |

### `fuzz` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c) | c | utility | 9 | no |
| [`fuzz/fuzz_settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_settings_page.c) | c | presentation | 1 | yes |

*... and 7 more files in this community.*


## Key Symbols

- `_POSIX_C_SOURCE` (macro, [`fuzz/fuzz_browser.c:8`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L8)) `#define _POSIX_C_SOURCE`
- `SNAP_MAX` (macro, [`fuzz/fuzz_browser.c:17`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L17)) `#define SNAP_MAX`
- `pos` (type_alias, [`fuzz/fuzz_browser.c:18`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L18)) `typedef struct snap { size_t n, pos;` - define SNAP_MAX 512
- `snap` (struct, [`fuzz/fuzz_browser.c:19`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L19))
- `snap_free` (function, [`fuzz/fuzz_browser.c:25`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L25)) `static void snap_free(snap *s)`
- `snap_take` (function, [`fuzz/fuzz_browser.c:30`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L30)) `static void snap_take(snap *s, const browser_state *bs)`
- `snap_check` (function, [`fuzz/fuzz_browser.c:41`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L41)) `static void snap_check(const snap *s, const browser_state *bs)`
- `invariants` (function, [`fuzz/fuzz_browser.c:48`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L48)) `static void invariants(const browser_state *bs)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_browser.c:53`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c#L53)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_settings_page.c:18`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_settings_page.c#L18)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_ABOUT_PAGE_H` (macro, [`include/about_page.h:2`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h#L2)) `#define FREEDOM_ABOUT_PAGE_H`
- `ab_page` (enum, [`include/about_page.h:14`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h#L14))
- `ab_query_len` (function, [`include/about_page.h:28`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h#L28)) `unsigned long ab_query_len(const char *query);` - Classifies url (case-insensitive name). The name may be followed only by the end, "?query" or "#frag
- `ab_canonical` (function, [`include/about_page.h:31`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h#L31)) `const char *ab_canonical(ab_page p);` - Classifies url (case-insensitive name). The name may be followed only by the end, "?query" or "#frag
- `FREEDOM_BROWSER_H` (macro, [`include/browser.h:2`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L2)) `#define FREEDOM_BROWSER_H`
- `BROWSER_URL_MAX` (macro, [`include/browser.h:21`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L21)) `#define BROWSER_URL_MAX`
- `BROWSER_STATUS_MAX` (macro, [`include/browser.h:24`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L24)) `#define BROWSER_STATUS_MAX`
- `BROWSER_STATUS_DURATION_MS` (macro, [`include/browser.h:25`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L25)) `#define BROWSER_STATUS_DURATION_MS`
- `browser_state` (struct, [`include/browser.h:27`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L27))
- `browser_status` (enum, [`include/browser.h:65`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L65))
- `state` (function, [`include/browser.h:76`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L76)) `* state (frees old history and page buffers). */ browser_status browser_init(bro`
- `browser_free` (function, [`include/browser.h:80`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L80)) `void browser_free(browser_state *bs);` - Zero-initialise or reset a state. Safe to call on an already-initialised * state (frees old history
- `browser_set_page` (function, [`include/browser.h:85`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L85)) `* browser_set_page() with the result. */ browser_status browser_navigate(browser`
- `one` (function, [`include/browser.h:104`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L104)) `* A navigate while pending first aborts the pending one (the new one replaces it`
- `browser_commit_pending` (function, [`include/browser.h:107`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L107)) `void browser_commit_pending(browser_state *bs);` - Provisional navigation (spec/browser.md 3c). commit: the document (or its error page) landed -- the
- `browser_abort_pending` (function, [`include/browser.h:108`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L108)) `int browser_abort_pending(browser_state *bs);`
- `browser_has_pending` (function, [`include/browser.h:109`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L109)) `int browser_has_pending(const browser_state *bs);`
- `browser_entry_doc` (function, [`include/browser.h:112`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L112)) `int browser_entry_doc(const browser_state *bs, size_t pos);` - Provisional navigation (spec/browser.md 3c). commit: the document (or its error page) landed -- the
- `browser_doc_index` (function, [`include/browser.h:116`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L116)) `int browser_doc_index(const browser_state *bs);` - Index of the current entry within its document's contiguous run of entries (0 for * the entry the do
- `browser_set_entry_scroll` (function, [`include/browser.h:122`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h#L122)) `void browser_set_entry_scroll(browser_state *bs, double scroll);` - Scroll offset of the CURRENT entry (spec/anchor.md 3): set it when leaving an entry, read it when a

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 26
- Cross-boundary resolved imports (EXTRACTED): 18

## Connections

- [EXTRACTED] depends_on community 0 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/browser.h.

## Risks

- [layer strict] [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_about_page.c) (testing) -> [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h) (presentation)
- [layer strict] [`tests/test_renderer.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_renderer.c) (testing) -> [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/renderer.h) (presentation)
- [layer strict] [`tests/test_settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_settings_page.c) (testing) -> [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/settings_page.h) (presentation)

## Open Questions

- Why do 23 file(s) lack file-level docs (e.g. [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c))? What purpose do they serve?
- What would break if the most connected file in include: browser changed?
- Should include: browser be split, given cohesion 0.59?

## Sources

- [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_browser.c)
- [`fuzz/fuzz_settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/fuzz/fuzz_settings_page.c)
- [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/about_page.h)
- [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/browser.h)
- [`include/host_conf.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/host_conf.h)
- [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/hostblock.h)
- [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/media_decoder.h)
- [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/os_sandbox.h)
- [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/renderer.h)
- [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/settings_page.h)
- [`include/util.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/util.h)
- [`src/about_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/about_page.c)
- [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/browser.c)
- [`src/host_conf.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/host_conf.c)
- [`src/hostblock.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/hostblock.c)
- [`src/media_decoder.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c)
- [`src/os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c)
- [`src/renderer.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/renderer.c)
- [`src/settings_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/settings_page.c)
- [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/tests/test_about_page.c)
- *... and 7 more*
