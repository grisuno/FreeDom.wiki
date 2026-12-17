# API (page 14 of 20)
Previous: [API_p13.md](Agent-API_p13)

## src/image_decode.c
Depends on: [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/image_decode.h)
- `exit` (function) [`src/image_decode.c:6`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L6) `* malformed stream fails closed instead of calling exit(). GIF uses an own pure-C * bounded LZW decoder (no giflib)....`
- `read_be32` (function) [`src/image_decode.c:52`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L52) `static uint32_t read_be32(const uint8_t *p)`
- `img_png_dimensions` (function) [`src/image_decode.c:57`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L57) `img_status img_png_dimensions(const uint8_t *bytes, size_t len,
                              uin...`
- `img_dimensions_ok` (function) [`src/image_decode.c:68`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L68) `int img_dimensions_ok(uint32_t w, uint32_t h)`
- `img_fit` (function) [`src/image_decode.c:76`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L76) `void img_fit(uint32_t iw, uint32_t ih, double box_w, double box_h,
             double *out_w, do...`
- `premultiply` (function) [`src/image_decode.c:90`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L90) `static void premultiply(uint8_t *data, size_t pixels)` -- void img_fit(uint32_t iw, uint32_t ih, double box_w, double box_h, double *out_w, double *out_h) { if (out_w == NULL...
- `img_decode_png` (function) [`src/image_decode.c:102`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L102) `img_status img_decode_png(const uint8_t *bytes, size_t len, img_pixels *out)`
- `jpeg_error_longjmp` (function) [`src/image_decode.c:159`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L159) `static void jpeg_error_longjmp(j_common_ptr cinfo)`
- `jpeg_silence` (function) [`src/image_decode.c:165`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L165) `static void jpeg_silence(j_common_ptr cinfo)` -- libjpeg error manager that longjmps instead of calling exit(), so a hostile JPEG * fails closed (IMG_ERR_DECODE)...
- `img_decode_jpeg` (function) [`src/image_decode.c:167`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L167) `img_status img_decode_jpeg(const uint8_t *bytes, size_t len, img_pixels *out)`
- `gr_u8` (function) [`src/image_decode.c:261`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L261) `static int gr_u8(gif_reader *r, uint8_t *out)`
- `gr_u16le` (function) [`src/image_decode.c:267`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L267) `static int gr_u16le(gif_reader *r, uint16_t *out)`
- `gr_skip` (function) [`src/image_decode.c:274`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L274) `static int gr_skip(gif_reader *r, size_t n)`
- `gr_skip_subblocks` (function) [`src/image_decode.c:281`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L281) `static int gr_skip_subblocks(gif_reader *r)` -- static int gr_u16le(gif_reader *r, uint16_t *out) { if (r->pos + 2u > r->len) return 0; out =...
- `gb_next_code` (function) [`src/image_decode.c:299`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L299) `static int gb_next_code(gif_bits *b, unsigned width, unsigned *out)`
- `gif_deinterlace_row` (function) [`src/image_decode.c:320`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L320) `static uint32_t gif_deinterlace_row(uint32_t r, uint32_t fh)` -- } uint8_t byte; if (!gr_u8(b->r, &byte)) return 0; b->block_left--; b->acc |= (uint32_t)byte << b->nbits; b->nbits...
- `gif_put_pixel` (function) [`src/image_decode.c:335`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L335) `static void gif_put_pixel(uint32_t *canvas, uint32_t cw, uint32_t ch,
                          u...` -- Writes one palette pixel into the canvas at frame-relative index i (clipped to * the canvas; transparent index ->...
- `img_decode_gif` (function) [`src/image_decode.c:355`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L355) `img_status img_decode_gif(const uint8_t *bytes, size_t len, img_pixels *out)`
- `img_decode_webp` (function) [`src/image_decode.c:521`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L521) `img_status img_decode_webp(const uint8_t *bytes, size_t len, img_pixels *out)`
- `img_decode` (function) [`src/image_decode.c:554`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L554) `img_status img_decode(const uint8_t *bytes, size_t len, img_pixels *out)`
- `img_pixels_free` (function) [`src/image_decode.c:567`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L567) `void img_pixels_free(img_pixels *p)`
- `img_format_name` (function) [`src/image_decode.c:576`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_decode.c#L576) `const char *img_format_name(img_format f)`

## src/image_loader.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/data_url.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/freedom_config.h), [`include/image_loader.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/image_loader.h)
- `il_result_free` (function) [`src/image_loader.c:38`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L38) `void il_result_free(il_result *r)`
- `il_uid` (function) [`src/image_loader.c:45`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L45) `uint64_t il_uid(const il_loader *l)`
- `il_new` (function) [`src/image_loader.c:47`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L47) `il_loader *il_new(tab_fetch_fn fetch, void *fetch_ctx, void (*free_ctx)(void *), int write_fd)`
- `destroy` (function) [`src/image_loader.c:64`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L64) `static void destroy(il_loader *l)` -- if (free_ctx != NULL) free_ctx(fetch_ctx); return NULL; } (void)pthread_mutex_init(&l->mu, NULL)...
- `decode` (function) [`src/image_loader.c:72`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L72) `static void decode(il_loader *l, const char *href, const char *body, size_t len, tab_image *out)`
- `serve` (function) [`src/image_loader.c:87`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L87) `static void serve(il_loader *l, char *href)`
- `thread_main` (function) [`src/image_loader.c:106`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L106) `static void *thread_main(void *arg)`
- `il_request` (function) [`src/image_loader.c:126`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L126) `int il_request(il_loader *l, const char *href)`
- `il_close` (function) [`src/image_loader.c:151`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/image_loader.c#L151) `void il_close(il_loader *l)`

## src/img_memo.c
Depends on: [`include/img_memo.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/img_memo.h)
- `imc_new` (function) [`src/img_memo.c:26`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L26) `imc_cache *imc_new(size_t max_entries, size_t max_bytes, imc_free_fn free_fn)`
- `drop` (function) [`src/img_memo.c:38`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L38) `static void drop(imc_cache *c, size_t i)`
- `imc_clear` (function) [`src/img_memo.c:46`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L46) `void imc_clear(imc_cache *c)`
- `imc_free` (function) [`src/img_memo.c:51`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L51) `void imc_free(imc_cache *c)`
- `find` (function) [`src/img_memo.c:58`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L58) `static long find(const imc_cache *c, const char *key)`
- `imc_get` (function) [`src/img_memo.c:64`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L64) `void *imc_get(imc_cache *c, const char *key, int *w, int *h)`
- `evict_lru` (function) [`src/img_memo.c:74`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L74) `static void evict_lru(imc_cache *c)`
- `imc_put` (function) [`src/img_memo.c:81`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L81) `int imc_put(imc_cache *c, const char *key, void *value, int w, int h, size_t bytes)`
- `imc_count` (function) [`src/img_memo.c:102`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L102) `size_t imc_count(const imc_cache *c)`
- `imc_bytes` (function) [`src/img_memo.c:103`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/img_memo.c#L103) `size_t imc_bytes(const imc_cache *c)`

## src/import_map.c
Depends on: [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/import_map.h)
- `ws` (function) [`src/import_map.c:39`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L39) `static void ws(jr *r)`
- `eat` (function) [`src/import_map.c:44`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L44) `static int eat(jr *r, char c)`
- `hex4` (function) [`src/import_map.c:50`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L50) `static int hex4(const char *s, uint32_t *out)`
- `put_utf8` (function) [`src/import_map.c:64`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L64) `static size_t put_utf8(char *o, uint32_t cp)`
- `str` (function) [`src/import_map.c:78`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L78) `static char *str(jr *r)` -- A JSON string into an owned UTF-8 buffer (escapes decoded; a lone surrogate or a * raw control character is malformed).
- `skip` (function) [`src/import_map.c:128`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L128) `static void skip(jr *r, int depth)` -- } n += put_utf8(o + n, cp);   /* <= the 6/12 escape bytes it replaces break; } default: goto fail; } } fail...
- `url_like` (function) [`src/import_map.c:156`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L156) `static int url_like(const char *s)`
- `dup_s` (function) [`src/import_map.c:168`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L168) `static char *dup_s(const char *s)`
- `clear` (function) [`src/import_map.c:175`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L175) `static void clear(im_map *m)`
- `add` (function) [`src/import_map.c:185`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L185) `static int add(im_map *m, int scope, const char *key, const char *addr, const char *doc_url,
    ...` -- if (d != NULL) memcpy(d, s, n + 1); return d; } static void clear(im_map *m) { for (size_t i = 0; i < m->n; ++i) {...
- `specifier_map` (function) [`src/import_map.c:209`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L209) `static void specifier_map(jr *r, im_map *m, int scope, const char *doc_url,
                     ...` -- if (m->n == m->cap) { size_t nc = m->cap ? m->cap * 2 : 16; im_entry *g = (im_entry *)realloc(m->e, nc * sizeof *g)...
- `im_parse` (function) [`src/import_map.c:225`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L225) `im_map *im_parse(const char *json, size_t len, const char *doc_url, im_url_fn resolve, void *ctx)`
- `match` (function) [`src/import_map.c:272`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L272) `static int match(const im_map *m, int scope, const char *key, char *out, size_t outsz)` -- WHATWG "resolve an imports match" within one specifier map (scope).
- `im_resolve` (function) [`src/import_map.c:301`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L301) `int im_resolve(const im_map *m, const char *base, const char *specifier,
               im_url_fn...`
- `im_count` (function) [`src/import_map.c:339`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L339) `size_t im_count(const im_map *m)`
- `im_free` (function) [`src/import_map.c:343`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/import_map.c#L343) `void im_free(im_map *m)`

## src/input_queue.c
Depends on: [`include/input_queue.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/input_queue.h)
- `iq_item_init` (function) [`src/input_queue.c:9`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L9) `void iq_item_init(iq_item *it, iq_kind kind, int node)`
- `iq_item_free` (function) [`src/input_queue.c:16`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L16) `void iq_item_free(iq_item *it)`
- `at` (function) [`src/input_queue.c:24`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L24) `static iq_item *at(const iq_queue *q, size_t i)`
- `is_motion` (function) [`src/input_queue.c:27`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L27) `static int is_motion(const iq_item *it)` -- it->submit_node = -1; } void iq_item_free(iq_item *it) { if (it == NULL) return; free(it->value); free(it->href)...
- `is_type` (function) [`src/input_queue.c:33`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L33) `static int is_type(const iq_item *it, const char *type)`
- `drop_tail` (function) [`src/input_queue.c:37`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L37) `static void drop_tail(iq_queue *q)`
- `coalesce` (function) [`src/input_queue.c:45`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L45) `static int coalesce(iq_queue *q, const iq_item *it)` -- } static int is_type(const iq_item *it, const char *type) { return it->kind == IQ_MOUSE && strcmp(it->type, type) ==...
- `iq_push` (function) [`src/input_queue.c:64`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L64) `int iq_push(iq_queue *q, iq_item *it)`
- `iq_pop` (function) [`src/input_queue.c:92`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L92) `int iq_pop(iq_queue *q, iq_item *out)`
- `iq_has_text` (function) [`src/input_queue.c:102`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L102) `int iq_has_text(const iq_queue *q, int node)`
- `iq_take_key` (function) [`src/input_queue.c:108`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L108) `unsigned iq_take_key(iq_queue *q)`
- `iq_hold` (function) [`src/input_queue.c:118`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L118) `void iq_hold(iq_queue *q)`
- `iq_release` (function) [`src/input_queue.c:122`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L122) `int iq_release(iq_queue *q, iq_item *up)`
- `iq_clear` (function) [`src/input_queue.c:132`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/input_queue.c#L132) `void iq_clear(iq_queue *q)`

## src/interp.c
Depends on: [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/interp.h)
- `sample_bezier_x` (function) [`src/interp.c:18`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L18) `static double sample_bezier_x(double t, double cx1, double cx2)`
- `sample_bezier_dx` (function) [`src/interp.c:23`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L23) `static double sample_bezier_dx(double t, double cx1, double cx2)`
- `sample_bezier_y` (function) [`src/interp.c:29`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L29) `static double sample_bezier_y(double t, double cy1, double cy2)`
- `solve_bezier_t` (function) [`src/interp.c:35`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L35) `static double solve_bezier_t(double x, double cx1, double cx2)` -- } static double sample_bezier_dx(double t, double cx1, double cx2) { return 3.0 * cx1 * (1.0 - 4.0 * t + 3.0 * t *...
- `ip_ease` (function) [`src/interp.c:55`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L55) `double ip_ease(double t, const ip_ease_fn *fn)`
- `ip_ease` (function) [`src/interp.c:64`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L64) `case IP_EASE_EASE:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_ease` (function) [`src/interp.c:70`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L70) `case IP_EASE_EASE_IN:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_ease` (function) [`src/interp.c:76`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L76) `case IP_EASE_EASE_OUT:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_ease` (function) [`src/interp.c:82`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L82) `case IP_EASE_EASE_IN_OUT:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_lerp` (function) [`src/interp.c:134`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L134) `double ip_lerp(double a, double b, double t)`
- `ip_lerp_color` (function) [`src/interp.c:139`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L139) `uint32_t ip_lerp_color(uint32_t c1, uint32_t c2, double t)`
- `ip_interp` (function) [`src/interp.c:162`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L162) `double ip_interp(ip_val_kind kind, double a, double b, double t)`
- `ip_kf_interp` (function) [`src/interp.c:175`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L175) `double ip_kf_interp(ip_val_kind val_kind, const ip_keyframe *kf,
                    int n_kf, do...`
- `ip_anim_init` (function) [`src/interp.c:196`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L196) `void ip_anim_init(ip_anim *a, ip_val_kind vk, const ip_ease_fn *ease,
                  const ip_...`
- `anim_effective_dir_for` (function) [`src/interp.c:222`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L222) `static int anim_effective_dir_for(const ip_anim *a, int iter)`
- `anim_effective_dir` (function) [`src/interp.c:232`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L232) `static int anim_effective_dir(const ip_anim *a)`
- `ip_anim_tick` (function) [`src/interp.c:236`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L236) `int ip_anim_tick(ip_anim *a, double dt_ms)`
- `ip_anim_current` (function) [`src/interp.c:282`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L282) `double ip_anim_current(const ip_anim *a)`
- `ip_anim_done` (function) [`src/interp.c:320`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/interp.c#L320) `int ip_anim_done(const ip_anim *a)`

## src/js_adopt.c
Depends on: [`include/js_adopt.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_adopt.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jad_install` (function) [`src/js_adopt.c:92`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_adopt.c#L92) `int jad_install(js_context *jc)`
- `jad_take` (function) [`src/js_adopt.c:102`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_adopt.c#L102) `int jad_take(js_context *jc, char **out, size_t *len)`

## src/js_canvas.c
Depends on: [`include/canvas2d.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/canvas2d.h), [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/data_url.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/freedom_config.h), [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/image_decode.h), [`include/js_canvas.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_canvas.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`include/svg_raster.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/svg_raster.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `state_unref` (function) [`src/js_canvas.c:50`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L50) `static void state_unref(jc_state *s)`
- `unbind` (function) [`src/js_canvas.c:54`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L54) `static void unbind(jc_canvas *cv)`
- `canvas_release` (function) [`src/js_canvas.c:61`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L61) `static void canvas_release(jc_canvas *cv)`
- `state_finalizer` (function) [`src/js_canvas.c:71`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L71) `static void state_finalizer(JSRuntime *rt, JSValue val)`
- `canvas_finalizer` (function) [`src/js_canvas.c:75`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L75) `static void canvas_finalizer(JSRuntime *rt, JSValue val)`
- `image_finalizer` (function) [`src/js_canvas.c:84`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L84) `static void image_finalizer(JSRuntime *rt, JSValue val)`
- `state_of` (function) [`src/js_canvas.c:98`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L98) `static jc_state *state_of(JSValueConst this_val)`
- `canvas_of` (function) [`src/js_canvas.c:101`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L101) `static jc_canvas *canvas_of(JSValueConst v)`
- `arg_num` (function) [`src/js_canvas.c:105`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L105) `static double arg_num(JSContext *ctx, int argc, JSValueConst *argv, int i)`
- `dim_of` (function) [`src/js_canvas.c:110`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L110) `static uint32_t dim_of(double d)`
- `canvas_alloc` (function) [`src/js_canvas.c:117`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L117) `static void canvas_alloc(jc_canvas *cv, uint32_t w, uint32_t h)` -- return cv; } static double arg_num(JSContext *ctx, int argc, JSValueConst *argv, int i) { double d = NAN; if (i <...
- `n_create` (function) [`src/js_canvas.c:135`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L135) `static JSValue n_create(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_resize` (function) [`src/js_canvas.c:152`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L152) `static JSValue n_resize(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_bind` (function) [`src/js_canvas.c:160`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L160) `static JSValue n_bind(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_op` (function) [`src/js_canvas.c:176`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L176) `static JSValue n_op(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- jc_canvas *cv = argc > 0 ? canvas_of(argv[0]) : NULL; int32_t node = -1; if (cv == NULL || argc < 2 ||...
- `n_dims` (function) [`src/js_canvas.c:222`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L222) `static JSValue n_dims(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_get_transform` (function) [`src/js_canvas.c:240`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L240) `static JSValue n_get_transform(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_composite` (function) [`src/js_canvas.c:250`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L250) `static JSValue n_composite(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_norm` (function) [`src/js_canvas.c:262`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L262) `static JSValue n_norm(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- } static JSValue n_composite(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv) { (void)this_val...
- `n_color` (function) [`src/js_canvas.c:276`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L276) `static JSValue n_color(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- N.color(canvas, which, str): sets the style, returns its serialization (null = invalid, * style unchanged).
- `array_len` (function) [`src/js_canvas.c:292`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L292) `static int array_len(JSContext *ctx, JSValueConst a, uint32_t *n)`
- `n_grad` (function) [`src/js_canvas.c:300`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L300) `static JSValue n_grad(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- JS_FreeCString(ctx, s); if (!ok) return JS_NULL; c2d_set_color(cv->c, which == 1, rgba); return JS_NewString(ctx...
- `n_dash` (function) [`src/js_canvas.c:337`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L337) `static JSValue n_dash(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_draw` (function) [`src/js_canvas.c:357`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L357) `static JSValue n_draw(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- if (n > C2D_MAX_DASH) return JS_FALSE; double seg[C2D_MAX_DASH]; for (uint32_t i = 0; i < n; ++i) { JSValue v =...
- `n_get_data` (function) [`src/js_canvas.c:386`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L386) `static JSValue n_get_data(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_put_data` (function) [`src/js_canvas.c:405`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L405) `static JSValue n_put_data(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `new_image` (function) [`src/js_canvas.c:425`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L425) `static JSValue new_image(JSContext *ctx, jc_state *s, img_pixels *px)` -- if (d == NULL) { JS_FreeValue(ctx, JS_GetException(ctx)); return JS_UNDEFINED; } double v[8]; for (int i = 0; i < 8...
- `decode_bytes` (function) [`src/js_canvas.c:445`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L445) `static JSValue decode_bytes(JSContext *ctx, jc_state *s, const uint8_t *b, size_t n)`
- `n_decode` (function) [`src/js_canvas.c:454`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L454) `static JSValue n_decode(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_decode_data` (function) [`src/js_canvas.c:463`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L463) `static JSValue n_decode_data(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `n_from_rgba` (function) [`src/js_canvas.c:479`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L479) `static JSValue n_from_rgba(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- if (s == NULL || argc < 1) return JS_NULL; const char *u = JS_ToCString(ctx, argv[0]); if (u == NULL) return...
- `n_from_argb` (function) [`src/js_canvas.c:501`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L501) `static JSValue n_from_argb(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- || w > C2D_MAX_SIDE || h > C2D_MAX_SIDE || (size_t)w * (size_t)h * 4u > len) return JS_NULL; c2d_canvas *tmp = NULL...
- `n_snap` (function) [`src/js_canvas.c:516`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L516) `static JSValue n_snap(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `jc_install` (function) [`src/js_canvas.c:834`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L834) `jd_status jc_install(js_context *ctx, int load_images)`
- `state_from` (function) [`src/js_canvas.c:874`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L874) `static jc_state *state_from(js_context *ctx)`
- `jc_take_dirty` (function) [`src/js_canvas.c:885`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L885) `int jc_take_dirty(js_context *ctx)`
- `jc_canvas_pixels` (function) [`src/js_canvas.c:893`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_canvas.c#L893) `const uint8_t *jc_canvas_pixels(js_context *ctx, int32_t node, uint32_t *w, uint32_t *h)`

## src/js_crypto.c
Depends on: [`include/js_crypto.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_crypto.h), [`include/webcrypto.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/webcrypto.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `ab` (function) [`src/js_crypto.c:20`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L20) `static const uint8_t *ab(JSContext *ctx, JSValueConst v, size_t *n)` -- hold a CryptoKey but never reach its bytes unless the key is extractable and it exports it. #include "js_crypto.h"...
- `to_int` (function) [`src/js_crypto.c:31`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L31) `static int to_int(JSContext *ctx, JSValueConst v, int lo, int hi, int *out)`
- `buf` (function) [`src/js_crypto.c:39`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L39) `static JSValue buf(JSContext *ctx, const uint8_t *p, size_t n)`
- `n_random` (function) [`src/js_crypto.c:43`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L43) `static JSValue n_random(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)`
- `n_ec_gen` (function) [`src/js_crypto.c:53`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L53) `static JSValue n_ec_gen(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)`
- `n_ec_check` (function) [`src/js_crypto.c:67`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L67) `static JSValue n_ec_check(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- static JSValue n_ec_gen(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv) { (void)t; int c = 0; uint8_t...
- `n_ecdh` (function) [`src/js_crypto.c:80`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L80) `static JSValue n_ecdh(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)`
- `n_ecdsa_sign` (function) [`src/js_crypto.c:96`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L96) `static JSValue n_ecdsa_sign(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- int c = 0; size_t dn = 0, qn = 0; uint8_t z[WCR_MAX_SCALAR]; if (argc < 3 || to_int(ctx, argv[0], 0, WCR_CURVE_COUNT...
- `n_ecdsa_verify` (function) [`src/js_crypto.c:111`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L111) `static JSValue n_ecdsa_verify(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- (void)t; int c = 0, h = 0; size_t dn = 0, qn = 0, mn = 0; uint8_t sig[2 * WCR_MAX_SCALAR]; if (argc < 5 ||...
- `n_hmac` (function) [`src/js_crypto.c:123`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L123) `static JSValue n_hmac(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- /* (curve, hash, q, msg, sig) -> 1 / 0 / -1 static JSValue n_ecdsa_verify(JSContext *ctx, JSValueConst t, int argc...
- `scratch` (function) [`src/js_crypto.c:135`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L135) `static uint8_t *scratch(JSContext *ctx, size_t n, size_t slack)` -- /* (hash, key, msg) -> mac static JSValue n_hmac(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv) {...
- `n_gcm` (function) [`src/js_crypto.c:141`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L141) `static JSValue n_gcm(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- uint8_t out[WCR_MAX_DIGEST]; if (argc < 3 || to_int(ctx, argv[0], 0, WCR_HASH_COUNT - 1, &h) != 0) return JS_NULL...
- `n_cbc` (function) [`src/js_crypto.c:159`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L159) `static JSValue n_cbc(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- if (argc < 6 || to_int(ctx, argv[0], 0, 1, &enc) != 0 || to_int(ctx, argv[4], 4, 16, &tag) != 0) return JS_NULL...
- `n_ctr` (function) [`src/js_crypto.c:175`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L175) `static JSValue n_ctr(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- int enc = 0; size_t kn = 0, in = 0, dn = 0, ol = 0; if (argc < 4 || to_int(ctx, argv[0], 0, 1, &enc) != 0) return...
- `n_hkdf` (function) [`src/js_crypto.c:191`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L191) `static JSValue n_hkdf(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- int bits = 0; size_t kn = 0, cn = 0, dn = 0; if (argc < 4 || to_int(ctx, argv[2], 1, 128, &bits) != 0) return...
- `n_pbkdf2` (function) [`src/js_crypto.c:207`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L207) `static JSValue n_pbkdf2(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- int h = 0, len = 0; size_t kn = 0, sn = 0, in = 0; uint8_t out[255 * WCR_MAX_DIGEST]; if (argc < 5 || to_int(ctx...
- `n_spki_enc` (function) [`src/js_crypto.c:224`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L224) `static JSValue n_spki_enc(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- size_t pn = 0, sn = 0; uint8_t out[1024]; if (argc < 5 || to_int(ctx, argv[0], 0, WCR_HASH_COUNT - 1, &h) != 0 ||...
- `n_spki_dec` (function) [`src/js_crypto.c:237`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L237) `static JSValue n_spki_dec(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- /* (curve, q) -> SPKI DER static JSValue n_spki_enc(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv) {...
- `n_pkcs8_enc` (function) [`src/js_crypto.c:251`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L251) `static JSValue n_pkcs8_enc(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- static JSValue n_spki_dec(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv) { (void)t; size_t n = 0...
- `n_pkcs8_dec` (function) [`src/js_crypto.c:267`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L267) `static JSValue n_pkcs8_dec(JSContext *ctx, JSValueConst t, int argc, JSValueConst *argv)` -- int c = 0; size_t dn = 0, qn = 0, len = 0; uint8_t der[WCR_MAX_DER]; if (argc < 3 || to_int(ctx, argv[0], 0...
- `jcr_install` (function) [`src/js_crypto.c:437`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_crypto.c#L437) `int jcr_install(JSContext *ctx, JSValueConst crypto, JSValueConst digest_fn)`

## src/js_cssom.c
Depends on: [`include/css_computed.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/css_computed.h), [`include/js_cssom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_cssom.h), [`src/js_css_props.inc`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_css_props.inc), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jcso_ua_display` (function) [`src/js_cssom.c:150`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_cssom.c#L150) `static JSValue jcso_ua_display(JSContext *ctx, JSValueConst self, int argc, JSValueConst *argv)` -- "  var gcs=function getComputedStyle(el){ var pseudo=arguments[1];\n" "    if(!arguments.length) throw new...
- `jcso_prop` (function) [`src/js_cssom.c:159`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_cssom.c#L159) `static JSValue jcso_prop(JSContext *ctx, JSValueConst self, int argc, JSValueConst *argv, int mag...` -- static const char JCSO_COMPUTED[] = JCS_COMPUTED; static const char JCSO_PROTO[] = JCS_PROTO; static const char...
- `jcso_accessors` (function) [`src/js_cssom.c:168`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_cssom.c#L168) `static int jcso_accessors(JSContext *ctx, JSValueConst sp, JSValueConst pget, JSValueConst pset)`
- `jcso_install` (function) [`src/js_cssom.c:192`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_cssom.c#L192) `int jcso_install(js_context *jc)`

## src/js_custom_elements.c
Depends on: [`src/js_custom_elements.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_custom_elements.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jdce_install` (function) [`src/js_custom_elements.c:213`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_custom_elements.c#L213) `int jdce_install(JSContext *ctx)`

## src/js_custom_elements.h
Imported by: [`src/js_custom_elements.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_custom_elements.c), [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c)
- `jdce_install` (function) [`src/js_custom_elements.h:9`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_custom_elements.h#L9) `int jdce_install(JSContext *ctx);`

## src/js_doc_all.c
Depends on: [`include/js_doc_all.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_doc_all.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jda_flag` (function) [`src/js_doc_all.c:47`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_doc_all.c#L47) `static JSValue jda_flag(JSContext *ctx, JSValueConst self, int argc, JSValueConst *argv)`
- `jda_install` (function) [`src/js_doc_all.c:53`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_doc_all.c#L53) `int jda_install(js_context *jc)`

## src/js_dom.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/html_parse.h), [`include/js_adopt.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_adopt.h), [`include/js_cssom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_cssom.h), [`include/js_doc_all.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_doc_all.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_dom.h), [`include/js_event_model.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_event_model.h), [`include/js_event_target.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_event_target.h), [`include/js_idl.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_idl.h), [`include/js_inner_text.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_inner_text.h), [`include/js_intl.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_intl.h), [`include/js_reflect.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_reflect.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`include/js_url.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_url.h), [`include/sel_syntax.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/sel_syntax.h), [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/web_storage.h), [`src/js_custom_elements.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_custom_elements.h), [`src/js_dom_ext.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h), [`src/js_location_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_location_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jd_opaque_get` (function) [`src/js_dom.c:29`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L29) `jd_opaque *jd_opaque_get(JSContext *ctx)`
- `jd_idx` (function) [`src/js_dom.c:33`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L33) `dom_index *jd_idx(JSContext *ctx)`
- `jd_handle` (function) [`src/js_dom.c:42`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L42) `int jd_handle(JSContext *ctx, JSValueConst v, dom_node_id *out)` -- Coerces a JS argument to a node handle.
- `jd_handle_or_null` (function) [`src/js_dom.c:49`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L49) `JSValue jd_handle_or_null(JSContext *ctx, dom_node_id h)`
- `m_node_count` (function) [`src/js_dom.c:55`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L55) `static JSValue m_node_count(JSContext *ctx, JSValueConst this_val,
                            in...`
- `m_get_element_by_id` (function) [`src/js_dom.c:61`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L61) `static JSValue m_get_element_by_id(JSContext *ctx, JSValueConst this_val,
                       ...`
- `jd_query_list` (function) [`src/js_dom.c:72`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L72) `static JSValue jd_query_list(JSContext *ctx, JSValueConst arg, int by_class)` -- return JS_NewInt64(ctx, (int64_t)dom_node_count(jd_idx(ctx))); } static JSValue m_get_element_by_id(JSContext *ctx...
- `m_get_by_tag` (function) [`src/js_dom.c:102`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L102) `static JSValue m_get_by_tag(JSContext *ctx, JSValueConst this_val,
                            in...`
- `m_get_by_class` (function) [`src/js_dom.c:108`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L108) `static JSValue m_get_by_class(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_tag_name` (function) [`src/js_dom.c:114`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L114) `static JSValue m_tag_name(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_get_attribute` (function) [`src/js_dom.c:124`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L124) `static JSValue m_get_attribute(JSContext *ctx, JSValueConst this_val,
                           ...`
- `m_parent` (function) [`src/js_dom.c:137`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L137) `static JSValue m_parent(JSContext *ctx, JSValueConst this_val,
                        int argc, ...`
- `m_first_child` (function) [`src/js_dom.c:145`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L145) `static JSValue m_first_child(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_node_kind` (function) [`src/js_dom.c:154`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L154) `static JSValue m_node_kind(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom_node_id h; if (jd_handle(ctx, argv[0], &h) < 0) return JS_EXCEPTION; return jd_handle_or_null(ctx...
- `m_child_node` (function) [`src/js_dom.c:161`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L161) `static JSValue m_child_node(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `m_sibling_node` (function) [`src/js_dom.c:168`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L168) `static JSValue m_sibling_node(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `m_create_char` (function) [`src/js_dom.c:176`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L176) `static JSValue m_create_char(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- (void)this_val; (void)argc; dom_node_id h; if (jd_handle(ctx, argv[0], &h) < 0) return JS_EXCEPTION; return...
- `m_next_sibling` (function) [`src/js_dom.c:190`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L190) `static JSValue m_next_sibling(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_precedes` (function) [`src/js_dom.c:198`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L198) `static JSValue m_precedes(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_text_content` (function) [`src/js_dom.c:209`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L209) `static JSValue m_text_content(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_set_text` (function) [`src/js_dom.c:219`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L219) `static JSValue m_set_text(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_get_title` (function) [`src/js_dom.c:233`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L233) `static JSValue m_get_title(JSContext *ctx, JSValueConst this_val,
                           int ...`
- `m_set_title` (function) [`src/js_dom.c:241`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L241) `static JSValue m_set_title(JSContext *ctx, JSValueConst this_val,
                           int ...`
- `m_create_element` (function) [`src/js_dom.c:254`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L254) `static JSValue m_create_element(JSContext *ctx, JSValueConst this_val,
                          ...`
- `m_append_child` (function) [`src/js_dom.c:266`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L266) `static JSValue m_append_child(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_move_children` (function) [`src/js_dom.c:277`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L277) `static JSValue m_move_children(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- __dom.moveChildren(src, parent, where, ref|null): every child node of src (text * included) into parent at where (0...
- `m_take_template` (function) [`src/js_dom.c:291`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L291) `static JSValue m_take_template(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- static JSValue m_move_children(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv) {...
- `m_set_defined` (function) [`src/js_dom.c:300`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L300) `static JSValue m_set_defined(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- if (where < DOM_AT_END || where > DOM_AFTER_REF) return JS_FALSE; return JS_NewBool(ctx...
- `m_clone_node` (function) [`src/js_dom.c:308`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L308) `static JSValue m_clone_node(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- if (argc < 2 || jd_handle(ctx, argv[0], &t) < 0 || jd_handle(ctx, argv[1], &h) < 0) return JS_EXCEPTION; return...
- `m_insert_before` (function) [`src/js_dom.c:318`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L318) `static JSValue m_insert_before(JSContext *ctx, JSValueConst this_val,
                           ...` -- return JS_NewBool(ctx, dom_set_custom_defined(jd_idx(ctx), h) == DOM_OK); } /* __dom.cloneNode(h, deep): a detached...
- `m_remove_child` (function) [`src/js_dom.c:330`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L330) `static JSValue m_remove_child(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_set_attribute` (function) [`src/js_dom.c:339`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L339) `static JSValue m_set_attribute(JSContext *ctx, JSValueConst this_val,
                           ...`
- `m_remove_attribute` (function) [`src/js_dom.c:355`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L355) `static JSValue m_remove_attribute(JSContext *ctx, JSValueConst this_val,
                        ...`
- `m_set_inner_html` (function) [`src/js_dom.c:367`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L367) `static JSValue m_set_inner_html(JSContext *ctx, JSValueConst this_val,
                          ...`
- `m_get_inner_html` (function) [`src/js_dom.c:383`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L383) `static JSValue m_get_inner_html(JSContext *ctx, JSValueConst this_val,
                          ...` -- innerHTML getter (2026-07-11): serializes the node's children (bounded in dom.c; * over-cap or invalid handle yields...
- `m_rect` (function) [`src/js_dom.c:426`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L426) `static JSValue m_rect(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- __dom.rect(h): [x, y, w, h, scrollWidth, scrollHeight] of h in document coordinates from the * installed layout...
- `m_computed` (function) [`src/js_dom.c:449`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L449) `static JSValue m_computed(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- __dom.computed(h, prop): the cascade's computed value of `prop` (kebab-case) for h as a string, "" for an unknown...
- `m_query_selector` (function) [`src/js_dom.c:501`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L501) `static JSValue m_query_selector(JSContext *ctx, JSValueConst this_val,
                          ...` -- return a; } /* --- install --- typedef struct jd_method { const char *name; JSCFunction *fn; int          nargs; }...
- `m_sel_ok` (function) [`src/js_dom.c:515`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L515) `static JSValue m_sel_ok(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- __dom.selOk(sel): sel is a well-formed selectors string (spec/sel_syntax.md); the page-facing * wrappers throw...
- `m_query_selector_all` (function) [`src/js_dom.c:528`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L528) `static JSValue m_query_selector_all(JSContext *ctx, JSValueConst this_val,
                      ...` -- wrappers throw SyntaxError when it is not, as Firefox does. static JSValue m_sel_ok(JSContext *ctx, JSValueConst...
- `m_matches` (function) [`src/js_dom.c:562`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L562) `static JSValue m_matches(JSContext *ctx, JSValueConst this_val,
                         int argc...`
- `m_closest` (function) [`src/js_dom.c:574`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L574) `static JSValue m_closest(JSContext *ctx, JSValueConst this_val,
                         int argc...`
- `m_attr_names` (function) [`src/js_dom.c:586`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L586) `static JSValue m_attr_names(JSContext *ctx, JSValueConst this_val,
                            in...`
- `jd_is_mutator` (function) [`src/js_dom.c:657`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L657) `static int jd_is_mutator(const char *name)`
- `jd_freeze_mutators` (function) [`src/js_dom.c:663`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L663) `static int jd_freeze_mutators(JSContext *jsctx)`
- `table` (function) [`src/js_dom.c:697`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L697) `* a table (__dom.viewport() non-null);`
- `attrNames` (function) [`src/js_dom.c:769`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L769) `* native attrNames(). jQuery's feature detection reads attrs[name].expando, so
     * a missing '...`
- `scripts` (function) [`src/js_dom.c:993`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L993) `* player scripts (canPlayType feature-detection, play/pause, muted/loop * reflection, buffered ranges) run without...`
- `context` (function) [`src/js_dom.c:1025`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1025) `* gives the software 2D context ('2d' only -- webgl is null, the standard "not * supported" answer), buffer area...`
- `line` (function) [`src/js_dom.c:1059`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1059) `* Array apart in one line (Array.isArray, toString tag, `instanceof NodeList`). */ " var NLN=new WeakMap();`
- `enough` (function) [`src/js_dom.c:1173`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1173) `* enough (cloneNode/lastChild/removeChild/insertBefore) that library feature * detection does not throw: jQuery...`
- `ms` (function) [`src/js_dom.c:1330`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1330) `* due is the remaining virtual ms (the trusted parent advances the clock via * OP_TICK -> __tickTimers(elapsed);`
- `cancels` (function) [`src/js_dom.c:1555`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1555) `* cancels (HTML 4.10.5.4 legacy pre-activation);`
- `empty` (function) [`src/js_dom.c:1574`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1574) `* inert: DOM interface constructors are empty (instanceof yields false, harmless);`
- `geometry` (function) [`src/js_dom.c:1576`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1576) `* constant geometry (zero real leak);`
- `size` (function) [`src/js_dom.c:1579`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1579) `* the viewport reads a fixed normalized size (matches the 1920 width * anti_fp uses for @media, not the real window);`
- `js_env` (function) [`src/js_dom.c:1582`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L1582) `* are owned by js_env (anti_fp) and are NOT redefined here. Runs after the
 * document shim (uses...`
- `jd_install` (function) [`src/js_dom.c:2033`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2033) `jd_status jd_install(js_context *ctx, dom_index *idx, jd_opaque *opaque)`
- `jd_rebind` (function) [`src/js_dom.c:2119`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2119) `jd_status jd_rebind(js_context *ctx, dom_index *idx, jd_opaque *from, jd_opaque *to)`
- `jd_flush_custom_elements` (function) [`src/js_dom.c:2129`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2129) `void jd_flush_custom_elements(js_context *ctx)`
- `fails` (function) [`src/js_dom.c:2143`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2143) `* cap is reached or an allocation fails (caller stops), else 0. */
static int cb_append(char **bu...`
- `jd_install_console` (function) [`src/js_dom.c:2257`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2257) `jd_status jd_install_console(js_context *ctx, fb_buffer *log)`
- `jd_set_cookies` (function) [`src/js_dom.c:2294`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2294) `jd_status jd_set_cookies(js_context *ctx, const char *cookies)`
- `jd_get_cookies` (function) [`src/js_dom.c:2314`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2314) `int jd_get_cookies(js_context *ctx, char *buf, size_t bufsz)`
- `jd_set_computed` (function) [`src/js_dom.c:2337`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2337) `jd_status jd_set_computed(js_context *ctx, jd_computed_fn fn, void *fn_ctx)`
- `jd_set_geometry` (function) [`src/js_dom.c:2348`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c#L2348) `jd_status jd_set_geometry(js_context *ctx, const jg_table *geom)`

## src/js_dom_ext.c
Depends on: [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`src/js_dom_ext.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `identity` (function) [`src/js_dom_ext.c:109`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L109) `* identity (host/shadowRoot/mode preserved) but every mutation ALSO mirrors * into the host's light DOM via dom.*...`
- `one` (function) [`src/js_dom_ext.c:243`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L243) `* cascade parses one (spec/js_dom.md 7k.1). A root with no <style> yet keeps its own id. */ " var...`
- `id` (function) [`src/js_dom_ext.c:261`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L261) `* reddit and left hosts on a stale scope id (spec/js_dom.md 7k.1). */
    "  g.__shRoots=function()`
- `registration` (function) [`src/js_dom_ext.c:590`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L590) `* registration (options, attributeFilter, subtree) and delivered in one microtask. An
 * observer...`
- `cancels` (function) [`src/js_dom_ext.c:1105`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1105) `* toggled BEFORE the dispatch and restored when a listener cancels (legacy pre-activation);`
- `run` (function) [`src/js_dom_ext.c:1463`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1463) `static int run(JSContext *ctx, const char *src, size_t len, const char *name)`
- `order` (function) [`src/js_dom_ext.c:1478`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1478) `* run in insertion order (HTML's "list of scripts that will execute in order as soon as
 * possib...`
- `focus` (function) [`src/js_dom_ext.c:1546`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1546) `* focus() did nothing and activeElement was always <body>. */
static const char JDX_FOCUS_SHIM[] ...`
- `jdx_install` (function) [`src/js_dom_ext.c:1597`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1597) `int jdx_install(JSContext *ctx)`
- `jd_install_repl_api` (function) [`src/js_dom_ext.c:1607`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1607) `jd_status jd_install_repl_api(js_context *ctx)`
- `jd_set_repl_css` (function) [`src/js_dom_ext.c:1615`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1615) `jd_status jd_set_repl_css(js_context *ctx, const char *css, size_t len)`
- `jd_install_geolocation` (function) [`src/js_dom_ext.c:1628`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1628) `jd_status jd_install_geolocation(js_context *ctx, double lat, double lon, double accuracy_m)`
- `jd_install_indexeddb` (function) [`src/js_dom_ext.c:1647`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c#L1647) `jd_status jd_install_indexeddb(js_context *ctx)`

## src/js_dom_ext.h
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c), [`src/js_dom_ext.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.c)
- `jdx_install` (function) [`src/js_dom_ext.h:10`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_ext.h#L10) `int jdx_install(JSContext *ctx);`

## src/js_dom_internal.h
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/dom.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_dom.h)
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom.c), [`src/js_embed.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_embed.c), [`src/js_events.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c), [`src/js_fetch.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c)
- `jd_opaque_get` (function) [`src/js_dom_internal.h:11`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h#L11) `jd_opaque *jd_opaque_get(JSContext *ctx);`
- `jd_idx` (function) [`src/js_dom_internal.h:12`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h#L12) `dom_index *jd_idx(JSContext *ctx);`
- `jd_handle` (function) [`src/js_dom_internal.h:14`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h#L14) `int jd_handle(JSContext *ctx, JSValueConst v, dom_node_id *out);` -- Private to the js_dom family (js_dom.c, js_fetch.c, js_events.c, js_embed.c): * the context accessors every native...

## src/js_embed.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`include/video_scan.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/video_scan.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `try_create_iframe_from_script` (function) [`src/js_embed.c:88`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_embed.c#L88) `static int try_create_iframe_from_script(dom_index *idx,
                                        ...` -- Scans an inline script body for `video[N]` or `video_data` assignment and extracts the first usable iframe src.
- `jd_video_from_scripts` (function) [`src/js_embed.c:205`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_embed.c#L205) `size_t jd_video_from_scripts(dom_index *idx, const char *const *script_texts,
                   ...`
- `jd_inject_video_shim` (function) [`src/js_embed.c:244`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_embed.c#L244) `jd_status jd_inject_video_shim(js_context *ctx)`
- `jd_process_iframes` (function) [`src/js_embed.c:255`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_embed.c#L255) `void jd_process_iframes(js_context *ctx, dom_index *idx,
                        jd_fetch_fn fn, ...`

## src/js_env.c
Depends on: [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/anti_fp.h), [`include/js_crypto.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_crypto.h), [`include/js_env.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_env.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`include/sha2.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/sha2.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `primitives` (function) [`src/js_env.c:6`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L6) `* the pure anti_fp primitives (one audited source of normalized constants);`
- `wall_clock_ms` (function) [`src/js_env.c:38`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L38) `static uint64_t wall_clock_ms(void)`
- `monotonic_ms` (function) [`src/js_env.c:44`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L44) `static double monotonic_ms(void)`
- `m_date_now` (function) [`src/js_env.c:52`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L52) `static JSValue m_date_now(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_perf_now` (function) [`src/js_env.c:60`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L60) `static JSValue m_perf_now(JSContext *ctx, JSValueConst this_val,
                          int ar...` -- performance.now: coarsened elapsed since the origin bound at install time, so * it never leaks the host uptime.
- `m_date_now_exact` (function) [`src/js_env.c:74`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L74) `static JSValue m_date_now_exact(JSContext *ctx, JSValueConst this_val,
                          ...` -- Trusted-host clocks (owner decision 2026-10-26): 1 ms like a stock Firefox, no coarse grid, and *...
- `m_perf_now_exact` (function) [`src/js_env.c:80`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L80) `static JSValue m_perf_now_exact(JSContext *ctx, JSValueConst this_val,
                          ...`
- `m_empty_array` (function) [`src/js_env.c:100`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L100) `static JSValue m_empty_array(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_get_random_values` (function) [`src/js_env.c:118`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L118) `static JSValue m_get_random_values(JSContext *ctx, JSValueConst this_val,
                       ...`
- `m_random_uuid` (function) [`src/js_env.c:148`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L148) `static JSValue m_random_uuid(JSContext *ctx, JSValueConst this_val,
                             ...`
- `reject_named` (function) [`src/js_env.c:167`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L167) `static JSValue reject_named(JSContext *ctx, const char *name, const char *msg)` -- Rejected promise carrying an Error of the given name (WebCrypto reports through DOMException * names; the engine has...
- `m_subtle_digest` (function) [`src/js_env.c:184`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L184) `static JSValue m_subtle_digest(JSContext *ctx, JSValueConst this_val,
                           ...` -- crypto.subtle.digest(algorithm, data): a Promise of the ArrayBuffer digest.
- `def_val` (function) [`src/js_env.c:237`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L237) `static int def_val(JSContext *ctx, JSValueConst obj, const char *name, JSValue v)` -- Always takes ownership of v: JS_DefinePropertyValueStr consumes it (freeing it even when the define fails).
- `def_str` (function) [`src/js_env.c:243`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L243) `static int def_str(JSContext *ctx, JSValueConst obj, const char *name, const char *s)`
- `def_int` (function) [`src/js_env.c:247`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L247) `static int def_int(JSContext *ctx, JSValueConst obj, const char *name, int32_t n)`
- `def_fn` (function) [`src/js_env.c:251`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L251) `static int def_fn(JSContext *ctx, JSValueConst obj, const char *name,
                  JSCFuncti...`
- `build_languages` (function) [`src/js_env.c:258`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L258) `static JSValue build_languages(JSContext *ctx, const char *langs)` -- navigator.languages: a sealed array built by splitting fp_accept_language() * (e.g. "en-US,en") on commas.
- `m_captured` (function) [`src/js_env.c:293`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L293) `static JSValue m_captured(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv,
  ...` -- An object with a prototype of its own. jn_seal turns that private prototype into the interface prototype...
- `promote_to_getters` (function) [`src/js_env.c:301`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L301) `static int promote_to_getters(JSContext *ctx, JSValueConst vals, JSValueConst proto)` -- Moves every own property of `vals` onto `proto` as an enumerable, configurable getter * named "get <key>" with no...
- `build_navigator` (function) [`src/js_env.c:326`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L326) `static int build_navigator(JSContext *ctx, JSValueConst global, const char *ua_override,
        ...`
- `build_screen` (function) [`src/js_env.c:419`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L419) `static int build_screen(JSContext *ctx, JSValueConst global, int w, int h)`
- `build_crypto` (function) [`src/js_env.c:463`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L463) `static int build_crypto(JSContext *ctx, JSValueConst global)`
- `build_perf_timing` (function) [`src/js_env.c:477`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L477) `static int build_perf_timing(JSContext *ctx, JSValueConst perf)`
- `build_perf_navigation` (function) [`src/js_env.c:491`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L491) `static int build_perf_navigation(JSContext *ctx, JSValueConst perf)`
- `build_performance` (function) [`src/js_env.c:503`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L503) `static int build_performance(JSContext *ctx, JSValueConst global, int exact)`
- `override_date_now` (function) [`src/js_env.c:535`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L535) `static int override_date_now(JSContext *ctx, JSValueConst global, int exact)` -- Replaces the built-in Date.now with the coarsened version, non-writable and * non-configurable so a script cannot...
- `make_readback` (function) [`src/js_env.c:579`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L579) `static JSValue make_readback(JSContext *ctx, uint64_t key)`
- `build_readback_obj` (function) [`src/js_env.c:587`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L587) `static int build_readback_obj(JSContext *ctx, JSValueConst global,
                              ...`
- `je_install` (function) [`src/js_env.c:600`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L600) `je_status je_install(js_context *ctx, int screen_w, int screen_h)`
- `je_install_identity` (function) [`src/js_env.c:604`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L604) `je_status je_install_identity(js_context *ctx, int screen_w, int screen_h,
                      ...`
- `je_install_identity_trusted` (function) [`src/js_env.c:609`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L609) `je_status je_install_identity_trusted(js_context *ctx, int screen_w, int screen_h,
              ...`
- `je_install_canvas` (function) [`src/js_env.c:630`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_env.c#L630) `je_status je_install_canvas(js_context *ctx, uint64_t readback_key)`

## src/js_event_model.c
Depends on: [`include/js_event_model.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_event_model.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jev_install` (function) [`src/js_event_model.c:158`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_event_model.c#L158) `int jev_install(js_context *jc)`

## src/js_event_target.c
Depends on: [`include/js_event_target.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_event_target.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jet_install` (function) [`src/js_event_target.c:63`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_event_target.c#L63) `int jet_install(js_context *jc)`

## src/js_events.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jd_click_state_new` (function) [`src/js_events.c:30`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L30) `jd_click_state *jd_click_state_new(void)`
- `jd_click_state_free` (function) [`src/js_events.c:35`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L35) `void jd_click_state_free(jd_click_state *s)`
- `jd_install_events` (function) [`src/js_events.c:39`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L39) `jd_status jd_install_events(js_context *ctx, jd_click_state *state)`
- `jd_eval_default_action` (function) [`src/js_events.c:53`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L53) `static int jd_eval_default_action(JSContext *jsctx, const char *src, size_t n,
                  ...` -- Runs one engine event-dispatch expression and maps its result to the C contract: 1 = default action proceeds, 0 = a...
- `jd_fire_click` (function) [`src/js_events.c:67`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L67) `int jd_fire_click(js_context *ctx, dom_node_id node_id)`
- `jd_fire_click_at` (function) [`src/js_events.c:71`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L71) `int jd_fire_click_at(js_context *ctx, dom_node_id node_id, int client_x, int client_y)`
- `jd_fire_submit_from` (function) [`src/js_events.c:85`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L85) `int jd_fire_submit_from(js_context *ctx, dom_node_id form_node_id, dom_node_id from)` -- Fires the submit event for form_node_id.
- `jd_fire_submit` (function) [`src/js_events.c:97`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L97) `int jd_fire_submit(js_context *ctx, dom_node_id form_node_id)`
- `jd_call_host` (function) [`src/js_events.c:115`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L115) `static int32_t jd_call_host(JSContext *jsctx, const char *name, int argc, JSValue *argv, int32_t ...` -- Calls the host function `name` (a private member of __G) with args it takes over; *out gets its integer result, or...
- `jd_fire_host_key` (function) [`src/js_events.c:138`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L138) `static int jd_fire_host_key(JSContext *jsctx, dom_node_id node, const char *type, const char *key...` -- One key of the window (spec/js_dom.md 7d). "hostkey": sent to document.activeElement, where `value` is the character...
- `jd_fire_event` (function) [`src/js_events.c:150`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L150) `int jd_fire_event(js_context *ctx, dom_node_id node_id,
                  const char *event_type,...`
- `jd_focus_node` (function) [`src/js_events.c:187`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L187) `dom_node_id jd_focus_node(js_context *ctx)`
- `jd_fire_mouse_event` (function) [`src/js_events.c:199`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_events.c#L199) `int jd_fire_mouse_event(js_context *ctx, dom_node_id node_id,
                        const char ...`

## src/js_ext.c
Depends on: [`include/js_ext.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_ext.h)
- `jx_port_new` (function) [`src/js_ext.c:22`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L22) `jx_port *jx_port_new(js_context *ctx)`
- `jx_port_free` (function) [`src/js_ext.c:40`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L40) `void jx_port_free(jx_port *p)`
- `jx_port_seq` (function) [`src/js_ext.c:48`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L48) `int32_t jx_port_seq(const jx_port *p)`
- `jx_port_set_seq` (function) [`src/js_ext.c:57`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L57) `void jx_port_set_seq(jx_port *p, int32_t seq)`
- `arr_len` (function) [`src/js_ext.c:61`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L61) `static uint32_t arr_len(JSContext *js, JSValueConst a)`
- `jx_channel` (function) [`src/js_ext.c:70`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L70) `static JSValue jx_channel(JSContext *js, JSValueConst this_val, int argc, JSValueConst *argv,
   ...` -- void jx_port_set_seq(jx_port *p, int32_t seq) { if (p != NULL && seq >= 0 && seq < 0x7ffffff0)...
- `jx_port_offer` (function) [`src/js_ext.c:108`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L108) `int jx_port_offer(jx_port *p, uint16_t ext, char *name)`
- `queued_bytes` (function) [`src/js_ext.c:135`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L135) `static size_t queued_bytes(jx_port *p)`
- `jx_port_push` (function) [`src/js_ext.c:143`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L143) `int jx_port_push(jx_port *p, uint16_t ext, const char *data, size_t len)`
- `jx_port_take` (function) [`src/js_ext.c:156`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L156) `size_t jx_port_take(jx_port *p, jx_msg *out, size_t cap)`
- `jx_msgs_free` (function) [`src/js_ext.c:199`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L199) `void jx_msgs_free(jx_msg *m, size_t n)`
- `jx_port_deliver` (function) [`src/js_ext.c:204`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_ext.c#L204) `int jx_port_deliver(jx_port *p, uint16_t ext, const char *data, size_t len)`

## src/js_fetch.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_dom_internal.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jd_pack_ptr` (function) [`src/js_fetch.c:29`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L29) `static void jd_pack_ptr(JSContext *ctx, JSValue *out2, const void *p)` -- Carry the host fetch fn + its ctx as a function's closure data, each split into 32-bit halves (no assumption about...
- `jd_unpack_ptr` (function) [`src/js_fetch.c:34`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L34) `static void *jd_unpack_ptr(JSContext *ctx, JSValueConst lo, JSValueConst hi)`
- `jd_reply_object` (function) [`src/js_fetch.c:44`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L44) `static JSValue jd_reply_object(JSContext *ctx, int rc, int status, const char *rbody,
           ...` -- The object the shim sees for one reply (shared by the synchronous host call and the deferred * delivery).
- `jd_body_arg` (function) [`src/js_fetch.c:71`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L71) `static const char *jd_body_arg(JSContext *ctx, JSValueConst v, size_t *len, const char **owned)` -- A request body: a Uint8Array crosses as its bytes (borrowed: valid while argv lives and no script * runs), anything...
- `m_host_fetch` (function) [`src/js_fetch.c:83`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L83) `static JSValue m_host_fetch(JSContext *ctx, JSValueConst this_val,
                            in...` -- __hostFetch(method, url, body) -> { status, body, contentType }.
- `m_host_fetch_async` (function) [`src/js_fetch.c:114`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L114) `static JSValue m_host_fetch_async(JSContext *ctx, JSValueConst this_val,
                        ...` -- __hostFetchAsync(method, url, body, headers) -> bool: queues the request with the host and * returns at once; the...
- `send` (function) [`src/js_fetch.c:137`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L137) `* callbacks fire right after send();`
- `task` (function) [`src/js_fetch.c:349`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L349) `* current task (the page never waits on it);`
- `jd_install_xhr` (function) [`src/js_fetch.c:373`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L373) `jd_status jd_install_xhr(js_context *ctx, jd_fetch_fn fn, void *fetch_ctx)`
- `jd_net_deliver` (function) [`src/js_fetch.c:377`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L377) `jd_status jd_net_deliver(js_context *ctx, int pos, int rc, int status, const char *body, size_t l...`
- `jd_install_xhr_ex` (function) [`src/js_fetch.c:400`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_fetch.c#L400) `jd_status jd_install_xhr_ex(js_context *ctx, jd_fetch_fn fn, void *fetch_ctx,
                   ...`

## src/js_geom.c
Depends on: [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_geom.h)
- `jg_init` (function) [`src/js_geom.c:17`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L17) `void jg_init(jg_table *t)`
- `jg_free` (function) [`src/js_geom.c:21`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L21) `void jg_free(jg_table *t)`
- `clamp_coord` (function) [`src/js_geom.c:27`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L27) `static int32_t clamp_coord(double v, double lo)`
- `grow` (function) [`src/js_geom.c:33`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L33) `static int grow(jg_table *t)`
- `push` (function) [`src/js_geom.c:47`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L47) `static int push(jg_table *t, dom_node_id node, int32_t x, int32_t y, int32_t w, int32_t h,
      ...`
- `add` (function) [`src/js_geom.c:54`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L54) `static int add(jg_table *t, dom_node_id node, double x, double y, double w, double h, int32_t flags)`
- `jg_add` (function) [`src/js_geom.c:63`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L63) `int jg_add(jg_table *t, dom_node_id node, double x, double y, double w, double h)`
- `jg_add_box` (function) [`src/js_geom.c:67`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L67) `int jg_add_box(jg_table *t, dom_node_id node, double x, double y, double w, double h, int oof)`
- `unite` (function) [`src/js_geom.c:73`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L73) `static int unite(int32_t *x, int32_t *y, int32_t *w, int32_t *h,
                 int32_t bx, int...` -- Grows the rect at *x..*h to contain bx..bh; returns 1 if it changed.
- `unite_extent` (function) [`src/js_geom.c:87`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L87) `static int unite_extent(jg_rect *a, const jg_rect *b)`
- `unite_own` (function) [`src/js_geom.c:92`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L92) `static int unite_own(jg_rect *a, const jg_rect *b)` -- int64_t ay1 = (int64_t)*y + *h, by1 = (int64_t)by + bh; int64_t nw = (ax1 > bx1 ? ax1 : bx1) - x0, nh = (ay1 > by1 ?...
- `merge_same_node` (function) [`src/js_geom.c:101`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L101) `static void merge_same_node(jg_rect *a, const jg_rect *b)` -- static int unite_extent(jg_rect *a, const jg_rect *b) { return unite(&a->ex, &a->ey, &a->ew, &a->eh, b->ex, b->ey...
- `cmp_node` (function) [`src/js_geom.c:111`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L111) `static int cmp_node(const void *pa, const void *pb)`
- `jg_finish` (function) [`src/js_geom.c:116`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L116) `int jg_finish(jg_table *t)`
- `jg_find` (function) [`src/js_geom.c:129`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L129) `const jg_rect *jg_find(const jg_table *t, dom_node_id node)`
- `slot_of` (function) [`src/js_geom.c:135`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L135) `static uint32_t slot_of(dom_node_id n)`
- `index_of` (function) [`src/js_geom.c:142`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L142) `static size_t index_of(jg_table *t, uint32_t *slots, dom_node_id node, const jg_rect *seed,
     ...` -- Index of node in t->r via the local hash, inserting an entry with only seed's extent * when absent.
- `jg_aggregate` (function) [`src/js_geom.c:157`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L157) `int jg_aggregate(jg_table *t, dom_node_id (*parent)(void *ctx, dom_node_id node), void *ctx)`
- `jg_wire_len` (function) [`src/js_geom.c:203`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L203) `size_t jg_wire_len(const jg_table *t)`
- `jg_encode` (function) [`src/js_geom.c:207`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L207) `int jg_encode(const jg_table *t, int32_t *out, size_t cap)`
- `in_range` (function) [`src/js_geom.c:223`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L223) `static int in_range(int32_t v, int32_t lo)`
- `jg_decode` (function) [`src/js_geom.c:227`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L227) `int jg_decode(const int32_t *in, size_t n, jg_table *out)`
- `fnv` (function) [`src/js_geom.c:254`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L254) `static uint64_t fnv(uint64_t h, int32_t v)`
- `jg_hash` (function) [`src/js_geom.c:263`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_geom.c#L263) `uint64_t jg_hash(const jg_table *t)`

## src/js_idl.c
Depends on: [`include/js_idl.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_idl.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_native_internal.h)
- `jid_install` (function) [`src/js_idl.c:168`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_idl.c#L168) `int jid_install(js_context *jc)`
- `jid_finish` (function) [`src/js_idl.c:178`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_idl.c#L178) `int jid_finish(js_context *jc)`


Next: [API_p15.md](Agent-API_p15)
