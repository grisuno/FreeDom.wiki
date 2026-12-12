# src: bui_chrome

*Community 6 | 29 files | cohesion 0.59*

## Definition

This community groups 29 file(s) rooted at `src` with dominant language c (cohesion 0.59). Central symbols: `AM_GAP_Y`, `AM_MAX_ROWS`, `AM_N`, `AM_PAD`, `AM_PANEL_W`, `AM_ROW_H`, `AM_ROW_MIN_H`, `AM_SEP_H`. Core file: [`gui/bui_chrome.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_chrome.c) (71 symbols). Documented purpose: libFuzzer harness for app_menu (spec/app_menu.md): hostile geometry (window sizes,.

## Files

### `src` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/app_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/app_menu.c) | c | utility | 10 | no |
| [`src/chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/chrome_layout.c) | c | presentation | 22 | yes |
| [`src/import_map.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/import_map.c) | c | utility | 22 | no |
| [`src/link_nav.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/link_nav.c) | c | utility | 10 | no |

### `fuzz` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_app_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_app_menu.c) | c | utility | 3 | yes |
| [`fuzz/fuzz_chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_chrome_layout.c) | c | presentation | 3 | yes |
| [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_import_map.c) | c | utility | 2 | no |
| [`fuzz/fuzz_link_preview.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_link_preview.c) | c | utility | 1 | yes |

### `include` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/app_menu.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/app_menu.h) | h | utility | 25 | no |
| [`include/chrome_layout.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/chrome_layout.h) | h | presentation | 44 | no |
| [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/import_map.h) | h | utility | 10 | no |
| [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/link_nav.h) | h | utility | 11 | no |

### `tests` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_app_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_app_menu.c) | c | testing | 8 | yes |
| [`tests/test_chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_chrome_layout.c) | c | testing | 20 | yes |
| [`tests/test_import_map.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_import_map.c) | c | testing | 8 | no |
| [`tests/test_link_nav.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_link_nav.c) | c | testing | 22 | no |

