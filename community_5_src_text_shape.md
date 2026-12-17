# src: text_shape

*Community 5 | 44 files | cohesion 0.54*

## Definition

This community groups 44 file(s) rooted at `src` with dominant language c (cohesion 0.54). Central symbols: `ACCEPT_DOC`, `ACCEPT_FONT`, `ACCEPT_IMAGE`, `ACCEPT_MEDIA`, `ASCII`, `DOC`, `DU_MAX_ENCODED_LEN`, `FREEDOM_DATA_URL_H`. Core file: [`src/text_shape.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/text_shape.c) (82 symbols). Documented purpose: libFuzzer harness for hls (spec/hls.md): hostile playlist text, hostile.

## Files

### `src` (14 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/data_url.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c) | c | data_access | 11 | no |
| [`src/hls.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/hls.c) | c | utility | 20 | no |
| [`src/image_loader.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/image_loader.c) | c | utility | 12 | no |
| [`src/import_map.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/import_map.c) | c | utility | 22 | no |
| [`src/link_sheets.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/link_sheets.c) | c | utility | 18 | no |

### `include` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h) | h | data_access | 7 | no |
| [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h) | h | utility | 11 | no |
| [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/import_map.h) | h | utility | 10 | no |
| [`include/link_sheets.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/link_sheets.h) | h | utility | 15 | no |
| [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/prefetch.h) | h | utility | 28 | no |

### `tests` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_data_url.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/tests/test_data_url.c) | c | testing | 26 | no |
| [`tests/test_hls.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/tests/test_hls.c) | c | testing | 25 | no |
| [`tests/test_import_map.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/tests/test_import_map.c) | c | testing | 8 | no |
| [`tests/test_link_sheets.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/tests/test_link_sheets.c) | c | testing | 4 | yes |
| [`tests/test_prefetch.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/tests/test_prefetch.c) | c | testing | 19 | yes |

### `fuzz` (9 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_data_url.c) | c | data_access | 1 | no |
| [`fuzz/fuzz_hls.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_hls.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_import_map.c) | c | utility | 2 | no |
| [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_prefetch.c) | c | utility | 1 | yes |
| [`fuzz/fuzz_req_meta.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_req_meta.c) | c | utility | 2 | yes |

*... and 24 more files in this community.*


## Key Symbols

