# src: text_shape

*Community 3 | 52 files | cohesion 0.56*

## Definition

This community groups 52 file(s) rooted at `src` with dominant language c (cohesion 0.56). Central symbols: `ASCII`, `BLOCKED`, `CSS_DROPS_REPORT_MAX`, `DOC`, `DU_MAX_ENCODED_LEN`, `EXIT_ERROR`, `EXIT_OK`, `EXIT_USAGE`. Core file: [`src/text_shape.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/text_shape.c) (82 symbols). Documented purpose: libFuzzer harness for the prefetch lookahead scanner (Hito 29). The scanned.

## Files

### `src` (17 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/data_url.c) | c | data_access | 11 | no |
| [`src/freedom.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/freedom.c) | c | utility | 50 | no |
| [`src/host_conf.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/host_conf.c) | c | utility | 9 | no |
| [`src/hostblock.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/hostblock.c) | c | utility | 19 | no |
| [`src/image_loader.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/image_loader.c) | c | utility | 12 | no |

### `include` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h) | h | data_access | 7 | no |
| [`include/host_conf.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h) | h | utility | 9 | no |
| [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/hostblock.h) | h | utility | 10 | no |
| [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/import_map.h) | h | utility | 10 | no |
| [`include/js_policy.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/js_policy.h) | h | business_logic | 7 | no |

### `tests` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/tests/test_data_url.c) | c | testing | 26 | no |
| [`tests/test_host_conf.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/tests/test_host_conf.c) | c | testing | 8 | no |
| [`tests/test_hostblock.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/tests/test_hostblock.c) | c | testing | 24 | no |
| [`tests/test_import_map.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/tests/test_import_map.c) | c | testing | 8 | no |
| [`tests/test_js_policy.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/tests/test_js_policy.c) | c | testing | 5 | no |

### `fuzz` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_data_url.c) | c | data_access | 1 | no |
| [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_import_map.c) | c | utility | 2 | no |
| [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_prefetch.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_text_shape.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_text_shape.c) | c | utility | 4 | no |
| [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_tls_impersonate.c) | c | utility | 0 | no |

*... and 32 more files in this community.*


## Key Symbols

- `worker` (function, [`fuzz/fuzz_data_url.c:6`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_data_url.c#L6)) `* confined tab worker (OP_DECODE_IMAGE_B64) on bytes the parent only sliced, nev`
- `fres` (function, [`fuzz/fuzz_import_map.c:17`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_import_map.c#L17)) `static int fres(void *ctx, const char *base, const char *ref, char *out, size_t`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_import_map.c:24`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_import_map.c#L24)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_prefetch.c:14`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_prefetch.c#L14)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_CAP` (macro, [`fuzz/fuzz_text_shape.c:23`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_text_shape.c#L23)) `#define FZ_CAP`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_text_shape.c:25`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_text_shape.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `glyph` (function, [`fuzz/fuzz_text_shape.c:54`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_text_shape.c#L54)) `* one lacks a glyph (spec/text_shape.md 8);`
- `ASCII` (function, [`fuzz/fuzz_text_shape.c:56`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_text_shape.c#L56)) `* printable ASCII (one run, the requested face) the two must agree. */ double m`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont.c:11`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_webfont.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_GLYPHS` (macro, [`fuzz/fuzz_webfont_register.c:24`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_webfont_register.c#L24)) `#define FZ_GLYPHS`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont_register.c:26`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_webfont_register.c#L26)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_DATA_URL_H` (macro, [`include/data_url.h:2`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L2)) `#define FREEDOM_DATA_URL_H`
- `allocation` (function, [`include/data_url.h:21`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L21)) `* * du_base64_payload does no allocation (it only slices the caller's url string`
- `du_status` (enum, [`include/data_url.h:27`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L27))
- `DU_MAX_ENCODED_LEN` (macro, [`include/data_url.h:43`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L43)) `#define DU_MAX_ENCODED_LEN`
- `du_is_data_url` (function, [`include/data_url.h:46`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L46)) `int du_is_data_url(const char *url);` - 16 MiB of encoded text (~12 MiB decoded) -- generous for any real inline icon/ logo/image, bounding
- `worker` (function, [`include/data_url.h:59`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L59)) `* the confined worker (du_decode). */ du_status du_shape_ok(const char *url);`
- `closed` (function, [`include/data_url.h:65`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h#L65)) `* 4 fails closed (DU_ERR_BAD_BASE64) -- never decodes a partial prefix. * b64/ou`
- `FREEDOM_HOST_CONF_H` (macro, [`include/host_conf.h:2`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L2)) `#define FREEDOM_HOST_CONF_H`
- `HCF_MAX_DIRS` (macro, [`include/host_conf.h:15`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L15)) `#define HCF_MAX_DIRS`
- `HCF_PATH_MAX` (macro, [`include/host_conf.h:16`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L16)) `#define HCF_PATH_MAX`
- `HCF_MAX_FILE_BYTES` (macro, [`include/host_conf.h:18`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L18)) `#define HCF_MAX_FILE_BYTES`
- `hcf_dirs` (struct, [`include/host_conf.h:20`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L20))
- `hcf_search_dirs` (function, [`include/host_conf.h:28`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L28)) `void hcf_search_dirs(const char *env, const char *home, hcf_dirs *out);` - Pure. Fills out with, in order: env (when non-empty), home + "/.config/freedom" (when home is non-em
- `hcf_search_dirs_from_env` (function, [`include/host_conf.h:31`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L31)) `void hcf_search_dirs_from_env(hcf_dirs *out);` - Pure. Fills out with, in order: env (when non-empty), home + "/.config/freedom" (when home is non-em
- `hcf_load_filter` (function, [`include/host_conf.h:35`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L35)) `hb_set *hcf_load_filter(const hcf_dirs *dirs);` - block.conf (BLOCK) + allow.conf (ALLOW) from every directory, cumulative. Missing or * unreadable fi
- `hcf_load_allowlist` (function, [`include/host_conf.h:39`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h#L39)) `hb_set *hcf_load_allowlist(const hcf_dirs *dirs, const char *fname);` - One file (js.conf, allow.conf, ...) from every directory as an ALLOW list. NULL only on * OOM or a N
- `FREEDOM_HOSTBLOCK_H` (macro, [`include/hostblock.h:2`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/hostblock.h#L2)) `#define FREEDOM_HOSTBLOCK_H`
- `hb_set` (type_alias, [`include/hostblock.h:29`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/hostblock.h#L29)) `typedef struct hb_set hb_set;` - caller reads the list files and passes their text in; this module parses them into hash tables and d
- `hb_list` (enum, [`include/hostblock.h:32`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/hostblock.h#L32))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 62
- Cross-boundary resolved imports (EXTRACTED): 48

## Connections

- [EXTRACTED] depends_on community 0 <-> 3 (strength 0.9): Extracted import edge crosses communities: gui/browser_ui.c imports include/data_url.h.

## Risks

- [layer strict] [`gui/browser_ui.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/gui/browser_ui.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h) (data_access)
- [layer strict] [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h) (data_access)
- [layer strict] [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h) (data_access)

## Open Questions

- Why do 48 file(s) lack file-level docs (e.g. [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_data_url.c))? What purpose do they serve?
- What would break if the most connected file in src: text_shape changed?
- Should src: text_shape be split, given cohesion 0.56?

## Sources

- [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_data_url.c)
- [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_import_map.c)
- [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_prefetch.c)
- [`fuzz/fuzz_text_shape.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_text_shape.c)
- [`fuzz/fuzz_tls_impersonate.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_tls_impersonate.c)
- [`fuzz/fuzz_webfont.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_webfont.c)
- [`fuzz/fuzz_webfont_register.c`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/fuzz/fuzz_webfont_register.c)
- [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/data_url.h)
- [`include/host_conf.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/host_conf.h)
- [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/hostblock.h)
- [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/import_map.h)
- [`include/js_policy.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/js_policy.h)
- [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/net_realm.h)
- [`include/perf_trace.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/perf_trace.h)
- [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/prefetch.h)
- [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/text_shape.h)
- [`include/tls_impersonate.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/tls_impersonate.h)
- [`include/webcaps.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/webcaps.h)
- [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/webfont.h)
- [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/bd62ae6a9a22c3a208fe44f1d0734ad026dd2e29/include/webfont_load.h)
- *... and 32 more*
