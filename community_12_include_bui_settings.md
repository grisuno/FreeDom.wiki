# include: bui_settings

*Community 12 | 16 files | cohesion 0.70*

## Definition

This community groups 16 file(s) rooted at `include` with dominant language c (cohesion 0.70). Central symbols: `BROWSER_CLOSED_MAX`, `BROWSER_STATUS_DURATION_MS`, `BROWSER_STATUS_MAX`, `BROWSER_URL_MAX`, `CTL_GAP`, `CTL_H`, `CTL_PAD`, `FREEDOM_ABOUT_PAGE_H`. Core file: [`gui/bui_settings.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c) (64 symbols). Documented purpose: libFuzzer harness for settings_page + about_page (spec/settings_page.md,.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c) | c | utility | 9 | no |
| [`fuzz/fuzz_settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_settings_page.c) | c | presentation | 3 | yes |
| [`gui/bui_settings.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c) | c | infrastructure | 64 | no |
| [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/about_page.h) | h | presentation | 4 | no |
| [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/browser.h) | h | utility | 28 | no |
| [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/settings_page.h) | h | presentation | 35 | no |
| [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/textfield.h) | h | utility | 15 | no |
| [`include/utf8_step.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/utf8_step.h) | h | utility | 4 | no |
| [`src/about_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/about_page.c) | c | presentation | 6 | no |
| [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/browser.c) | c | utility | 52 | no |
| [`src/settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/settings_page.c) | c | presentation | 54 | no |
| [`src/textfield.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/textfield.c) | c | utility | 13 | no |
| [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_about_page.c) | c | testing | 5 | yes |
| [`tests/test_browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_browser.c) | c | testing | 29 | no |
| [`tests/test_settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_settings_page.c) | c | testing | 16 | yes |
| [`tests/test_textfield.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_textfield.c) | c | testing | 9 | no |

## Key Symbols

- `_POSIX_C_SOURCE` (macro, [`fuzz/fuzz_browser.c:8`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L8)) `#define _POSIX_C_SOURCE`
- `SNAP_MAX` (macro, [`fuzz/fuzz_browser.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L17)) `#define SNAP_MAX`
- `pos` (type_alias, [`fuzz/fuzz_browser.c:18`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L18)) `typedef struct snap { size_t n, pos;` - define SNAP_MAX 512
- `snap` (struct, [`fuzz/fuzz_browser.c:19`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L19))
- `snap_free` (function, [`fuzz/fuzz_browser.c:25`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L25)) `static void snap_free(snap *s)`
- `snap_take` (function, [`fuzz/fuzz_browser.c:30`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L30)) `static void snap_take(snap *s, const browser_state *bs)`
- `snap_check` (function, [`fuzz/fuzz_browser.c:41`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L41)) `static void snap_check(const snap *s, const browser_state *bs)`
- `invariants` (function, [`fuzz/fuzz_browser.c:48`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L48)) `static void invariants(const browser_state *bs)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_browser.c:53`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c#L53)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `measure` (function, [`fuzz/fuzz_settings_page.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_settings_page.c#L17)) `static double measure(void *ctx, const char *s, size_t n, stp_font f)`
- `check_wrap` (function, [`fuzz/fuzz_settings_page.c:22`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_settings_page.c#L22)) `static void check_wrap(const char *q, double w)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_settings_page.c:31`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_settings_page.c#L31)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `settings_page` (function, [`gui/bui_settings.c:3`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L3)) `* rectangle comes from settings_page (pure);`
- `_GNU_SOURCE` (macro, [`gui/bui_settings.c:8`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L8)) `#define _GNU_SOURCE`
- `SET_RADIUS` (macro, [`gui/bui_settings.c:16`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L16)) `#define SET_RADIUS`
- `SET_CTL_R` (macro, [`gui/bui_settings.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L17)) `#define SET_CTL_R`
- `SET_DIM` (macro, [`gui/bui_settings.c:18`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L18)) `#define SET_DIM`
- `SET_CARET_W` (macro, [`gui/bui_settings.c:19`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L19)) `#define SET_CARET_W`
- `SET_FIELD_PAD` (macro, [`gui/bui_settings.c:20`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L20)) `#define SET_FIELD_PAD`
- `SET_NOTE_MAX` (macro, [`gui/bui_settings.c:21`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L21)) `#define SET_NOTE_MAX`
- `SET_PI` (macro, [`gui/bui_settings.c:22`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L22)) `#define SET_PI`
- `dir` (type_alias, [`gui/bui_settings.c:23`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L23)) `typedef struct ext_entry { char dir[PATH_MAX];` - define SET_RADIUS   9.0 define SET_CTL_R    6.0 define SET_DIM      0.62 define SET_CARET_W  1.4 def
- `ext_entry` (struct, [`gui/bui_settings.c:24`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L24))
- `settings_panel` (struct, [`gui/bui_settings.c:26`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L26))
- `use_font` (function, [`gui/bui_settings.c:58`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L58)) `static void use_font(cairo_t *cr, stp_font f)`
- `advance` (function, [`gui/bui_settings.c:64`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L64)) `static double advance(cairo_t *cr, const char *s, size_t n)`
- `measure` (function, [`gui/bui_settings.c:75`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L75)) `static double measure(void *ctx, const char *s, size_t n, stp_font f)`
- `list_set` (function, [`gui/bui_settings.c:83`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L83)) `static hb_set *list_set(const browser_window *w, stp_list l)`
- `list_side` (function, [`gui/bui_settings.c:84`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L84)) `static hb_list list_side(stp_list l)`
- `list_window_id` (function, [`gui/bui_settings.c:85`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c#L85)) `static int list_window_id(stp_list l)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 16
- Cross-boundary resolved imports (EXTRACTED): 7

## Connections

- [EXTRACTED] depends_on community 12 <-> 8 (strength 0.9): Extracted import edge crosses communities: gui/bui_settings.c imports gui/bui_shared.h.
- [EXTRACTED] depends_on community 1 <-> 12 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/browser.h.

## Risks

- [layer strict] [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_about_page.c) (testing) -> [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/about_page.h) (presentation)
- [layer strict] [`tests/test_settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_settings_page.c) (testing) -> [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/settings_page.h) (presentation)

## Open Questions

- Why do 13 file(s) lack file-level docs (e.g. [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c))? What purpose do they serve?
- What would break if the most connected file in include: bui_settings changed?
- Should include: bui_settings be split, given cohesion 0.70?

## Sources

- [`fuzz/fuzz_browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_browser.c)
- [`fuzz/fuzz_settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/fuzz/fuzz_settings_page.c)
- [`gui/bui_settings.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/gui/bui_settings.c)
- [`include/about_page.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/about_page.h)
- [`include/browser.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/browser.h)
- [`include/settings_page.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/settings_page.h)
- [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/textfield.h)
- [`include/utf8_step.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/utf8_step.h)
- [`src/about_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/about_page.c)
- [`src/browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/browser.c)
- [`src/settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/settings_page.c)
- [`src/textfield.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/textfield.c)
- [`tests/test_about_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_about_page.c)
- [`tests/test_browser.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_browser.c)
- [`tests/test_settings_page.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_settings_page.c)
- [`tests/test_textfield.c`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/tests/test_textfield.c)
