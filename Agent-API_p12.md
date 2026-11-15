# API (page 12 of 12)
Previous: [API_p11.md](Agent-API_p11)

## src/text_case.c
Depends on: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/css.h), [`include/text_case.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/text_case.h)
- `pair_parity` (function) [`src/text_case.c:8`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L8) `static int pair_parity(uint32_t cp)` -- Latin Extended-A and the Cyrillic historic block pair letters on adjacent code points, uppercase first.
- `tc_upper` (function) [`src/text_case.c:18`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L18) `uint32_t tc_upper(uint32_t cp)`
- `tc_lower` (function) [`src/text_case.c:37`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L37) `uint32_t tc_lower(uint32_t cp)`
- `tc_is_lower` (function) [`src/text_case.c:54`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L54) `int tc_is_lower(uint32_t cp)`
- `utf8_decode` (function) [`src/text_case.c:61`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L61) `static size_t utf8_decode(const unsigned char *s, size_t n, uint32_t *cp)` -- Decodes one UTF-8 code point of s[0,n) into *cp.
- `utf8_put` (function) [`src/text_case.c:79`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L79) `static void utf8_put(uint32_t cp, size_t len, unsigned char *out)` -- if ((c >> 5) == 0x6) { if (n < 2 || (s[1] & 0xC0) != 0x80) return 0; cp = ((c & 0x1Fu) << 6) | (s[1] & 0x3Fu)...
- `utf8_len_of` (function) [`src/text_case.c:91`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L91) `static size_t utf8_len_of(uint32_t cp)`
- `tc_transform` (function) [`src/text_case.c:95`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L95) `size_t tc_transform(const char *s, size_t n, int transform, int word_start,
                    c...`
- `tc_smallcaps_runs` (function) [`src/text_case.c:117`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_case.c#L117) `size_t tc_smallcaps_runs(const char *s, size_t n, tc_run *out, size_t cap)`

## src/text_shape.c
Depends on: [`include/css.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/css.h), [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/text_shape.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/webfont.h)
- `entry_opsz_for` (function) [`src/text_shape.c:57`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L57) `static int entry_opsz_for(const tsh_entry *e, double px)` -- The optical size a face is set at for a font size of px (CSS Fonts 4 section 8.1, * font-optical-sizing:auto): the...
- `entry_apply_size` (function) [`src/text_shape.c:66`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L66) `static void entry_apply_size(tsh_entry *e, double px)` -- Points the entry's HarfBuzz font at the instance for this size.
- `generic_name` (function) [`src/text_shape.c:93`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L93) `static const char *generic_name(int family)`
- `backend_init` (function) [`src/text_shape.c:103`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L103) `static int backend_init(void)`
- `read_font_file` (function) [`src/text_shape.c:120`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L120) `static unsigned char *read_font_file(const char *path, long *out_n)`
- `characters` (function) [`src/text_shape.c:138`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L138) `* hold characters ('-', ':') that the pattern syntax treats specially. */ static int load_entry_file(tsh_entry *e...`
- `load_entry_named` (function) [`src/text_shape.c:141`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L141) `static int load_entry_named(tsh_entry *e, const char *fam, int bold, int italic)`
- `load_entry_file` (function) [`src/text_shape.c:171`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L171) `static int load_entry_file(tsh_entry *e, const char *path, int index)` -- Loads face `index` of the font file at `path` into e (FreeType + cairo + * HarfBuzz over one owned copy of the bytes).
- `load_entry` (function) [`src/text_shape.c:207`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L207) `static int load_entry(tsh_entry *e, int family, int bold, int italic)`
- `get_entry` (function) [`src/text_shape.c:211`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L211) `static tsh_entry *get_entry(int family, int bold, int italic)`
- `web_entry_free` (function) [`src/text_shape.c:239`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L239) `static void web_entry_free(tsh_web *w)`
- `slice` (function) [`src/text_shape.c:251`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L251) `* woff2 slice (spec/webfont.md);`
- `web_magic_ok` (function) [`src/text_shape.c:252`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L252) `static int web_magic_ok(const unsigned char *b, size_t n)` -- True for font programs FreeType parses without new decoders: wOFF/TrueType/ CFF-OpenType (and the mac aliases). wOF2...
- `web_make_entry` (function) [`src/text_shape.c:309`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L309) `static int web_make_entry(tsh_entry *e, const unsigned char *bytes, size_t nbytes, int bold,
    ...`
- `blob` (function) [`src/text_shape.c:333`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L333) `* blob (it shaped every character to .notdef): its face is built over the tables * FreeType already decoded. A bare...`
- `tsh_webfont_register` (function) [`src/text_shape.c:371`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L371) `int tsh_webfont_register(const char *name,
                         const unsigned char *bytes, s...`
- `tsh_webfont_clear` (function) [`src/text_shape.c:428`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L428) `void tsh_webfont_clear(void)`
- `web_find` (function) [`src/text_shape.c:434`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L434) `static tsh_entry *web_find(unsigned h, int bold, int italic)`
- `entry_free` (function) [`src/text_shape.c:446`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L446) `static void entry_free(tsh_entry *e)`
- `ascii_ieq` (function) [`src/text_shape.c:459`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L459) `static int ascii_ieq(const char *a, const char *b)`
- `tsh_family_is_generic` (function) [`src/text_shape.c:468`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L468) `int tsh_family_is_generic(const char *name)`
- `tsh_pick_from_list` (function) [`src/text_shape.c:480`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L480) `int tsh_pick_from_list(const char *list, tsh_name_resolver resolve, void *ctx,
                  ...`
- `tsh_pick_family` (function) [`src/text_shape.c:501`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L501) `const char *tsh_pick_family(const char *req, const char *const *subs, const int *strong,
        ...`
- `fc_installed` (function) [`src/text_shape.c:514`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L514) `static int fc_installed(const char *name, void *ctx)` -- const char *tsh_pick_family(const char *req, const char *const *subs, const int *strong, size_t n, int...
- `fc_resolve` (function) [`src/text_shape.c:557`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L557) `static int fc_resolve(const char *name, char *out, size_t cap, void *ctx)`
- `local_clear` (function) [`src/text_shape.c:602`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L602) `static void local_clear(void)`
- `lfam_index` (function) [`src/text_shape.c:613`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L613) `static int lfam_index(const char *fam)`
- `tsh_local_handle` (function) [`src/text_shape.c:621`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L621) `int tsh_local_handle(const char *list)`
- `local_entry` (function) [`src/text_shape.c:640`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L640) `static tsh_entry *local_entry(int handle, int bold, int italic)`
- `get_entry_ex` (function) [`src/text_shape.c:660`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L660) `static tsh_entry *get_entry_ex(const tsh_font *f)` -- Entry for a full font selector: a registered @font-face wins over the local bucket stack; a set-but-unregistered...
- `tsh_ready` (function) [`src/text_shape.c:672`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L672) `int tsh_ready(void)`
- `tsh_shape` (function) [`src/text_shape.c:677`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L677) `tsh_status tsh_shape(const tsh_font *f, double px, const char *text, size_t len,
                ...`
- `utf8_next` (function) [`src/text_shape.c:727`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L727) `static unsigned utf8_next(const char *s, size_t n, size_t *len)` -- Decodes one UTF-8 sequence at s[0..n): the code point (U+FFFD for a malformed * sequence) and its byte length (>= 1...
- `is_private_use` (function) [`src/text_shape.c:746`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L746) `static int is_private_use(unsigned cp)` -- if (l > n) l = 1; if (l == 1) { *len = 1; return (c < 0x80) ? c : 0xFFFDu; } unsigned cp = c & (0x7fu >> l); for...
- `rides_previous` (function) [`src/text_shape.c:751`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L751) `static int rides_previous(unsigned cp)` -- cp = (cp << 6) | (u[k] & 0x3fu); } len = l; return cp; } #define TSH_BLANK_GLYPH ((unsigned long)-1) /* Private Use...
- `tsh_segment` (function) [`src/text_shape.c:759`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L759) `int tsh_segment(const char *text, size_t len, tsh_cover_fn cover, void *ctx,
                tsh_...`
- `fb_clear` (function) [`src/text_shape.c:812`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L812) `static void fb_clear(void)`
- `fb_match_covering` (function) [`src/text_shape.c:832`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L832) `static FcPattern *fb_match_covering(FcPattern *pat, FcCharSet *cs)` -- Best fontconfig match for `pat` among the installed fonts that contain every code point of `cs`.
- `fb_entry` (function) [`src/text_shape.c:854`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L854) `static tsh_entry *fb_entry(unsigned cp, int bold)`
- `fb_entry_uncached` (function) [`src/text_shape.c:871`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L871) `static tsh_entry *fb_entry_uncached(unsigned cp, int bold)`
- `cover_cp` (function) [`src/text_shape.c:941`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L941) `static int cover_cp(unsigned cp, void *vctx)` -- cover callback: 0 when the requested face has the glyph (or nothing else * does), else the id of the fallback face...
- `shape_entry` (function) [`src/text_shape.c:955`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L955) `static tsh_status shape_entry(tsh_entry *e, double px, const char *text, size_t len,
            ...` -- static int cover_cp(unsigned cp, void *vctx) { tsh_cover_ctx *c = (tsh_cover_ctx *)vctx; hb_codepoint_t g; if (cp ==...
- `shape_runs` (function) [`src/text_shape.c:992`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L992) `static tsh_status shape_runs(cairo_t *cr, const tsh_font *f, double px, double x,
               ...` -- Measures (cr == NULL) or draws [text,len) run by run, each with the face that * has its glyphs.
- `tsh_measure` (function) [`src/text_shape.c:1073`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L1073) `double tsh_measure(const tsh_font *f, double px, const char *text, size_t len)`
- `tsh_draw` (function) [`src/text_shape.c:1108`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L1108) `tsh_status tsh_draw(cairo_t *cr, const tsh_font *f, double px,
                    double x, doub...`
- `tsh_face` (function) [`src/text_shape.c:1115`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L1115) `cairo_font_face_t *tsh_face(const tsh_font *f)`
- `tsh_shutdown` (function) [`src/text_shape.c:1121`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/text_shape.c#L1121) `void tsh_shutdown(void)`

## src/textfield.c
Depends on: [`include/textfield.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/textfield.h)
- `whole` (function) [`src/textfield.c:6`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L6) `* the buffer is rejected whole (fail closed), never applied partially.
 */

#include "textfield.h...`
- `tf_clear` (function) [`src/textfield.c:20`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L20) `void tf_clear(tf_field *f)`
- `tf_set` (function) [`src/textfield.c:24`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L24) `tf_status tf_set(tf_field *f, const char *s)`
- `tf_insert` (function) [`src/textfield.c:35`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L35) `tf_status tf_insert(tf_field *f, char c)`
- `tf_backspace` (function) [`src/textfield.c:47`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L47) `void tf_backspace(tf_field *f)`
- `tf_delete` (function) [`src/textfield.c:55`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L55) `void tf_delete(tf_field *f)`
- `tf_move` (function) [`src/textfield.c:62`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L62) `void tf_move(tf_field *f, long delta)`
- `tf_home` (function) [`src/textfield.c:73`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L73) `void tf_home(tf_field *f)`
- `tf_end` (function) [`src/textfield.c:78`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L78) `void tf_end(tf_field *f)`
- `tf_text` (function) [`src/textfield.c:83`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L83) `const char *tf_text(const tf_field *f)`
- `tf_len` (function) [`src/textfield.c:87`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L87) `size_t tf_len(const tf_field *f)`
- `tf_cursor` (function) [`src/textfield.c:91`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/textfield.c#L91) `size_t tf_cursor(const tf_field *f)`

## src/tls_impersonate.c
Depends on: [`include/tls_impersonate.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/tls_impersonate.h)
- `ti_should_impersonate` (function) [`src/tls_impersonate.c:18`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L18) `int ti_should_impersonate(int host_in_allowlist, int host_js_enabled,
                          i...`
- `bounded_len` (function) [`src/tls_impersonate.c:25`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L25) `static size_t bounded_len(const char *s, size_t max)`
- `put_u8` (function) [`src/tls_impersonate.c:35`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L35) `static void put_u8(ti_wr *w, uint8_t v)`
- `put_u32` (function) [`src/tls_impersonate.c:40`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L40) `static void put_u32(ti_wr *w, uint32_t v)`
- `put_u64` (function) [`src/tls_impersonate.c:48`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L48) `static void put_u64(ti_wr *w, uint64_t v)`
- `put_blob` (function) [`src/tls_impersonate.c:53`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L53) `static void put_blob(ti_wr *w, const uint8_t *b, size_t n)`
- `get_u8` (function) [`src/tls_impersonate.c:65`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L65) `static uint8_t get_u8(ti_rd *r)`
- `get_u32` (function) [`src/tls_impersonate.c:70`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L70) `static uint32_t get_u32(ti_rd *r)`
- `get_u64` (function) [`src/tls_impersonate.c:80`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L80) `static uint64_t get_u64(ti_rd *r)`
- `get_bytes` (function) [`src/tls_impersonate.c:89`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L89) `static void get_bytes(ti_rd *r, size_t cap, uint8_t **out, size_t *out_len)` -- | ((uint32_t)r->p[r->off + 3] << 24); r->off += 4; return v; } static uint64_t get_u64(ti_rd *r) { if (r->err ||...
- `get_str` (function) [`src/tls_impersonate.c:103`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L103) `static char *get_str(ti_rd *r, size_t cap)` -- static void get_bytes(ti_rd *r, size_t cap, uint8_t **out, size_t *out_len) { out = NULL; *out_len = 0; uint32_t n =...
- `valid_profile` (function) [`src/tls_impersonate.c:116`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L116) `static int valid_profile(int p)`
- `ti_encode_req` (function) [`src/tls_impersonate.c:122`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L122) `size_t ti_encode_req(const ti_req *r, uint8_t *out, size_t out_cap)`
- `ti_decode_req` (function) [`src/tls_impersonate.c:140`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L140) `int ti_decode_req(const uint8_t *in, size_t len, ti_req *out)`
- `ti_req_free` (function) [`src/tls_impersonate.c:166`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L166) `void ti_req_free(ti_req *r)`
- `ti_encode_resp` (function) [`src/tls_impersonate.c:177`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L177) `size_t ti_encode_resp(const ti_resp *r, uint8_t *out, size_t out_cap)`
- `ti_decode_resp` (function) [`src/tls_impersonate.c:196`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L196) `int ti_decode_resp(const uint8_t *in, size_t len, ti_resp *out)`
- `ti_resp_free` (function) [`src/tls_impersonate.c:230`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/tls_impersonate.c#L230) `void ti_resp_free(ti_resp *r)`

## src/ui_layout.c
Depends on: [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/ui.h)
- `layout_push` (function) [`src/ui_layout.c:13`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ui_layout.c#L13) `static int layout_push(ui_layout *lay, size_t offset, size_t len)`
- `ui_wrap_text` (function) [`src/ui_layout.c:27`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ui_layout.c#L27) `ui_status ui_wrap_text(const char *text, size_t len, size_t max_cols, ui_layout *out)`
- `ui_layout_free` (function) [`src/ui_layout.c:91`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ui_layout.c#L91) `void ui_layout_free(ui_layout *lay)`
- `ui_clamp_scroll` (function) [`src/ui_layout.c:99`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ui_layout.c#L99) `size_t ui_clamp_scroll(size_t desired, size_t total_lines, size_t viewport_lines)`

## src/url.c
Depends on: [`include/url.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/url.h)
- `ci_prefix` (function) [`src/url.c:20`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L20) `static int ci_prefix(const char *haystack, const char *prefix)` -- produced; every assembly is bounded and reports overflow rather than truncate.  #define _POSIX_C_SOURCE 200809L...
- `copy_checked` (function) [`src/url.c:32`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L32) `static int copy_checked(char *out, size_t outsz, const char *src)` -- /* Case-insensitive: does haystack start with prefix? static int ci_prefix(const char *haystack, const char *prefix)...
- `cat_checked` (function) [`src/url.c:40`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L40) `static int cat_checked(char *out, size_t outsz, const char *src)` -- +haystack; ++prefix; } return 1; } /* Bounded copy: out gets src (NUL-terminated).
- `ncat_checked` (function) [`src/url.c:49`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L49) `static int ncat_checked(char *out, size_t outsz, const char *src, size_t n)` -- memcpy(out, src, n + 1); return 0; } /* Bounded append: out += src.
- `url_has_scheme` (function) [`src/url.c:59`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L59) `int url_has_scheme(const char *s)`
- `url_is_https` (function) [`src/url.c:73`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L73) `int url_is_https(const char *s)`
- `url_validate_https` (function) [`src/url.c:80`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L80) `url_status url_validate_https(const char *url)`
- `url_authority_len` (function) [`src/url.c:91`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L91) `size_t url_authority_len(const char *url)`
- `out_pop_segment` (function) [`src/url.c:102`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L102) `static void out_pop_segment(char *out, size_t *olen)` -- RFC 3986 3.2: the authority ends at the first '/', '?' or '#'.
- `url_remove_dot_segments` (function) [`src/url.c:109`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L109) `url_status url_remove_dot_segments(const char *path, char *out, size_t outsz)`
- `dir_len` (function) [`src/url.c:159`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L159) `static size_t dir_len(const char *base)` -- Length of base up to and including the last path '/', ignoring query/fragment. * If the path carries no slash...
- `url_resolve_https` (function) [`src/url.c:170`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L170) `url_status url_resolve_https(const char *base, const char *ref,
                             char...`
- `is_space` (function) [`src/url.c:218`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L218) `static int is_space(int c)`
- `is_unreserved` (function) [`src/url.c:222`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L222) `static int is_unreserved(int c)`
- `append_query_encoded` (function) [`src/url.c:229`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L229) `static int append_query_encoded(char *out, size_t outsz, const char *src)` -- Percent-encodes src into a query value appended to out (space -> '+', every * non-unreserved byte -> %XX).
- `assumed` (function) [`src/url.c:254`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L254) `* assumed (the caller already routed whitespace to search). */
static int looks_like_host(const c...`
- `build_search` (function) [`src/url.c:303`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L303) `static url_status build_search(const char *query, char *out, size_t outsz)`
- `url_omnibox` (function) [`src/url.c:309`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L309) `url_status url_omnibox(const char *input, url_omni_kind *kind, char *out, size_t outsz)`
- `host_equals` (function) [`src/url.c:378`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L378) `static int host_equals(const url_parts *p, const char *want)` -- Any remaining explicit scheme is never executed nor downgraded: search for it * (so "javascript:...", "file:..."...
- `query_find_q` (function) [`src/url.c:393`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L393) `static const char *query_find_q(const char *search, size_t len, size_t *vlen)` -- Returns a pointer to the value of the "q" parameter within a "?a=b&q=v&..." search span, with its length in *vlen...
- `url_search_rewrite` (function) [`src/url.c:411`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L411) `url_status url_search_rewrite(const char *url, char *out, size_t outsz)`
- `url_extract_userinfo` (function) [`src/url.c:431`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L431) `url_status url_extract_userinfo(const char *url, char *out, size_t outsz,
                       ...`
- `url_is_file` (function) [`src/url.c:525`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L525) `int url_is_file(const char *s)`
- `url_file_path` (function) [`src/url.c:531`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L531) `const char *url_file_path(const char *s)`
- `url_resolve_file` (function) [`src/url.c:535`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L535) `url_status url_resolve_file(const char *base, const char *ref, char *out, size_t outsz)`
- `url_split` (function) [`src/url.c:584`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L584) `url_status url_split(const char *url, url_parts *out)`
- `copy_bounded` (function) [`src/url.c:645`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L645) `static url_status copy_bounded(char *out, size_t outsz, const char *a, size_t alen,
             ...`
- `url_history_target` (function) [`src/url.c:654`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/url.c#L654) `url_status url_history_target(const char *base, const char *ref, char *out, size_t outsz)`

## src/web_storage.c
Depends on: [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/web_storage.h)
- `get_u32` (function) [`src/web_storage.c:25`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L25) `static uint32_t get_u32(const unsigned char *p)`
- `utf8_ok` (function) [`src/web_storage.c:32`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L32) `static int utf8_ok(const unsigned char *s, size_t n)` -- Well-formed UTF-8, allowing encoded surrogates (WTF-8): a JS string may hold a lone surrogate and rejecting it would...
- `key_cmp` (function) [`src/web_storage.c:56`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L56) `static int key_cmp(const void *a, const void *b)`
- `check` (function) [`src/web_storage.c:65`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L65) `static int check(const char *blob, size_t len, size_t *bytes_out)` -- return 1; } typedef struct key_ref { const unsigned char *p; uint32_t n; } key_ref; static int key_cmp(const void...
- `wst_decode_check` (function) [`src/web_storage.c:101`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L101) `int wst_decode_check(const char *blob, size_t len)`
- `wst_new` (function) [`src/web_storage.c:105`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L105) `wst_db *wst_new(void)`
- `wst_free` (function) [`src/web_storage.c:109`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L109) `void wst_free(wst_db *db)`
- `find` (function) [`src/web_storage.c:118`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L118) `static wst_origin *find(const wst_db *db, const char *origin)`
- `wst_encode` (function) [`src/web_storage.c:125`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L125) `int wst_encode(const wst_db *db, const char *origin, char **out, size_t *len)`
- `wst_replace` (function) [`src/web_storage.c:140`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L140) `int wst_replace(wst_db *db, const char *origin, const char *blob, size_t len)`
- `wst_origin_bytes` (function) [`src/web_storage.c:175`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L175) `size_t wst_origin_bytes(const wst_db *db, const char *origin)`
- `wst_foreach` (function) [`src/web_storage.c:181`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L181) `int wst_foreach(const char *blob, size_t len,
                void (*fn)(void *ctx, const char *k...`
- `put_u32` (function) [`src/web_storage.c:201`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L201) `static void put_u32(char *b, uint32_t v)`
- `wst_pack` (function) [`src/web_storage.c:206`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/web_storage.c#L206) `int wst_pack(const char *const *keys, const size_t *klens,
             const char *const *vals, ...`

## src/webcaps.c
Depends on: [`include/webcaps.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/webcaps.h)
- `wc_safe` (function) [`src/webcaps.c:10`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webcaps.c#L10) `wc_caps wc_safe(void)`
- `wc_derive` (function) [`src/webcaps.c:15`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webcaps.c#L15) `wc_caps wc_derive(wc_input in)`
- `wc_from_flags` (function) [`src/webcaps.c:35`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webcaps.c#L35) `wc_caps wc_from_flags(bool js, bool css, bool images)`
- `wc_render_caps` (function) [`src/webcaps.c:46`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webcaps.c#L46) `rdp_caps wc_render_caps(wc_caps c)`

## src/webfont.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/data_url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/webfont.h)
- `candidates` (function) [`src/webfont.c:7`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L7) `* understanding just far enough to find candidates (family + first url() per * src entry + weight/style descriptors);`
- `is_ws` (function) [`src/webfont.c:19`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L19) `static int is_ws(char c)`
- `lower_ch` (function) [`src/webfont.c:23`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L23) `static int lower_ch(char c)`
- `ci_eq_span` (function) [`src/webfont.c:28`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L28) `static int ci_eq_span(const char *s, size_t n, const char *kw)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> static int is_ws(char c) { return c == ' ' || c == '\t'...
- `wf_list_free` (function) [`src/webfont.c:49`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L49) `void wf_list_free(wf_list *l)`
- `wf_ref_move` (function) [`src/webfont.c:64`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L64) `void wf_ref_move(wf_ref *dst, wf_ref *src)`
- `wf_supported_format` (function) [`src/webfont.c:74`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L74) `int wf_supported_format(const char *fmt)`
- `emit_slot` (function) [`src/webfont.c:86`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L86) `static wf_ref *emit_slot(wf_list *out)` -- The base token: `woff2-variations` and `woff2 supports variations` (which the * scanner may have truncated) name the...
- `emit_family_format` (function) [`src/webfont.c:101`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L101) `static void emit_family_format(wf_ref *r, const char *family, const char *format)`
- `span_is_data` (function) [`src/webfont.c:117`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L117) `static int span_is_data(const char *span, size_t slen)` -- if (fl >= WF_FAMILY_MAX) fl = WF_FAMILY_MAX - 1; memcpy(r->family, family, fl); r->family[fl] = '\0'; if (format !=...
- `emit` (function) [`src/webfont.c:129`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L129) `static void emit(wf_list *out, const char *family,
                 const char *url, size_t ulen,...` -- /* True when span[0,slen) is a data: URL (case-insensitive scheme). static int span_is_data(const char *span, size_t...
- `emit_data` (function) [`src/webfont.c:145`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L145) `static void emit_data(wf_list *out, const char *family,
                      const char *span, s...` -- Appends one data: ref, decoding the bytes NOW (a data: URL never fits url[]; * the bytes ride the ref instead).
- `scan_face_block` (function) [`src/webfont.c:182`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L182) `static void scan_face_block(const char *s, size_t bstart, size_t bend,
                          ...` -- Parses one @font-face {...} body (bstart..bend, braces excluded) into the block's family/weight/style, then emits...
- `lower_ch` (function) [`src/webfont.c:313`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L313) `&& lower_ch(s[k]) == 's' && k + 3 < bend
                && lower_ch(s[k + 1]) == 'r' && lower_ch...`
- `wf_scan` (function) [`src/webfont.c:429`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont.c#L429) `int wf_scan(const char *css, size_t len, wf_list *out)`

## src/webfont_load.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/data_url.h), [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/text_shape.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/url.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/webfont.h), [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/webfont_load.h)
- `here` (function) [`src/webfont_load.c:22`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont_load.c#L22) `* filtered here (a "" hint may still name one);`
- `ctype_ok` (function) [`src/webfont_load.c:24`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont_load.c#L24) `static int ctype_ok(const char *ct)` -- Content types worth downloading as fonts.
- `key_find` (function) [`src/webfont_load.c:66`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont_load.c#L66) `static int key_find(wf_key *keys, size_t nkeys, unsigned h, int b, int i)`
- `ref` (function) [`src/webfont_load.c:167`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont_load.c#L167) `* their ref (the register call copies what it keeps). */ if (!is_data) free(fbytes);`
- `scan_inline` (function) [`src/webfont_load.c:178`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont_load.c#L178) `static void scan_inline(const char *html, size_t len, const char *page_url,
                     ...` -- Finds inline <style>...</style> bodies in html (case-insensitive tags) and processes each sheet's refs against the...
- `wf_load_document` (function) [`src/webfont_load.c:229`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/webfont_load.c#L229) `int wf_load_document(wf_fetch_fn fetch, void *fctx, const char *page_url,
                     co...`

## src/wl_display.c
Depends on: [`include/wl_display.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/wl_display.h)
- `wd_index` (function) [`src/wl_display.c:13`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/wl_display.c#L13) `static int wd_index(const char *name, unsigned long *idx)`
- `wd_pick` (function) [`src/wl_display.c:27`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/wl_display.c#L27) `int wd_pick(const char *const *names, size_t n, char *out, size_t cap)`
- `wd_resolve_env` (function) [`src/wl_display.c:42`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/wl_display.c#L42) `int wd_resolve_env(void)`

## src/wl_guard.c
Depends on: [`include/wl_guard.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/wl_guard.h)
- `guard_main` (function) [`src/wl_guard.c:26`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/wl_guard.c#L26) `static void *guard_main(void *arg)`
- `wlg_start` (function) [`src/wl_guard.c:45`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/wl_guard.c#L45) `wl_guard *wlg_start(struct wl_display *display)`
- `wlg_stop` (function) [`src/wl_guard.c:61`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/wl_guard.c#L61) `void wlg_stop(wl_guard *g)`

## src/ws_hub.c
Depends on: [`include/ws_hub.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/ws_hub.h)
- `dup_str` (function) [`src/ws_hub.c:54`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L54) `static char *dup_str(const char *s)`
- `job_free` (function) [`src/ws_hub.c:63`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L63) `static void job_free(wh_job *j)`
- `job_str` (function) [`src/ws_hub.c:71`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L71) `static int job_str(wh_job *j, size_t slot, const char **field)` -- if (n == (size_t)-1) return NULL; char *d = (char *)malloc(n + 1); if (d != NULL) memcpy(d, s, n + 1); return d; }...
- `open_thread` (function) [`src/ws_hub.c:79`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L79) `static void *open_thread(void *arg)`
- `conn_clear` (function) [`src/ws_hub.c:98`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L98) `static void conn_clear(wh_conn *c)`
- `find_id` (function) [`src/ws_hub.c:104`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L104) `static wh_conn *find_id(wh_hub *h, int id)`
- `find_token` (function) [`src/ws_hub.c:110`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L110) `static wh_conn *find_token(wh_hub *h, uint64_t token)`
- `wh_new` (function) [`src/ws_hub.c:116`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L116) `wh_hub *wh_new(void)`
- `wh_free` (function) [`src/ws_hub.c:129`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L129) `void wh_free(wh_hub *h)`
- `wh_notify_fd` (function) [`src/ws_hub.c:144`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L144) `int wh_notify_fd(const wh_hub *h)`
- `wh_open_async` (function) [`src/ws_hub.c:148`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L148) `int wh_open_async(wh_hub *h, int id, const char *url, const sf_config *cfg)`
- `wh_on_notify` (function) [`src/ws_hub.c:192`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L192) `void wh_on_notify(wh_hub *h, wh_emit_fn emit, void *ctx)`
- `wh_send` (function) [`src/ws_hub.c:221`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L221) `int wh_send(wh_hub *h, int id, const void *data, size_t len, int binary)`
- `wh_close` (function) [`src/ws_hub.c:228`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L228) `void wh_close(wh_hub *h, int id)`
- `wh_close_all` (function) [`src/ws_hub.c:234`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L234) `void wh_close_all(wh_hub *h)`
- `wh_poll_fds` (function) [`src/ws_hub.c:240`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L240) `size_t wh_poll_fds(const wh_hub *h, struct pollfd *out, int *ids, size_t cap)`
- `fail_conn` (function) [`src/ws_hub.c:258`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L258) `static void fail_conn(wh_conn *c, int id, wh_emit_fn emit, void *ctx)` -- const wh_conn *c = &h->c[i]; if (!c->used || c->pending || c->ws == NULL) continue; int fd = sf_ws_fd(c->ws); if (fd...
- `wh_on_readable` (function) [`src/ws_hub.c:266`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L266) `void wh_on_readable(wh_hub *h, int id, wh_emit_fn emit, void *ctx)`
- `wh_count` (function) [`src/ws_hub.c:314`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/ws_hub.c#L314) `size_t wh_count(const wh_hub *h)`

## src/zoom.c
Depends on: [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/include/zoom.h)
- `zm_clamp` (function) [`src/zoom.c:14`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/zoom.c#L14) `int zm_clamp(int pct)`
- `zm_zoom_in` (function) [`src/zoom.c:20`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/zoom.c#L20) `int zm_zoom_in(int pct)`
- `zm_zoom_out` (function) [`src/zoom.c:28`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/zoom.c#L28) `int zm_zoom_out(int pct)`
- `zm_reset` (function) [`src/zoom.c:36`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/zoom.c#L36) `int zm_reset(void)`
- `zm_scale` (function) [`src/zoom.c:40`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/zoom.c#L40) `double zm_scale(int pct)`
- `zm_apply` (function) [`src/zoom.c:44`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/src/zoom.c#L44) `double zm_apply(double base_px, int pct)`

## tools/fbench.py
- `load_baseline` (function) [`tools/fbench.py:53`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L53) `def load_baseline()`
- `load_current` (function) [`tools/fbench.py:66`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L66) `def load_current()`
- `luma` (function) [`tools/fbench.py:79`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L79) `def luma(img)`
- `bands` (function) [`tools/fbench.py:83`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L83) `def bands(fd, ff, band)`
- `sbs` (function) [`tools/fbench.py:95`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L95) `def sbs(name, start, nrows)`
- `publish_readme` (function) [`tools/fbench.py:114`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L114) `def publish_readme(name, score)` -- Rewrite the README picture of `name` and the score printed beside its label.
- `run_timer` (function) [`tools/fbench.py:140`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L140) `def run_timer(tool, pages, runs)` -- Runs a timing tool over the pages; returns ({name: median ms}, exit code).
- `load_timing_baseline` (function) [`tools/fbench.py:158`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L158) `def load_timing_baseline()`
- `publish_timing` (function) [`tools/fbench.py:171`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L171) `def publish_timing(rows)` -- Rewrites the README timing table (between the markers) for the README pages timed.
- `timing` (function) [`tools/fbench.py:193`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L193) `def timing(names, runs, readme)`
- `main` (function) [`tools/fbench.py:227`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fbench.py#L227) `def main()`

## tools/ffgeom.py
- `load_rows` (function) [`tools/ffgeom.py:116`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L116) `def load_rows(path)`
- `lum` (function) [`tools/ffgeom.py:169`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L169) `def lum(p)`
- `lum_at` (function) [`tools/ffgeom.py:181`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L181) `def lum_at(x, y)`
- `bit` (function) [`tools/ffgeom.py:206`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L206) `def bit(grid_row, cell, origin)`
- `word` (function) [`tools/ffgeom.py:209`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L209) `def word(grid_row, origin)`
- `decode` (function) [`tools/ffgeom.py:239`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L239) `def decode(path)`
- `probe` (function) [`tools/ffgeom.py:265`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L265) `def probe(page, selector, out_html)`
- `height_probe` (function) [`tools/ffgeom.py:279`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L279) `def height_probe(page, out_html)`
- `height` (function) [`tools/ffgeom.py:292`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L292) `def height(path)` -- Decodes the scrollHeight carried by the #__ffh sentinel: the probe encodes one rect (its height), which decode()...
- `main` (function) [`tools/ffgeom.py:301`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffgeom.py#L301) `def main(argv)`

## tools/ffq.py
- `main` (function) [`tools/ffq.py:22`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffq.py#L22) `def main()`

## tools/ffshot.py
- `main` (function) [`tools/ffshot.py:24`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/ffshot.py#L24) `def main()`

## tools/fftime.py
- `main` (function) [`tools/fftime.py:38`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/fftime.py#L38) `def main()`

## tools/gen_psl.c
- `vec_push` (function) [`tools/gen_psl.c:27`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/gen_psl.c#L27) `static void vec_push(vec *v, const char *s)`
- `cmp_str` (function) [`tools/gen_psl.c:38`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/gen_psl.c#L38) `static int cmp_str(const void *a, const void *b)`
- `sort_unique` (function) [`tools/gen_psl.c:43`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/gen_psl.c#L43) `static void sort_unique(vec *v)` -- v->cap = v->cap ? v->cap * 2 : 1024; v->items = (char **)realloc(v->items, v->cap * sizeof *v->items); if (v->items...
- `ascii_lower` (function) [`tools/gen_psl.c:55`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/gen_psl.c#L55) `static void ascii_lower(char *s)` -- /* Sorts then drops adjacent duplicates in place. static void sort_unique(vec *v) { qsort(v->items, v->len, sizeof...
- `emit` (function) [`tools/gen_psl.c:61`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/gen_psl.c#L61) `static void emit(const char *name, vec *v)`
- `main` (function) [`tools/gen_psl.c:67`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/gen_psl.c#L67) `int main(int argc, char **argv)`

## tools/guitime.py
- `start_display` (function) [`tools/guitime.py:34`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/guitime.py#L34) `def start_display(workdir)` -- Starts Xvfb and a nested weston; returns (env, processes) or None when unavailable.
- `one_run` (function) [`tools/guitime.py:65`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/guitime.py#L65) `def one_run(binary, page, env, hosts_dir, tmp)`
- `main` (function) [`tools/guitime.py:94`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/guitime.py#L94) `def main()`

## tools/mutate.py
- `line_sites` (function) [`tools/mutate.py:41`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/mutate.py#L41) `def line_sites(text)`
- `mutate_line` (function) [`tools/mutate.py:75`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/mutate.py#L75) `def mutate_line(line, op)`
- `find_modules` (function) [`tools/mutate.py:107`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/mutate.py#L107) `def find_modules(root)`
- `run_make` (function) [`tools/mutate.py:116`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/mutate.py#L116) `def run_make(root, target)`
- `run_bin` (function) [`tools/mutate.py:125`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/mutate.py#L125) `def run_bin(path)`
- `main` (function) [`tools/mutate.py:137`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/mutate.py#L137) `def main(argv)`

## tools/pngdiff.c
- `pd_reader_close` (function) [`tools/pngdiff.c:79`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L79) `static void pd_reader_close(pd_reader *r)`
- `pd_reader_open` (function) [`tools/pngdiff.c:88`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L88) `static int pd_reader_open(pd_reader *r, const char *path)` -- Opens `path` and normalises whatever colour type it carries into 8-bit RGB, so * the two passes below can assume...
- `png_set_background` (function) [`tools/pngdiff.c:116`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L116) `png_set_background(r->png, &(png_color_16)` -- Compose against white rather than dropping alpha: a transparent region of a screenshot is what the viewer would see...
- `pd_lum` (function) [`tools/pngdiff.c:141`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L141) `static double pd_lum(const png_byte *p)`
- `pd_background` (function) [`tools/pngdiff.c:147`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L147) `static int pd_background(const char *path, double *out_bg)` -- Pass 1: the modal luminance IS the page background.
- `pd_profile_of` (function) [`tools/pngdiff.c:175`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L175) `static int pd_profile_of(const char *path, pd_profile *out)` -- int b = (int)(pd_lum(&r.row[(size_t)x * 3u]) + 0.5); if (b < 0) b = 0; if (b > 255) b = 255; hist[b]++; } } int best...
- `pd_mae` (function) [`tools/pngdiff.c:227`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L227) `static double pd_mae(const double *a, const double *b, size_t n)`
- `main` (function) [`tools/pngdiff.c:233`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngdiff.c#L233) `int main(int argc, char **argv)`

## tools/pngprof.py
- `load_rows` (function) [`tools/pngprof.py:41`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngprof.py#L41) `def load_rows(path)`
- `lum` (function) [`tools/pngprof.py:95`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngprof.py#L95) `def lum(p)`
- `render_glyph` (function) [`tools/pngprof.py:99`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngprof.py#L99) `def render_glyph(v)`
- `main` (function) [`tools/pngprof.py:109`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/pngprof.py#L109) `def main(argv)`

## tools/prune.py
- `main` (function) [`tools/prune.py:21`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/prune.py#L21) `def main()`

## tools/snapshot.py
- `fetch` (function) [`tools/snapshot.py:18`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot.py#L18) `def fetch(url)`
- `expand_imports` (function) [`tools/snapshot.py:32`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot.py#L32) `def expand_imports(css, base, depth)` -- Replace each @import with the imported text (wrapped in @media when the import carries a media condition), resolved...
- `repl` (function) [`tools/snapshot.py:35`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot.py#L35) `def repl(m)`
- `inline_css` (function) [`tools/snapshot.py:49`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot.py#L49) `def inline_css(html, base)`
- `repl` (function) [`tools/snapshot.py:50`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot.py#L50) `def repl(m)`
- `main` (function) [`tools/snapshot.py:70`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot.py#L70) `def main()`

## tools/snapshot_age.py
- `main` (function) [`tools/snapshot_age.py:16`](https://github.com/grisuno/FreeDom/blob/d2bc267119909323d96b3d6c2432915baad7fa64/tools/snapshot_age.py#L16) `def main()`

