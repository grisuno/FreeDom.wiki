# src: prefetch

*Community 13 | 17 files | cohesion 0.55*

## Definition

This community groups 17 file(s) rooted at `src` with dominant language c (cohesion 0.55). Central symbols: `DOC`, `FREEDOM_IMPORT_MAP_H`, `FREEDOM_LINK_NAV_H`, `FREEDOM_LINK_PREVIEW_H`, `FREEDOM_PREFETCH_H`, `IM_MAX_DEPTH`, `IM_MAX_ENTRIES`, `IM_MAX_SCOPES`. Core file: [`src/prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/prefetch.c) (30 symbols). Documented purpose: Fuzzer for link_preview (spec/link_preview.md): input = base NUL href. The status text.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_import_map.c) | c | utility | 2 | no |
| [`fuzz/fuzz_link_preview.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_link_preview.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_prefetch.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_url.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_url.c) | c | utility | 2 | no |
| [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h) | h | utility | 10 | no |
| [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h) | h | utility | 11 | no |
| [`include/link_preview.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_preview.h) | h | utility | 6 | no |
| [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/prefetch.h) | h | utility | 28 | no |
| [`src/import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/import_map.c) | c | utility | 22 | no |
| [`src/link_nav.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/link_nav.c) | c | utility | 10 | no |
| [`src/link_preview.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/link_preview.c) | c | utility | 7 | yes |
| [`src/page_load.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/page_load.c) | c | presentation | 16 | no |
| [`src/prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/prefetch.c) | c | utility | 30 | no |
| [`tests/test_import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_import_map.c) | c | testing | 8 | no |
| [`tests/test_link_nav.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_link_nav.c) | c | testing | 22 | no |
| [`tests/test_link_preview.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_link_preview.c) | c | testing | 13 | yes |
| [`tests/test_prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_prefetch.c) | c | testing | 19 | yes |

## Key Symbols

- `fres` (function, [`fuzz/fuzz_import_map.c:17`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_import_map.c#L17)) `static int fres(void *ctx, const char *base, const char *ref, char *out, size_t`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_import_map.c:24`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_import_map.c#L24)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_link_preview.c:11`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_link_preview.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_prefetch.c:14`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_prefetch.c#L14)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `check_split` (function, [`fuzz/fuzz_url.c:31`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_url.c#L31)) `static void check_split(const char *url)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_url.c:59`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_url.c#L59)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_IMPORT_MAP_H` (macro, [`include/import_map.h:2`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L2)) `#define FREEDOM_IMPORT_MAP_H`
- `algorithm` (function, [`include/import_map.h:13`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L13)) `* resolution algorithm (scopes, exact and prefix matches). URL resolution is the`
- `IM_MAX_TEXT` (macro, [`include/import_map.h:17`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L17)) `#define IM_MAX_TEXT`
- `IM_MAX_ENTRIES` (macro, [`include/import_map.h:18`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L18)) `#define IM_MAX_ENTRIES`
- `IM_MAX_SCOPES` (macro, [`include/import_map.h:19`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L19)) `#define IM_MAX_SCOPES`
- `im_map` (type_alias, [`include/import_map.h:23`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L23)) `typedef struct im_map im_map;`
- `map` (function, [`include/import_map.h:28`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L28)) `* map (fail closed = no mapping). NULL only on OOM. */ im_map *im_parse(const ch`
- `im_resolve` (function, [`include/import_map.h:33`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L33)) `int im_resolve(const im_map *m, const char *base, const char *specifier, im_url_` - Resolves specifier as imported from base (the importing module's URL). 0 with the * absolute URL in
- `im_count` (function, [`include/import_map.h:37`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L37)) `size_t im_count(const im_map *m);` - Resolves specifier as imported from base (the importing module's URL). 0 with the * absolute URL in
- `im_free` (function, [`include/import_map.h:40`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h#L40)) `void im_free(im_map *m);` - Resolves specifier as imported from base (the importing module's URL). 0 with the * absolute URL in
- `FREEDOM_LINK_NAV_H` (macro, [`include/link_nav.h:2`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L2)) `#define FREEDOM_LINK_NAV_H`
- `LN_MAX_TARGET` (macro, [`include/link_nav.h:33`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L33)) `#define LN_MAX_TARGET`
- `dropped` (function, [`include/link_nav.h:36`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L36)) `* A longer fragment is dropped (stored as "");`
- `LN_MAX_FRAGMENT` (macro, [`include/link_nav.h:38`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L38)) `#define LN_MAX_FRAGMENT`
- `ln_action` (enum, [`include/link_nav.h:40`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L40))
- `ln_target_kind` (enum, [`include/link_nav.h:46`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L46))
- `ln_block_reason` (enum, [`include/link_nav.h:54`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L54)) - Why a reference was blocked, for a precise user-facing notice and for * agent-friendly structured ou
- `action` (type_alias, [`include/link_nav.h:61`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L61)) `typedef struct ln_result { ln_action action;`
- `ln_result` (struct, [`include/link_nav.h:62`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L62))
- `ln_status` (enum, [`include/link_nav.h:70`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L70))
- `ln_block_reason_text` (function, [`include/link_nav.h:85`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h#L85)) `const char *ln_block_reason_text(ln_block_reason reason);` - Stable, short English notice for a block reason (e.g. for a UI toast or agent * output). Never NULL;
- `FREEDOM_LINK_PREVIEW_H` (macro, [`include/link_preview.h:2`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_preview.h#L2)) `#define FREEDOM_LINK_PREVIEW_H`
- `LP_TEXT_MAX` (macro, [`include/link_preview.h:21`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_preview.h#L21)) `#define LP_TEXT_MAX`
- `lp_kind` (enum, [`include/link_preview.h:23`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_preview.h#L23))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 17
- Cross-boundary resolved imports (EXTRACTED): 14

## Connections

- [EXTRACTED] depends_on community 13 <-> 0 (strength 0.9): Extracted import edge crosses communities: fuzz/fuzz_url.c imports include/url.h.
- [EXTRACTED] depends_on community 9 <-> 13 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui_internal.h imports include/link_preview.h.
- [EXTRACTED] depends_on community 1 <-> 13 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/link_nav.h.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 12 file(s) lack file-level docs (e.g. [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_import_map.c))? What purpose do they serve?
- What would break if the most connected file in src: prefetch changed?
- Should src: prefetch be split, given cohesion 0.55?

## Sources

- [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_import_map.c)
- [`fuzz/fuzz_link_preview.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_link_preview.c)
- [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_prefetch.c)
- [`fuzz/fuzz_url.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/fuzz/fuzz_url.c)
- [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/import_map.h)
- [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_nav.h)
- [`include/link_preview.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/link_preview.h)
- [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/include/prefetch.h)
- [`src/import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/import_map.c)
- [`src/link_nav.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/link_nav.c)
- [`src/link_preview.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/link_preview.c)
- [`src/page_load.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/page_load.c)
- [`src/prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/src/prefetch.c)
- [`tests/test_import_map.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_import_map.c)
- [`tests/test_link_nav.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_link_nav.c)
- [`tests/test_link_preview.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_link_preview.c)
- [`tests/test_prefetch.c`](https://github.com/grisuno/FreeDom/blob/2e47a89b156867917575c91e795115e698cc311c/tests/test_prefetch.c)
