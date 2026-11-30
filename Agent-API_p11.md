# API (page 11 of 15)
Previous: [API_p10.md](Agent-API_p10)

## src/js_trusted.c
Depends on: [`include/js_trusted.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/js_trusted.h), [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/web_storage.h), [`src/js_native_internal.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_native_internal.h)
- `jt_enable_open` (function) [`src/js_trusted.c:49`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L49) `jd_status jt_enable_open(js_context *ctx)`
- `jt_enable_observers` (function) [`src/js_trusted.c:129`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L129) `jd_status jt_enable_observers(js_context *ctx)`
- `jt_geometry_changed` (function) [`src/js_trusted.c:142`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L142) `jd_status jt_geometry_changed(js_context *ctx)`
- `jt_take_opens` (function) [`src/js_trusted.c:157`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L157) `char *jt_take_opens(js_context *ctx)`
- `jt_enable_ws` (function) [`src/js_trusted.c:234`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L234) `jd_status jt_enable_ws(js_context *ctx)`
- `jt_ws_ops_free` (function) [`src/js_trusted.c:245`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L245) `void jt_ws_ops_free(jt_ws_op *ops, size_t n)`
- `hex_nibble` (function) [`src/js_trusted.c:250`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L250) `static int hex_nibble(char c)`
- `ws_payload` (function) [`src/js_trusted.c:257`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L257) `static char *ws_payload(int kind, const char *s, size_t n, size_t *out_len)` -- } void jt_ws_ops_free(jt_ws_op *ops, size_t n) { if (ops == NULL) return; for (size_t i = 0; i < n; ++i) {...
- `jt_take_ws` (function) [`src/js_trusted.c:281`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L281) `size_t jt_take_ws(js_context *ctx, jt_ws_op *ops, size_t cap)`
- `jt_ws_event` (function) [`src/js_trusted.c:332`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L332) `int jt_ws_event(js_context *ctx, int id, int kind, int code, const char *data, size_t len)`
- `jt_enable_frames` (function) [`src/js_trusted.c:428`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L428) `jd_status jt_enable_frames(js_context *ctx, int frame_id)`
- `jt_seed_pair` (function) [`src/js_trusted.c:474`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L474) `static void jt_seed_pair(void *vctx, const char *k, size_t kl, const char *v, size_t vl)`
- `jt_enable_storage` (function) [`src/js_trusted.c:484`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L484) `jd_status jt_enable_storage(js_context *ctx, const char *blob, size_t len)`
- `jt_take_storage` (function) [`src/js_trusted.c:504`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L504) `int jt_take_storage(js_context *ctx, char **out, size_t *len)`
- `explicitly` (function) [`src/js_trusted.c:552`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L552) `* explicitly (no window, no document). Delivery is always a timer task. */
static const char JT_W...`
- `jt_enable_worker` (function) [`src/js_trusted.c:633`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/js_trusted.c#L633) `jd_status jt_enable_worker(js_context *ctx)`

## src/link_nav.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/link_nav.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/url.h)
- `clean_href` (function) [`src/link_nav.c:19`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L19) `static int clean_href(const char *href, char *out, size_t outsz)` -- Removes tab/newline/CR anywhere and trims leading/trailing spaces, in place * into out.
- `ci_prefix` (function) [`src/link_nav.c:38`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L38) `static int ci_prefix(const char *s, const char *prefix)` -- if (o + 1 >= outsz) return -1; out[o++] = (char)c; } out[o] = '\0'; size_t start = 0; while (out[start] == ' ')...
- `classify_block` (function) [`src/link_nav.c:62`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L62) `static ln_block_reason classify_block(const char *ref)` -- Splits the fragment (everything after the first '#') out of ref: copies the fragment id (without '#') into frag...
- `file_dir_len` (function) [`src/link_nav.c:69`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L69) `static size_t file_dir_len(const char *base)` -- const char *f = hash + 1; size_t fl = strlen(f); if (fl + 1 <= fragsz) memcpy(frag, f, fl + 1); hash = '\0'; } /*...
- `last_seg_is_dotdot` (function) [`src/link_nav.c:79`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L79) `static int last_seg_is_dotdot(const char *body, size_t blen)` -- return LN_BLOCK_UNSUPPORTED; } /* Length of base up to and including the last '/'; 0 when base has no '/'. static...
- `append_seg` (function) [`src/link_nav.c:86`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L86) `static int append_seg(char *body, size_t bodysz, size_t *blen,
                      const char *...` -- for (size_t i = 0; base[i] != '\0'; ++i) { if (base[i] == '/') { last = i; found = 1; } } return found ? last + 1...
- `pop_seg` (function) [`src/link_nav.c:98`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L98) `static void pop_seg(char *body, size_t *blen)` -- /* Appends seg to body (with a '/' separator when non-empty).
- `resolve_file` (function) [`src/link_nav.c:149`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L149) `static int resolve_file(const char *base, const char *ref, char *out, size_t outsz)` -- Resolves a local file reference (relative or absolute path) against base into * out.
- `ln_resolve` (function) [`src/link_nav.c:172`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L172) `ln_status ln_resolve(const char *base, const char *href, ln_result *out)`
- `ln_block_reason_text` (function) [`src/link_nav.c:241`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_nav.c#L241) `const char *ln_block_reason_text(ln_block_reason reason)`

## src/link_preview.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/link_nav.h), [`include/link_preview.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/link_preview.h)
- `put_raw` (function) [`src/link_preview.c:17`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_preview.c#L17) `static void put_raw(lp_sink *s, const char *src, size_t n)`
- `put_escaped` (function) [`src/link_preview.c:22`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_preview.c#L22) `static void put_escaped(lp_sink *s, const char *src, size_t n)`
- `host_span` (function) [`src/link_preview.c:37`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_preview.c#L37) `static void host_span(const char *s, size_t n, size_t *off, size_t *len)` -- static const char hex[] = "0123456789ABCDEF"; for (size_t i = 0; i < n; ++i) { unsigned char c = (unsigned...
- `fit` (function) [`src/link_preview.c:64`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_preview.c#L64) `static void fit(const char *s, size_t n, size_t hoff, size_t hlen, lp_preview *out)` -- Copies s[0..n) into out->text, eliding the middle of the path when it does not fit * and keeping scheme + host (+...
- `frag_free_len` (function) [`src/link_preview.c:100`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_preview.c#L100) `static size_t frag_free_len(const char *base)`
- `lp_describe` (function) [`src/link_preview.c:105`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/link_preview.c#L105) `lp_status lp_describe(const char *base, const char *href, lp_preview *out)`

## src/local_store.c
Depends on: [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/local_store.h)
- `cipher_for` (function) [`src/local_store.c:69`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L69) `static const EVP_CIPHER *cipher_for(ls_aead aead)`
- `argon2id_derive` (function) [`src/local_store.c:79`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L79) `static ls_status argon2id_derive(const uint8_t *pass, size_t pass_len,
                          ...`
- `ls_derive_key` (function) [`src/local_store.c:108`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L108) `ls_status ls_derive_key(const uint8_t *passphrase, size_t pass_len,
                        const...`
- `aead_encrypt` (function) [`src/local_store.c:117`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L117) `static ls_status aead_encrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `aead_decrypt` (function) [`src/local_store.c:143`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L143) `static ls_status aead_decrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `seal_core` (function) [`src/local_store.c:171`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L171) `static ls_status seal_core(const uint8_t *key, ls_aead aead, uint8_t kdf_id,
                    ...`
- `decrypt_blob` (function) [`src/local_store.c:208`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L208) `static ls_status decrypt_blob(const uint8_t *key, const uint8_t *blob, size_t blob_len,
         ...`
- `ls_seal` (function) [`src/local_store.c:239`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L239) `ls_status ls_seal(const uint8_t key[LS_KEY_LEN], ls_aead aead,
                  const uint8_t *p...`
- `ls_open` (function) [`src/local_store.c:252`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L252) `ls_status ls_open(const uint8_t key[LS_KEY_LEN],
                  const uint8_t *blob, size_t bl...`
- `ls_seal_passphrase` (function) [`src/local_store.c:263`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L263) `ls_status ls_seal_passphrase(const uint8_t *passphrase, size_t pass_len, ls_aead aead,
          ...`
- `ls_open_passphrase` (function) [`src/local_store.c:284`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L284) `ls_status ls_open_passphrase(const uint8_t *passphrase, size_t pass_len,
                        ...`
- `ls_free` (function) [`src/local_store.c:304`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/local_store.c#L304) `void ls_free(uint8_t *buf, size_t len)`

## src/mask_cache.c
Depends on: [`include/mask_cache.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/mask_cache.h)
- `key_eq` (function) [`src/mask_cache.c:22`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L22) `static int key_eq(const mkc_key *a, const mkc_key *b)` -- mkc_key        key; unsigned char *buf; size_t         bytes; int            stride; uint64_t       tick; }...
- `drop` (function) [`src/mask_cache.c:28`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L28) `static void drop(mkc_cache *c, mkc_entry *e)`
- `find` (function) [`src/mask_cache.c:36`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L36) `static mkc_entry *find(mkc_cache *c, const mkc_key *k)`
- `oldest` (function) [`src/mask_cache.c:42`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L42) `static mkc_entry *oldest(mkc_cache *c)`
- `mkc_new` (function) [`src/mask_cache.c:49`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L49) `mkc_cache *mkc_new(size_t byte_budget, size_t max_entries)`
- `mkc_clear` (function) [`src/mask_cache.c:60`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L60) `void mkc_clear(mkc_cache *c)`
- `mkc_free` (function) [`src/mask_cache.c:65`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L65) `void mkc_free(mkc_cache *c)`
- `mkc_get` (function) [`src/mask_cache.c:72`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L72) `const unsigned char *mkc_get(mkc_cache *c, const mkc_key *k, int *stride)`
- `mkc_put` (function) [`src/mask_cache.c:81`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L81) `unsigned char *mkc_put(mkc_cache *c, const mkc_key *k, int stride)`
- `mkc_bytes` (function) [`src/mask_cache.c:111`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L111) `size_t mkc_bytes(const mkc_cache *c)`
- `mkc_count` (function) [`src/mask_cache.c:113`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/mask_cache.c#L113) `size_t mkc_count(const mkc_cache *c)`

## src/media_decoder.c
Depends on: [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/media_decoder.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/util.h)
- `open` (function) [`src/media_decoder.c:18`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L18) `*
 * Sandbox: the decoder needs open() for shared libraries (.so loading) and
 * brk/mmap for FFm...`
- `decoder_close` (function) [`src/media_decoder.c:78`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L78) `static void decoder_close(decoder_ctx *dc)` -- AVFrame         *frame;  /* decoded frame (YUV) AVFrame         *rgb;    /* converted frame (ARGB) AVFrame...
- `decoder_init` (function) [`src/media_decoder.c:96`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L96) `static int decoder_init(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Initialises the decoder from the first TS segment bytes.
- `frame_pts_us` (function) [`src/media_decoder.c:215`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L215) `static int64_t frame_pts_us(const AVFrame *f, AVRational tb, int64_t fallback)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `av_rescale_q` (function) [`src/media_decoder.c:217`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L217) `return av_rescale_q(f->pts, tb, (AVRational)`
- `send_video_frame` (function) [`src/media_decoder.c:222`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L222) `static void send_video_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->frame (YUV) to BGRA and sends it as MD_FRAME with * the given PTS in microseconds.
- `send_audio_frame` (function) [`src/media_decoder.c:242`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L242) `static void send_audio_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->audio_frame to interleaved S16LE PCM and sends it as MD_AUDIO_FRAME with the given PTS in...
- `decode_segment` (function) [`src/media_decoder.c:276`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L276) `static int decode_segment(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Decodes one segment of TS data and sends frames.
- `dropped` (function) [`src/media_decoder.c:369`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L369) `* the codec in permanent EOF state: every segment after the first decoded * one was silently dropped ("plays a...`
- `media_decoder_run` (function) [`src/media_decoder.c:379`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L379) `void media_decoder_run(int out_fd, int cmd_fd)`
- `media_decoder_spawn` (function) [`src/media_decoder.c:449`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L449) `int media_decoder_spawn(pid_t *pid, int *out_fd, int *cmd_fd)`
- `fd` (function) [`src/media_decoder.c:469`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/media_decoder.c#L469) `* prevent the Wayland display fd (inherited from the parent) from * surviving the exec. An inherited Wayland fd...`

## src/nav_token.c
Depends on: [`include/nav_token.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/nav_token.h)
- `nt_new` (function) [`src/nav_token.c:16`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L16) `nt_token *nt_new(void)`
- `nt_ref` (function) [`src/nav_token.c:26`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L26) `nt_token *nt_ref(nt_token *t)`
- `nt_unref` (function) [`src/nav_token.c:31`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L31) `void nt_unref(nt_token **tp)`
- `nt_cancel` (function) [`src/nav_token.c:38`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L38) `void nt_cancel(nt_token *t)`
- `nt_cancelled` (function) [`src/nav_token.c:42`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L42) `int nt_cancelled(const nt_token *t)`
- `nt_set_foreground` (function) [`src/nav_token.c:47`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L47) `void nt_set_foreground(nt_token *t, int on)`
- `nt_foreground` (function) [`src/nav_token.c:51`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L51) `int nt_foreground(const nt_token *t)`
- `nt_id` (function) [`src/nav_token.c:56`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L56) `uint64_t nt_id(const nt_token *t)`
- `nt_route` (function) [`src/nav_token.c:58`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/nav_token.c#L58) `nt_route_kind nt_route(const nt_token *job, const nt_token *active, nt_token *const *parked,
    ...`

## src/net_guard.c
Depends on: [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/net_guard.h)
- `ng_v4_is_private` (function) [`src/net_guard.c:12`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L12) `static int ng_v4_is_private(const unsigned char o[NG_V4_LEN])`
- `ng_seg` (function) [`src/net_guard.c:29`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L29) `static unsigned ng_seg(const unsigned char a[NG_V6_LEN], int i)`
- `ng_v6_is_private` (function) [`src/net_guard.c:33`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L33) `static int ng_v6_is_private(const unsigned char a[NG_V6_LEN])`
- `decides` (function) [`src/net_guard.c:40`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L40) `* IPv4 decides (:: and ::1 embed 0.0.0.0 and 0.0.0.1, both in 0/8). */ if (head_zero && (s[5] == 0 || s[5] ==...`
- `ng_addr_is_private` (function) [`src/net_guard.c:63`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L63) `int ng_addr_is_private(int family, const unsigned char *addr, size_t len)`
- `ng_parse` (function) [`src/net_guard.c:71`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L71) `static int ng_parse(const char *text, int *family, unsigned char out[NG_V6_LEN])` -- if (s[0] == 0x2001 && s[1] == 0x0db8) return 1;              /* documentation if (s[0] == 0x3fff && (s[1] & 0xf000)...
- `ng_text_is_private` (function) [`src/net_guard.c:84`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L84) `int ng_text_is_private(const char *ip_text)`
- `ng_host_is_ip` (function) [`src/net_guard.c:91`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L91) `int ng_host_is_ip(const char *host)`
- `ng_ci_eq` (function) [`src/net_guard.c:97`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L97) `static int ng_ci_eq(const char *a, const char *b, size_t n)`
- `ng_host_is_local` (function) [`src/net_guard.c:107`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L107) `int ng_host_is_local(const char *host)`
- `ng_decide` (function) [`src/net_guard.c:121`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_guard.c#L121) `ng_verdict ng_decide(const ng_request *r, int peer_private)`

## src/net_realm.c
Depends on: [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/net_realm.h)
- `lower` (function) [`src/net_realm.c:17`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L17) `static char lower(char c)`
- `ends_with_realm` (function) [`src/net_realm.c:23`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L23) `static int ends_with_realm(const char *host, size_t n, const char *suffix)` -- True if the lowercased host (length n) ends with ".suffix" AND has at least one * non-empty label before the dot....
- `nr_classify_host` (function) [`src/net_realm.c:34`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L34) `nr_realm nr_classify_host(const char *host)`
- `host_of` (function) [`src/net_realm.c:52`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L52) `static int host_of(const char *url, char *out, size_t out_size)` -- Extracts the host of scheme://host[:port][/...] into out (lowercased not required * here; nr_classify_host lowercases).
- `nr_classify_url` (function) [`src/net_realm.c:68`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L68) `nr_realm nr_classify_url(const char *url)`
- `nr_route_for` (function) [`src/net_realm.c:74`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L74) `nr_route nr_route_for(const char *url, nr_config cfg)`
- `nr_realm_allows_http` (function) [`src/net_realm.c:88`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L88) `int nr_realm_allows_http(nr_realm r)`
- `nr_realm_name` (function) [`src/net_realm.c:94`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L94) `const char *nr_realm_name(nr_realm r)`
- `nr_route_name` (function) [`src/net_realm.c:103`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/net_realm.c#L103) `const char *nr_route_name(nr_route r)`

## src/os_sandbox.c
Depends on: [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/include/os_sandbox.h)
- `os_policy_allows` (function) [`src/os_sandbox.c:52`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L52) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:59`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L59) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:65`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L65) `int os_prot_allowed(long syscall_nr, unsigned long prot)` -- W^X mirror: mmap/mprotect keep their membership but lose any request that asks * for executable memory.
- `os_no_dump` (function) [`src/os_sandbox.c:75`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L75) `os_status os_no_dump(void)` -- Anti-dump defense in depth: undumpable + no core file, so neither a crash nor a foreign ptrace can exfiltrate worker...
- `excluded` (function) [`src/os_sandbox.c:89`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L89) `* intentionally excluded (they need /proc remounting and a post-unshare fork). */
int os_namespac...`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:94`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L94) `os_status os_isolate_namespaces(void)`
- `os_policy_allows` (function) [`src/os_sandbox.c:106`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L106) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:107`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L107) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:108`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L108) `int os_prot_allowed(long syscall_nr, unsigned long prot)`
- `os_no_dump` (function) [`src/os_sandbox.c:111`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L111) `os_status os_no_dump(void)`
- `os_harden` (function) [`src/os_sandbox.c:113`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L113) `os_status os_harden(os_violation action)`
- `os_namespace_flags` (function) [`src/os_sandbox.c:115`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L115) `int os_namespace_flags(void)`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:116`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L116) `os_status os_isolate_namespaces(void)`
- `os_harden` (function) [`src/os_sandbox.c:145`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L145) `os_status os_harden(os_violation action)`
- `number` (function) [`src/os_sandbox.c:157`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L157) `* number (x32/i386 on x86_64, AArch32 on aarch64). */ prog[n++] = (struct sock_filter)BPF_STMT(BPF_LD | BPF_W |...`
- `headroom` (function) [`src/os_sandbox.c:203`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L203) `* wide headroom (room for ~125 allowed syscalls). */ prog[at_mmap].jt = (unsigned char)(prot_check - (at_mmap + 1));`
- `ll_create_ruleset` (function) [`src/os_sandbox.c:239`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L239) `static long ll_create_ruleset(const struct landlock_ruleset_attr *attr,
                         ...`
- `ll_add_rule` (function) [`src/os_sandbox.c:244`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L244) `static long ll_add_rule(int fd, enum landlock_rule_type type,
                        const void ...`
- `ll_restrict_self` (function) [`src/os_sandbox.c:249`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L249) `static long ll_restrict_self(int fd, uint32_t flags)`
- `ll_handled` (function) [`src/os_sandbox.c:265`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L265) `static uint64_t ll_handled(int abi)` -- The set of FS rights the ruleset handles, masked to what this ABI supports so * landlock_create_ruleset does not...
- `ll_read_access` (function) [`src/os_sandbox.c:279`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L279) `static uint64_t ll_read_access(uint64_t handled)`
- `os_landlock_abi` (function) [`src/os_sandbox.c:285`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L285) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:291`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L291) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`
- `fields` (function) [`src/os_sandbox.c:303`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L303) `* long as the unknown trailing fields (net/scoped) are zero, which they are. */ int rfd =...`
- `os_landlock_abi` (function) [`src/os_sandbox.c:331`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L331) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:332`](https://github.com/grisuno/FreeDom/blob/4f132633d92971ff049a9ce6c9585eef5e9379a0/src/os_sandbox.c#L332) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`


Next: [API_p12.md](Agent-API_p12)