### `gui` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`gui/browser_ui_internal.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h) | h | presentation | 28 | no |
| [`gui/bui_chrome.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_chrome.c) | c | utility | 71 | no |
| [`gui/bui_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_menu.c) | c | utility | 12 | no |
| [`gui/bui_theme.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_theme.c) | c | utility | 6 | no |

*... and 9 more files in this community.*


## Key Symbols

- `take` (function, [`fuzz/fuzz_app_menu.c:13`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_app_menu.c#L13)) `static double take(const uint8_t **p, size_t *n)`
- `finite_rect` (function, [`fuzz/fuzz_app_menu.c:19`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_app_menu.c#L19)) `static void finite_rect(am_rect r)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_app_menu.c:23`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_app_menu.c#L23)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `take_double` (function, [`fuzz/fuzz_chrome_layout.c:15`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_chrome_layout.c#L15)) `static double take_double(const uint8_t **p, size_t *n)`
- `check_rect` (function, [`fuzz/fuzz_chrome_layout.c:25`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_chrome_layout.c#L25)) `static void check_rect(chl_rect r)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_chrome_layout.c:30`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_chrome_layout.c#L30)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fres` (function, [`fuzz/fuzz_import_map.c:17`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_import_map.c#L17)) `static int fres(void *ctx, const char *base, const char *ref, char *out, size_t`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_import_map.c:24`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_import_map.c#L24)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_link_preview.c:11`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_link_preview.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_prefetch.c:14`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_prefetch.c#L14)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `check_split` (function, [`fuzz/fuzz_url.c:31`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_url.c#L31)) `static void check_split(const char *url)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_url.c:59`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_url.c#L59)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_BROWSER_UI_INTERNAL_H` (macro, [`gui/browser_ui_internal.h:2`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L2)) `#define FREEDOM_BROWSER_UI_INTERNAL_H`
- `UI_FONT_SIZE` (macro, [`gui/browser_ui_internal.h:30`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L30)) `#define UI_FONT_SIZE`
- `UI_TEXT_MARGIN` (macro, [`gui/browser_ui_internal.h:31`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L31)) `#define UI_TEXT_MARGIN`
- `UI_HEADING_LEVELS` (macro, [`gui/browser_ui_internal.h:32`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L32)) `#define UI_HEADING_LEVELS`
- `b` (type_alias, [`gui/browser_ui_internal.h:40`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L40)) `typedef struct ui_rgb { double r, g, b;` - -- presentation theme ---  Every font size, spacing and colour the renderer uses, gathered in one pl
- `ui_rgb` (struct, [`gui/browser_ui_internal.h:41`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L41))
- `body_font` (type_alias, [`gui/browser_ui_internal.h:42`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L42)) `typedef struct ui_theme { double body_font;`
- `ui_theme` (struct, [`gui/browser_ui_internal.h:43`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L43))
- `ui_theme_mode` (enum, [`gui/browser_ui_internal.h:107`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L107)) - ui_rgb url_caret; ui_rgb url_select_bg; ui_rgb accent;          /* focus ring of the URL pill, activ
- `set_rgb` (function, [`gui/browser_ui_internal.h:120`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L120)) `void set_rgb(cairo_t *cr, ui_rgb c);` - /* Selectable palettes for the options menu. typedef enum ui_theme_mode { UI_THEME_LIGHT = 0, UI_THE
- `BUI_CHROME_FONT` (macro, [`gui/browser_ui_internal.h:127`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L127)) `#define BUI_CHROME_FONT`
- `BUI_CHROME_FONT_SIZE` (macro, [`gui/browser_ui_internal.h:128`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L128)) `#define BUI_CHROME_FONT_SIZE`
- `BUI_URL_FONT_SIZE` (macro, [`gui/browser_ui_internal.h:129`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L129)) `#define BUI_URL_FONT_SIZE`
- `bui_chrome_view` (struct, [`gui/browser_ui_internal.h:132`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L132)) - ui_theme ui_theme_for(int mode);          /* maps a ui_theme_mode to a palette ui_rgb   rgb_from_pac
- `bui_find_view` (struct, [`gui/browser_ui_internal.h:151`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L151)) - const char *const *titles;       /* tab_count titles (never NULL entries) const int         *tab_loa
- `bui_paint_findbar` (function, [`gui/browser_ui_internal.h:164`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L164)) `void bui_paint_findbar(cairo_t *cr, const bui_find_view *v);`
- `bui_chrome_font` (function, [`gui/browser_ui_internal.h:166`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L166)) `void bui_chrome_font(cairo_t *cr, double size);`
- `bui_paint_chrome` (function, [`gui/browser_ui_internal.h:168`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h#L168)) `void bui_paint_chrome(cairo_t *cr, const bui_chrome_view *v);` - const char        *text;        /* query size_t             len, cursor; int                focused;

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 29
- Cross-boundary resolved imports (EXTRACTED): 20

## Connections

- [EXTRACTED] depends_on community 6 <-> 0 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_url.c imports include/url.h.
- [EXTRACTED] depends_on community 6 <-> 10 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui_internal.h imports include/freedom_config.h.
- [EXTRACTED] depends_on community 6 <-> 4 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui_internal.h imports include/video_controls.h.
- [EXTRACTED] depends_on community 2 <-> 6 (strength 0.9): Extracted import edge crosses communities: gui/bui_mask_img.c imports gui/browser_ui_internal.h.
- [EXTRACTED] depends_on community 6 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/bui_theme.c imports include/css_color.h.

## Risks

- [layer strict] [`tests/test_chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/tests/test_chrome_layout.c) (testing) -> [`include/chrome_layout.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/chrome_layout.h) (presentation)

## Open Questions

- Why do 19 file(s) lack file-level docs (e.g. [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_import_map.c))? What purpose do they serve?
- What would break if the most connected file in src: bui_chrome changed?
- Should src: bui_chrome be split, given cohesion 0.59?

## Sources

- [`fuzz/fuzz_app_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_app_menu.c)
- [`fuzz/fuzz_chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_chrome_layout.c)
- [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_import_map.c)
- [`fuzz/fuzz_link_preview.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_link_preview.c)
- [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_prefetch.c)
- [`fuzz/fuzz_url.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/fuzz/fuzz_url.c)
- [`gui/browser_ui_internal.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/browser_ui_internal.h)
- [`gui/bui_chrome.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_chrome.c)
- [`gui/bui_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_menu.c)
- [`gui/bui_theme.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/gui/bui_theme.c)
- [`include/app_menu.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/app_menu.h)
- [`include/chrome_layout.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/chrome_layout.h)
- [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/import_map.h)
- [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/link_nav.h)
- [`include/link_preview.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/link_preview.h)
- [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/include/prefetch.h)
- [`src/app_menu.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/app_menu.c)
- [`src/chrome_layout.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/chrome_layout.c)
- [`src/import_map.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/import_map.c)
- [`src/link_nav.c`](https://github.com/grisuno/FreeDom/blob/654add2c8ebb4285ebd454622555d25916c8585f/src/link_nav.c)
- *... and 9 more*