- `worker` (function, [`fuzz/fuzz_data_url.c:6`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_data_url.c#L6)) `* confined tab worker (OP_DECODE_IMAGE_B64) on bytes the parent only sliced, nev`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_hls.c:13`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_hls.c#L13)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `fres` (function, [`fuzz/fuzz_import_map.c:17`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_import_map.c#L17)) `static int fres(void *ctx, const char *base, const char *ref, char *out, size_t`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_import_map.c:24`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_import_map.c#L24)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_prefetch.c:14`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_prefetch.c#L14)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `check_value` (function, [`fuzz/fuzz_req_meta.c:10`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_req_meta.c#L10)) `static void check_value(const char *v)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_req_meta.c:19`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_req_meta.c#L19)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_CAP` (macro, [`fuzz/fuzz_text_shape.c:23`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_text_shape.c#L23)) `#define FZ_CAP`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_text_shape.c:25`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_text_shape.c#L25)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `glyph` (function, [`fuzz/fuzz_text_shape.c:54`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_text_shape.c#L54)) `* one lacks a glyph (spec/text_shape.md 8);`
- `ASCII` (function, [`fuzz/fuzz_text_shape.c:56`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_text_shape.c#L56)) `* printable ASCII (one run, the requested face) the two must agree. */ double m`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont.c:11`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_webfont.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FZ_GLYPHS` (macro, [`fuzz/fuzz_webfont_register.c:24`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_webfont_register.c#L24)) `#define FZ_GLYPHS`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_webfont_register.c:26`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_webfont_register.c#L26)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_DATA_URL_H` (macro, [`include/data_url.h:2`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L2)) `#define FREEDOM_DATA_URL_H`
- `allocation` (function, [`include/data_url.h:21`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L21)) `* * du_base64_payload does no allocation (it only slices the caller's url string`
- `du_status` (enum, [`include/data_url.h:27`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L27))
- `DU_MAX_ENCODED_LEN` (macro, [`include/data_url.h:43`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L43)) `#define DU_MAX_ENCODED_LEN`
- `du_is_data_url` (function, [`include/data_url.h:46`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L46)) `int du_is_data_url(const char *url);` - 16 MiB of encoded text (~12 MiB decoded) -- generous for any real inline icon/ logo/image, bounding
- `worker` (function, [`include/data_url.h:59`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L59)) `* the confined worker (du_decode). */ du_status du_shape_ok(const char *url);`
- `closed` (function, [`include/data_url.h:65`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h#L65)) `* 4 fails closed (DU_ERR_BAD_BASE64) -- never decodes a partial prefix. * b64/ou`
- `FREEDOM_HLS_H` (macro, [`include/hls.h:2`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L2)) `#define FREEDOM_HLS_H`
- `hls_status` (enum, [`include/hls.h:21`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L21))
- `hls_segment` (struct, [`include/hls.h:29`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L29)) - or variant info. URLs are returned as they appear in the playlist (may be relative to the playlist's
- `hls_variant` (struct, [`include/hls.h:36`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L36)) - HLS_OK = 0, HLS_ERR_NULL_ARG, HLS_ERR_PARSE,      /* not a valid m3u8 playlist HLS_ERR_OOM } hls_sta
- `hls_playlist` (struct, [`include/hls.h:45`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L45)) - size_t url_len; double duration;     /* segment duration in seconds (from #EXTINF) } hls_segment; /*
- `hls_select_variant` (function, [`include/hls.h:65`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L65)) `size_t hls_select_variant(const hls_playlist *pl, int max_w, int max_h);` - Selects the best variant from a multi-variant playlist. Returns the index of the chosen variant, or
- `resolved` (function, [`include/hls.h:68`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L68)) `* Writes the absolute URL into resolved (bounded by resolved_sz). Returns the *`
- `hls_playlist_free` (function, [`include/hls.h:74`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L74)) `void hls_playlist_free(hls_playlist *pl);` - Resolves a (possibly relative) segment URL against the playlist base URL. Writes the absolute URL in
- `media` (function, [`include/hls.h:77`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h#L77)) `* media (non-2xx status, HTML/text error body, empty). Recognises MPEG-TS (also`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 53
- Cross-boundary resolved imports (EXTRACTED): 45

## Connections

- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: gui/bui_window.h imports include/data_url.h.

## Risks

- [layer strict] [`src/render_doc.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/render_doc.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h) (data_access)
- [layer strict] [`src/render_policy.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/render_policy.c) (presentation) -> [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h) (data_access)

## Open Questions

- Why do 35 file(s) lack file-level docs (e.g. [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_data_url.c))? What purpose do they serve?
- What would break if the most connected file in src: text_shape changed?
- Should src: text_shape be split, given cohesion 0.54?

## Sources

- [`fuzz/fuzz_data_url.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_data_url.c)
- [`fuzz/fuzz_hls.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_hls.c)
- [`fuzz/fuzz_import_map.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_import_map.c)
- [`fuzz/fuzz_prefetch.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_prefetch.c)
- [`fuzz/fuzz_req_meta.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_req_meta.c)
- [`fuzz/fuzz_request_headers.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_request_headers.c)
- [`fuzz/fuzz_text_shape.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_text_shape.c)
- [`fuzz/fuzz_webfont.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_webfont.c)
- [`fuzz/fuzz_webfont_register.c`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/fuzz/fuzz_webfont_register.c)
- [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h)
- [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/hls.h)
- [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/import_map.h)
- [`include/link_sheets.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/link_sheets.h)
- [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/prefetch.h)
- [`include/psl_data.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/psl_data.h)
- [`include/req_meta.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/req_meta.h)
- [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/request_policy.h)
- [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/text_shape.h)
- [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/webfont.h)
- [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/webfont_load.h)
- *... and 24 more*
