# API (page 17 of 22)
Previous: [API_p16.md](Agent-API_p16)

## src/link_sheets.c
Depends on: [`include/link_sheets.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/link_sheets.h)
- `lower` (function) [`src/link_sheets.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L17) `static char lower(char c)`
- `is_space` (function) [`src/link_sheets.c:19`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L19) `static int is_space(char c)`
- `has_token` (function) [`src/link_sheets.c:24`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L24) `static int has_token(const char *list, const char *want)` -- struct lks_set { lks_entry e[LKS_MAX]; size_t    n; uint32_t  next_id; }; static char lower(char c) { return (c >=...
- `lks_classify` (function) [`src/link_sheets.c:36`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L36) `lks_kind lks_classify(const char *rel, const char *href, const char *as)`
- `entry_clear` (function) [`src/link_sheets.c:46`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L46) `static void entry_clear(lks_entry *e)`
- `lks_new` (function) [`src/link_sheets.c:53`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L53) `lks_set *lks_new(void)`
- `lks_free` (function) [`src/link_sheets.c:59`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L59) `void lks_free(lks_set *s)`
- `same_text` (function) [`src/link_sheets.c:65`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L65) `static int same_text(const char *a, const char *b)`
- `lks_applies` (function) [`src/link_sheets.c:69`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L69) `int lks_applies(const lks_entry *e)`
- `find_entry` (function) [`src/link_sheets.c:73`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L73) `static size_t find_entry(const lks_set *s, const lks_item *it, const unsigned char *used, size_t ...`
- `composition_differs` (function) [`src/link_sheets.c:83`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L83) `static int composition_differs(const lks_entry *a, size_t na, const lks_entry *b, size_t nb)` -- int lks_applies(const lks_entry *e) { return e != NULL && e->kind == LKS_SHEET && e->state == LKS_READY &&...
- `lks_sync` (function) [`src/link_sheets.c:95`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L95) `int lks_sync(lks_set *s, const lks_item *items, size_t n)`
- `lks_count` (function) [`src/link_sheets.c:143`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L143) `size_t lks_count(const lks_set *s)`
- `lks_at` (function) [`src/link_sheets.c:145`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L145) `const lks_entry *lks_at(const lks_set *s, size_t i)`
- `lks_take_new` (function) [`src/link_sheets.c:149`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L149) `const lks_entry *lks_take_new(lks_set *s)`
- `lks_deliver` (function) [`src/link_sheets.c:158`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/link_sheets.c#L158) `int lks_deliver(lks_set *s, uint32_t id, const char *text, size_t len)`

## src/local_store.c
Depends on: [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/local_store.h)
- `cipher_for` (function) [`src/local_store.c:69`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L69) `static const EVP_CIPHER *cipher_for(ls_aead aead)`
- `argon2id_derive` (function) [`src/local_store.c:79`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L79) `static ls_status argon2id_derive(const uint8_t *pass, size_t pass_len,
                          ...`
- `ls_derive_key` (function) [`src/local_store.c:108`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L108) `ls_status ls_derive_key(const uint8_t *passphrase, size_t pass_len,
                        const...`
- `aead_encrypt` (function) [`src/local_store.c:117`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L117) `static ls_status aead_encrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `aead_decrypt` (function) [`src/local_store.c:143`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L143) `static ls_status aead_decrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `seal_core` (function) [`src/local_store.c:171`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L171) `static ls_status seal_core(const uint8_t *key, ls_aead aead, uint8_t kdf_id,
                    ...`
- `decrypt_blob` (function) [`src/local_store.c:208`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L208) `static ls_status decrypt_blob(const uint8_t *key, const uint8_t *blob, size_t blob_len,
         ...`
- `ls_seal` (function) [`src/local_store.c:239`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L239) `ls_status ls_seal(const uint8_t key[LS_KEY_LEN], ls_aead aead,
                  const uint8_t *p...`
- `ls_open` (function) [`src/local_store.c:252`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L252) `ls_status ls_open(const uint8_t key[LS_KEY_LEN],
                  const uint8_t *blob, size_t bl...`
- `ls_seal_passphrase` (function) [`src/local_store.c:263`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L263) `ls_status ls_seal_passphrase(const uint8_t *passphrase, size_t pass_len, ls_aead aead,
          ...`
- `ls_open_passphrase` (function) [`src/local_store.c:284`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L284) `ls_status ls_open_passphrase(const uint8_t *passphrase, size_t pass_len,
                        ...`
- `ls_free` (function) [`src/local_store.c:304`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/local_store.c#L304) `void ls_free(uint8_t *buf, size_t len)`

## src/mask_cache.c
Depends on: [`include/mask_cache.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/mask_cache.h)
- `key_eq` (function) [`src/mask_cache.c:22`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L22) `static int key_eq(const mkc_key *a, const mkc_key *b)` -- mkc_key        key; unsigned char *buf; size_t         bytes; int            stride; uint64_t       tick; }...
- `drop` (function) [`src/mask_cache.c:28`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L28) `static void drop(mkc_cache *c, mkc_entry *e)`
- `find` (function) [`src/mask_cache.c:36`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L36) `static mkc_entry *find(mkc_cache *c, const mkc_key *k)`
- `oldest` (function) [`src/mask_cache.c:42`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L42) `static mkc_entry *oldest(mkc_cache *c)`
- `mkc_new` (function) [`src/mask_cache.c:49`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L49) `mkc_cache *mkc_new(size_t byte_budget, size_t max_entries)`
- `mkc_clear` (function) [`src/mask_cache.c:60`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L60) `void mkc_clear(mkc_cache *c)`
- `mkc_free` (function) [`src/mask_cache.c:65`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L65) `void mkc_free(mkc_cache *c)`
- `mkc_get` (function) [`src/mask_cache.c:72`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L72) `const unsigned char *mkc_get(mkc_cache *c, const mkc_key *k, int *stride)`
- `mkc_put` (function) [`src/mask_cache.c:81`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L81) `unsigned char *mkc_put(mkc_cache *c, const mkc_key *k, int stride)`
- `mkc_bytes` (function) [`src/mask_cache.c:111`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L111) `size_t mkc_bytes(const mkc_cache *c)`
- `mkc_count` (function) [`src/mask_cache.c:113`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mask_cache.c#L113) `size_t mkc_count(const mkc_cache *c)`

## src/media_convert.c
Depends on: [`include/media_convert.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_convert.h)
- `dim_ok` (function) [`src/media_convert.c:15`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L15) `static int dim_ok(int v)`
- `row_stride` (function) [`src/media_convert.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L17) `static size_t row_stride(int w)`
- `mcv_video_bytes` (function) [`src/media_convert.c:21`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L21) `size_t mcv_video_bytes(int w, int h)`
- `mcv_video` (function) [`src/media_convert.c:26`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L26) `int mcv_video(struct SwsContext **sws, const AVFrame *f, uint8_t *dst, int w, int h)`
- `mcv_pcm_bytes` (function) [`src/media_convert.c:43`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L43) `size_t mcv_pcm_bytes(int samples, int channels)`
- `to_s16` (function) [`src/media_convert.c:48`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L48) `static int16_t to_s16(float v)`
- `mcv_audio` (function) [`src/media_convert.c:55`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_convert.c#L55) `void mcv_audio(const AVFrame *f, uint8_t *dst, int channels)`

## src/media_decoder.c
Depends on: [`include/media_convert.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_convert.h), [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_decoder.h), [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/os_sandbox.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/util.h)
- `send_error` (function) [`src/media_decoder.c:46`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L46) `static void send_error(int fd, const char *msg)` -- #include <signal.h> #include <stdint.h> #include <stdio.h> #include <stdlib.h> #include <string.h> #include...
- `mem_read` (function) [`src/media_decoder.c:58`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L58) `static int mem_read(void *o, uint8_t *buf, int n)`
- `mem_seek` (function) [`src/media_decoder.c:68`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L68) `static int64_t mem_seek(void *o, int64_t off, int whence)`
- `mem_pb_free` (function) [`src/media_decoder.c:81`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L81) `static void mem_pb_free(AVIOContext *pb)` -- Frees what mem_open attached to a context (the copy and the AVIO); the context itself is the * caller's (avformat...
- `mem_close` (function) [`src/media_decoder.c:89`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L89) `static void mem_close(AVFormatContext **f)`
- `mem_open` (function) [`src/media_decoder.c:97`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L97) `static AVFormatContext *mem_open(const uint8_t *data, size_t len)` -- mem_src *m = (mem_src *)pb->opaque; if (m != NULL) { free(m->d); free(m); } av_freep(&pb->buffer)...
- `decoder_close` (function) [`src/media_decoder.c:150`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L150) `static void decoder_close(decoder_ctx *dc)` -- AVFrame         *audio_frame; /* decoded audio frame struct SwsContext *sws;  /* colour converter AVPacket...
- `video_init` (function) [`src/media_decoder.c:166`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L166) `static int video_init(decoder_ctx *dc)` -- free(dc->rgb); av_frame_free(&dc->frame); av_frame_free(&dc->audio_frame)...
- `decoder_init` (function) [`src/media_decoder.c:189`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L189) `static int decoder_init(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Initialises the decoder from the first TS segment bytes.
- `frame_pts_us` (function) [`src/media_decoder.c:250`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L250) `static int64_t frame_pts_us(const AVFrame *f, AVRational tb, int64_t fallback)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `av_rescale_q` (function) [`src/media_decoder.c:252`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L252) `return av_rescale_q(f->pts, tb, (AVRational)`
- `shifted` (function) [`src/media_decoder.c:256`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L256) `static int64_t shifted(int64_t pts_us, int64_t by_us)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `send_video_frame` (function) [`src/media_decoder.c:262`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L262) `static void send_video_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->frame (YUV) to BGRA and sends it as MD_FRAME with * the given PTS in microseconds.
- `send_audio_frame` (function) [`src/media_decoder.c:280`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L280) `static void send_audio_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->audio_frame to interleaved S16LE PCM and sends it as MD_AUDIO_FRAME with the given PTS in...
- `decode_segment` (function) [`src/media_decoder.c:303`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L303) `static int decode_segment(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Decodes one segment of TS data and sends frames.
- `dropped` (function) [`src/media_decoder.c:388`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L388) `* the codec in permanent EOF state: every segment after the first decoded * one was silently dropped ("plays a...`
- `drain` (function) [`src/media_decoder.c:397`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L397) `static void drain(decoder_ctx *dc)` -- v2: NO per-segment codec drain. v1 sent a NULL packet here, which put the codec in permanent EOF state: every...
- `restart` (function) [`src/media_decoder.c:417`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L417) `static void restart(decoder_ctx *dc)` -- dc->pts_offset_us = pts + 40000; av_frame_unref(dc->frame); } } if (dc->audio_codec_ctx != NULL) {...
- `decoder_confine` (function) [`src/media_decoder.c:434`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L434) `static int decoder_confine(void)`
- `media_decoder_run` (function) [`src/media_decoder.c:446`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L446) `void media_decoder_run(int out_fd, int cmd_fd)`
- `media_decoder_spawn` (function) [`src/media_decoder.c:511`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L511) `int media_decoder_spawn(pid_t *pid, int *out_fd, int *cmd_fd)`
- `fd` (function) [`src/media_decoder.c:531`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_decoder.c#L531) `* prevent the Wayland display fd (inherited from the parent) from * surviving the exec. An inherited Wayland fd...`

## src/media_frames.c
Depends on: [`include/media_frames.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_frames.h)
- `mf_init` (function) [`src/media_frames.c:10`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L10) `void mf_init(mf_set *s)`
- `mf_free` (function) [`src/media_frames.c:14`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L14) `void mf_free(mf_set *s)`
- `frame_bytes` (function) [`src/media_frames.c:20`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L20) `static size_t frame_bytes(uint32_t w, uint32_t h)`
- `mf_admit` (function) [`src/media_frames.c:22`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L22) `int mf_admit(const mf_set *s, int64_t pts_us, uint32_t w, uint32_t h)`
- `mf_push` (function) [`src/media_frames.c:32`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L32) `int mf_push(mf_set *s, int64_t pts_us, uint32_t w, uint32_t h, uint8_t *argb)`
- `mf_at` (function) [`src/media_frames.c:40`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L40) `int mf_at(const mf_set *s, int64_t t_us)`
- `mf_write` (function) [`src/media_frames.c:48`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L48) `int mf_write(mf_io_fn wr, void *ctx, const mf_set *s)`
- `mf_read` (function) [`src/media_frames.c:63`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames.c#L63) `int mf_read(mf_io_fn rd, void *ctx, mf_set *out)`

## src/media_frames_run.c
Depends on: [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_decoder.h), [`include/media_frames.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_frames.h)
- `now_ms` (function) [`src/media_frames_run.c:20`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames_run.c#L20) `static int64_t now_ms(void)`
- `rd_until` (function) [`src/media_frames_run.c:27`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames_run.c#L27) `static int rd_until(int fd, void *dst, size_t n, int64_t deadline)` -- #include <string.h> #include <sys/wait.h> #include <time.h> #include <unistd.h> #include "media_decoder.h" static...
- `wr_all` (function) [`src/media_frames_run.c:48`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames_run.c#L48) `static int wr_all(int fd, const void *src, size_t n)`
- `collect` (function) [`src/media_frames_run.c:60`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames_run.c#L60) `static void collect(int fd, mf_set *out, int64_t deadline)` -- } static int wr_all(int fd, const void *src, size_t n) { const uint8_t *p = (const uint8_t *)src; while (n > 0) {...
- `mf_decode_media` (function) [`src/media_frames_run.c:93`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_frames_run.c#L93) `int mf_decode_media(const uint8_t *bytes, size_t len, mf_set *out)`

## src/media_probe.c
Depends on: [`include/media_probe.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_probe.h)
- `be32` (function) [`src/media_probe.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L9) `static uint32_t be32(const uint8_t *p)`
- `be64` (function) [`src/media_probe.c:12`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L12) `static uint64_t be64(const uint8_t *p)`
- `set_duration` (function) [`src/media_probe.c:16`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L16) `static void set_duration(mpr_info *o, double d)`
- `set_dims` (function) [`src/media_probe.c:19`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L19) `static void set_dims(mpr_info *o, uint32_t w, uint32_t h)`
- `mp4_walk` (function) [`src/media_probe.c:28`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L28) `static void mp4_walk(walk *wk, const uint8_t *p, size_t n, int depth, uint32_t *tw, uint32_t *th,...` -- typedef struct walk { int boxes; mpr_info *out; int have_meta; } walk; static void set_duration(mpr_info *o, double...
- `is_mp4` (function) [`src/media_probe.c:77`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L77) `static int is_mp4(const uint8_t *d, size_t n)`
- `vint` (function) [`src/media_probe.c:87`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L87) `static size_t vint(const uint8_t *p, size_t n, uint64_t *v, int keep_marker, int *unknown)` -- off += (size_t)size; } } static int is_mp4(const uint8_t *d, size_t n) { if (n < 8) return 0; const uint8_t *t = d +...
- `ebml_uint` (function) [`src/media_probe.c:101`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L101) `static uint64_t ebml_uint(const uint8_t *p, size_t n)`
- `ebml_float` (function) [`src/media_probe.c:107`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L107) `static double ebml_float(const uint8_t *p, size_t n)`
- `mkv_walk` (function) [`src/media_probe.c:115`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L115) `static void mkv_walk(walk *wk, mkv *m, const uint8_t *p, size_t n, int depth,
                   ...`
- `mpr_probe` (function) [`src/media_probe.c:161`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/media_probe.c#L161) `mpr_status mpr_probe(const uint8_t *data, size_t len, mpr_info *out)`

## src/mse_player.c
Depends on: [`include/audio_sink.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/audio_sink.h), [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/media_decoder.h), [`include/mse_player.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/mse_player.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/util.h)
- `now_ns` (function) [`src/mse_player.c:75`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L75) `static uint64_t now_ns(void)`
- `raw_pos` (function) [`src/mse_player.c:83`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L83) `static int64_t raw_pos(const player *p, uint64_t t)`
- `set_pos` (function) [`src/mse_player.c:90`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L90) `static void set_pos(player *p, int64_t us, uint64_t t)`
- `run` (function) [`src/mse_player.c:92`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L92) `static void run(player *p, int on, uint64_t t)`
- `data_end` (function) [`src/mse_player.c:101`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L101) `static int64_t data_end(const player *p, int64_t pos)` -- Where playback from pos must stop for lack of data: the nearest end of a buffered range.
- `tracks_ready` (function) [`src/mse_player.c:122`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L122) `static int tracks_ready(const player *p)`
- `pic_free` (function) [`src/mse_player.c:128`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L128) `static void pic_free(pic *c)`
- `show` (function) [`src/mse_player.c:130`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L130) `static void show(player *p, track *k)`
- `step` (function) [`src/mse_player.c:140`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L140) `static void step(player *p, uint64_t t)` -- } static void pic_free(pic *c) { free(c->argb); memset(c, 0, sizeof *c); } static void show(player *p, track *k) {...
- `wait_ms` (function) [`src/mse_player.c:171`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L171) `static void wait_ms(msp_hub *h, int ms)`
- `put` (function) [`src/mse_player.c:179`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L179) `static int put(int fd, uint8_t cmd, const void *p, size_t n)`
- `feeder_main` (function) [`src/mse_player.c:183`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L183) `static void *feeder_main(void *arg)`
- `scale_pcm` (function) [`src/mse_player.c:237`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L237) `static void scale_pcm(uint8_t *b, size_t len, int volume)`
- `play_pcm` (function) [`src/mse_player.c:248`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L248) `static void play_pcm(track *k, int64_t pts, uint8_t *b, size_t len, int rate, int ch)` -- return NULL; } static void scale_pcm(uint8_t *b, size_t len, int volume) { if (volume == MW_RATE_ONE) return; for...
- `queue_pic` (function) [`src/mse_player.c:280`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L280) `static void queue_pic(track *k, pic c)` -- continue; } if (p->running) wait_ms(h, (int)((ahead - AUDIO_LEAD_US) / 1000) + 1); else pthread_cond_wait(&h->cv...
- `read_msg` (function) [`src/mse_player.c:299`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L299) `static int read_msg(track *k)` -- pthread_mutex_unlock(&h->mu); free(c.argb); return; } k->q[k->nq++] = c; k->last_us = c.pts; k->ready = 1...
- `queue_pic` (function) [`src/mse_player.c:312`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L312) `queue_pic(k, (pic)`
- `reader_main` (function) [`src/mse_player.c:338`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L338) `static void *reader_main(void *arg)`
- `track_down` (function) [`src/mse_player.c:350`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L350) `static void track_down(track *k)`
- `track_up` (function) [`src/mse_player.c:372`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L372) `static void track_up(track *k, int64_t from_us)`
- `seek` (function) [`src/mse_player.c:396`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L396) `static void seek(player *p, int64_t us)`
- `player_close` (function) [`src/mse_player.c:406`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L406) `static void player_close(player *p)`
- `player_open` (function) [`src/mse_player.c:421`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L421) `static void player_open(player *p, int node)`
- `store` (function) [`src/mse_player.c:428`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L428) `static int store(player *p, track *k, const mw_req *q)`
- `serve` (function) [`src/mse_player.c:436`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L436) `static void serve(msp_hub *h, const mw_req *q, mw_rep *rep)` -- player_close(p); p->used = 1; p->node = node; p->rate = p->volume = MW_RATE_ONE; } static int store(player *p, track...
- `msp_request` (function) [`src/mse_player.c:487`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L487) `void msp_request(msp_hub *h, const mw_req *q, mw_rep *rep)`
- `msp_advance` (function) [`src/mse_player.c:499`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L499) `int msp_advance(msp_hub *h)`
- `msp_next_ms` (function) [`src/mse_player.c:515`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L515) `int msp_next_ms(msp_hub *h)`
- `msp_lock_frame` (function) [`src/mse_player.c:539`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L539) `const uint8_t *msp_lock_frame(msp_hub *h, int node, int *w, int *h_px)`
- `msp_video_size` (function) [`src/mse_player.c:553`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L553) `int msp_video_size(msp_hub *h, int node, int *w, int *h_px)`
- `msp_size_serial` (function) [`src/mse_player.c:559`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L559) `unsigned msp_size_serial(msp_hub *h)`
- `msp_unlock_frame` (function) [`src/mse_player.c:567`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L567) `void msp_unlock_frame(msp_hub *h)`
- `msp_new` (function) [`src/mse_player.c:569`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L569) `msp_hub *msp_new(int audio)`
- `msp_ref` (function) [`src/mse_player.c:584`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L584) `msp_hub *msp_ref(msp_hub *h)`
- `stop_locked` (function) [`src/mse_player.c:593`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L593) `static void stop_locked(msp_hub *h)` -- h->refs = 1; for (int i = 0; i < MW_MAX_PLAYERS; ++i) h->p[i].hub = h; return h; } msp_hub *msp_ref(msp_hub *h) { if...
- `msp_stop` (function) [`src/mse_player.c:599`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L599) `void msp_stop(msp_hub *h)`
- `msp_unref` (function) [`src/mse_player.c:606`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_player.c#L606) `void msp_unref(msp_hub *h)`

## src/mse_store.c
Depends on: [`include/mse_store.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/mse_store.h)
- `mst_open` (function) [`src/mse_store.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L9) `void mst_open(mst_store *s, size_t max_bytes)`
- `mst_close` (function) [`src/mse_store.c:15`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L15) `void mst_close(mst_store *s)`
- `copy` (function) [`src/mse_store.c:23`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L23) `static uint8_t *copy(const uint8_t *d, size_t len)`
- `free_init_slot` (function) [`src/mse_store.c:30`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L30) `static long free_init_slot(const mst_store *s)` -- if (s == NULL) return; for (uint32_t i = 0; i < s->ninit; ++i) free(s->init[i].d); for (size_t i = 0; i < s->n; ++i)...
- `mst_set_init` (function) [`src/mse_store.c:40`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L40) `mst_status mst_set_init(mst_store *s, const uint8_t *d, size_t len)`
- `drop` (function) [`src/mse_store.c:55`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L55) `static void drop(mst_store *s, size_t from, size_t to)`
- `lower` (function) [`src/mse_store.c:63`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L63) `static size_t lower(const mst_store *s, int64_t t)` -- else s->ninit++; s->init[at] = (mst_init){ c, len }; s->cur_init = (uint32_t)at; return MST_OK; } static void...
- `mst_add` (function) [`src/mse_store.c:72`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L72) `mst_status mst_add(mst_store *s, int64_t start_us, int64_t end_us, int64_t offset_us,
           ...`
- `mst_remove` (function) [`src/mse_store.c:98`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L98) `void mst_remove(mst_store *s, int64_t a_us, int64_t b_us)`
- `mst_find` (function) [`src/mse_store.c:105`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L105) `long mst_find(const mst_store *s, int64_t t_us)`
- `mst_ranges` (function) [`src/mse_store.c:114`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_store.c#L114) `size_t mst_ranges(const mst_store *s, mst_range *out, size_t max)`

## src/mse_wire.c
Depends on: [`include/mse_wire.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/mse_wire.h)
- `time_ok` (function) [`src/mse_wire.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L9) `static int time_ok(int64_t t)`
- `mw_req_ok` (function) [`src/mse_wire.c:11`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L11) `int mw_req_ok(const mw_req *q)`
- `head` (function) [`src/mse_wire.c:31`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L31) `static int head(mw_io io, void *ctx, mw_req *q)`
- `mw_write_req` (function) [`src/mse_wire.c:36`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L36) `int mw_write_req(mw_io w, void *ctx, const mw_req *q)`
- `mw_read_req` (function) [`src/mse_wire.c:43`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L43) `int mw_read_req(mw_io r, void *ctx, mw_req *q)`
- `rep_ok` (function) [`src/mse_wire.c:55`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L55) `static int rep_ok(const mw_rep *p)`
- `rep_head` (function) [`src/mse_wire.c:61`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L61) `static int rep_head(mw_io io, void *ctx, mw_rep *p)`
- `mw_write_rep` (function) [`src/mse_wire.c:66`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L66) `int mw_write_rep(mw_io w, void *ctx, const mw_rep *p)`
- `mw_read_rep` (function) [`src/mse_wire.c:73`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/mse_wire.c#L73) `int mw_read_rep(mw_io r, void *ctx, mw_rep *p)`

## src/msg_port.c
Depends on: [`include/msg_port.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/msg_port.h)
- `mp_init` (function) [`src/msg_port.c:9`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L9) `void mp_init(mp_table *t)`
- `find` (function) [`src/msg_port.c:13`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L13) `static mp_chan *find(mp_table *t, uint64_t gid)`
- `ok_ref` (function) [`src/msg_port.c:19`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L19) `static int ok_ref(uint64_t gid, int side)`
- `mp_transfer` (function) [`src/msg_port.c:23`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L23) `int mp_transfer(mp_table *t, uint32_t from, uint32_t to, uint64_t gid, int side)`
- `mp_route` (function) [`src/msg_port.c:39`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L39) `int mp_route(const mp_table *t, uint32_t from, uint64_t gid, int side, uint32_t *dest)`
- `mp_close` (function) [`src/msg_port.c:47`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L47) `void mp_close(mp_table *t, uint32_t from, uint64_t gid, int side)`
- `mp_gone` (function) [`src/msg_port.c:53`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L53) `void mp_gone(mp_table *t, uint32_t uid)`
- `mp_parse` (function) [`src/msg_port.c:60`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/msg_port.c#L60) `int mp_parse(const char *s, size_t n, mp_ref *out, size_t cap)`

## src/nav_token.c
Depends on: [`include/nav_token.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/nav_token.h)
- `nt_new` (function) [`src/nav_token.c:16`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L16) `nt_token *nt_new(void)`
- `nt_ref` (function) [`src/nav_token.c:26`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L26) `nt_token *nt_ref(nt_token *t)`
- `nt_unref` (function) [`src/nav_token.c:31`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L31) `void nt_unref(nt_token **tp)`
- `nt_cancel` (function) [`src/nav_token.c:38`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L38) `void nt_cancel(nt_token *t)`
- `nt_cancelled` (function) [`src/nav_token.c:42`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L42) `int nt_cancelled(const nt_token *t)`
- `nt_set_foreground` (function) [`src/nav_token.c:47`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L47) `void nt_set_foreground(nt_token *t, int on)`
- `nt_foreground` (function) [`src/nav_token.c:51`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L51) `int nt_foreground(const nt_token *t)`
- `nt_id` (function) [`src/nav_token.c:56`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L56) `uint64_t nt_id(const nt_token *t)`
- `nt_route` (function) [`src/nav_token.c:58`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/nav_token.c#L58) `nt_route_kind nt_route(const nt_token *job, const nt_token *active, nt_token *const *parked,
    ...`

## src/net_guard.c
Depends on: [`include/net_guard.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/net_guard.h)
- `ng_v4_is_private` (function) [`src/net_guard.c:12`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L12) `static int ng_v4_is_private(const unsigned char o[NG_V4_LEN])`
- `ng_seg` (function) [`src/net_guard.c:29`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L29) `static unsigned ng_seg(const unsigned char a[NG_V6_LEN], int i)`
- `ng_v6_is_private` (function) [`src/net_guard.c:33`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L33) `static int ng_v6_is_private(const unsigned char a[NG_V6_LEN])`
- `decides` (function) [`src/net_guard.c:40`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L40) `* IPv4 decides (:: and ::1 embed 0.0.0.0 and 0.0.0.1, both in 0/8). */ if (head_zero && (s[5] == 0 || s[5] ==...`
- `ng_addr_is_private` (function) [`src/net_guard.c:63`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L63) `int ng_addr_is_private(int family, const unsigned char *addr, size_t len)`
- `ng_parse` (function) [`src/net_guard.c:71`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L71) `static int ng_parse(const char *text, int *family, unsigned char out[NG_V6_LEN])` -- if (s[0] == 0x2001 && s[1] == 0x0db8) return 1;              /* documentation if (s[0] == 0x3fff && (s[1] & 0xf000)...
- `ng_text_is_private` (function) [`src/net_guard.c:84`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L84) `int ng_text_is_private(const char *ip_text)`
- `ng_host_is_ip` (function) [`src/net_guard.c:91`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L91) `int ng_host_is_ip(const char *host)`
- `ng_ci_eq` (function) [`src/net_guard.c:97`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L97) `static int ng_ci_eq(const char *a, const char *b, size_t n)`
- `ng_host_is_local` (function) [`src/net_guard.c:107`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L107) `int ng_host_is_local(const char *host)`
- `ng_decide` (function) [`src/net_guard.c:121`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_guard.c#L121) `ng_verdict ng_decide(const ng_request *r, int peer_private)`

## src/net_realm.c
Depends on: [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/net_realm.h)
- `lower` (function) [`src/net_realm.c:17`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L17) `static char lower(char c)`
- `ends_with_realm` (function) [`src/net_realm.c:23`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L23) `static int ends_with_realm(const char *host, size_t n, const char *suffix)` -- True if the lowercased host (length n) ends with ".suffix" AND has at least one * non-empty label before the dot....
- `nr_classify_host` (function) [`src/net_realm.c:34`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L34) `nr_realm nr_classify_host(const char *host)`
- `host_of` (function) [`src/net_realm.c:52`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L52) `static int host_of(const char *url, char *out, size_t out_size)` -- Extracts the host of scheme://host[:port][/...] into out (lowercased not required * here; nr_classify_host lowercases).
- `nr_classify_url` (function) [`src/net_realm.c:68`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L68) `nr_realm nr_classify_url(const char *url)`
- `nr_route_for` (function) [`src/net_realm.c:74`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L74) `nr_route nr_route_for(const char *url, nr_config cfg)`
- `nr_realm_allows_http` (function) [`src/net_realm.c:88`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L88) `int nr_realm_allows_http(nr_realm r)`
- `nr_realm_name` (function) [`src/net_realm.c:94`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L94) `const char *nr_realm_name(nr_realm r)`
- `nr_route_name` (function) [`src/net_realm.c:103`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/net_realm.c#L103) `const char *nr_route_name(nr_route r)`

## src/os_sandbox.c
Depends on: [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/os_sandbox.h)
- `os_decoder_soft_denies` (function) [`src/os_sandbox.c:63`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L63) `int os_decoder_soft_denies(long syscall_nr)`
- `os_policy_allows` (function) [`src/os_sandbox.c:69`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L69) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:76`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L76) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:82`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L82) `int os_prot_allowed(long syscall_nr, unsigned long prot)` -- W^X mirror: mmap/mprotect keep their membership but lose any request that asks * for executable memory.
- `os_no_dump` (function) [`src/os_sandbox.c:92`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L92) `os_status os_no_dump(void)` -- Anti-dump defense in depth: undumpable + no core file, so neither a crash nor a foreign ptrace can exfiltrate worker...
- `os_cap_memory` (function) [`src/os_sandbox.c:110`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L110) `os_status os_cap_memory(size_t bytes)` -- under a pre-existing lower hard cap, so its failure is non-fatal. struct rlimit rl = { .rlim_cur = 0, .rlim_max = 0...
- `excluded` (function) [`src/os_sandbox.c:129`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L129) `* intentionally excluded (they need /proc remounting and a post-unshare fork). */
int os_namespac...`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:134`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L134) `os_status os_isolate_namespaces(void)`
- `os_policy_allows` (function) [`src/os_sandbox.c:146`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L146) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:147`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L147) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:148`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L148) `int os_prot_allowed(long syscall_nr, unsigned long prot)`
- `os_no_dump` (function) [`src/os_sandbox.c:151`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L151) `os_status os_no_dump(void)`
- `os_cap_memory` (function) [`src/os_sandbox.c:152`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L152) `os_status os_cap_memory(size_t bytes)`
- `os_harden` (function) [`src/os_sandbox.c:154`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L154) `os_status os_harden(os_violation action)`
- `os_harden_decoder` (function) [`src/os_sandbox.c:155`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L155) `os_status os_harden_decoder(void)`
- `os_namespace_flags` (function) [`src/os_sandbox.c:157`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L157) `int os_namespace_flags(void)`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:158`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L158) `os_status os_isolate_namespaces(void)`
- `os_helper_denies` (function) [`src/os_sandbox.c:159`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L159) `int os_helper_denies(long syscall_nr)`
- `os_helper_harden` (function) [`src/os_sandbox.c:160`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L160) `os_status os_helper_harden(void)`
- `harden_filter` (function) [`src/os_sandbox.c:189`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L189) `static os_status harden_filter(os_violation action, int soft_open)`
- `number` (function) [`src/os_sandbox.c:201`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L201) `* number (x32/i386 on x86_64, AArch32 on aarch64). */ prog[n++] = (struct sock_filter)BPF_STMT(BPF_LD | BPF_W |...`
- `headroom` (function) [`src/os_sandbox.c:256`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L256) `* wide headroom (room for ~125 allowed syscalls). */ prog[at_mmap].jt = (unsigned char)(prot_check - (at_mmap + 1));`
- `os_harden` (function) [`src/os_sandbox.c:269`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L269) `os_status os_harden(os_violation action)`
- `os_harden_decoder` (function) [`src/os_sandbox.c:271`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L271) `os_status os_harden_decoder(void)`
- `os_helper_denies` (function) [`src/os_sandbox.c:291`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L291) `int os_helper_denies(long syscall_nr)`
- `os_helper_harden` (function) [`src/os_sandbox.c:297`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L297) `os_status os_helper_harden(void)`
- `os_helper_denies` (function) [`src/os_sandbox.c:329`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L329) `int os_helper_denies(long syscall_nr)`
- `os_helper_harden` (function) [`src/os_sandbox.c:330`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L330) `os_status os_helper_harden(void)`
- `os_harden_decoder` (function) [`src/os_sandbox.c:336`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L336) `os_status os_harden_decoder(void)`
- `ll_create_ruleset` (function) [`src/os_sandbox.c:354`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L354) `static long ll_create_ruleset(const struct landlock_ruleset_attr *attr,
                         ...`
- `ll_add_rule` (function) [`src/os_sandbox.c:359`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L359) `static long ll_add_rule(int fd, enum landlock_rule_type type,
                        const void ...`
- `ll_restrict_self` (function) [`src/os_sandbox.c:364`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L364) `static long ll_restrict_self(int fd, uint32_t flags)`
- `ll_handled` (function) [`src/os_sandbox.c:380`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L380) `static uint64_t ll_handled(int abi)` -- The set of FS rights the ruleset handles, masked to what this ABI supports so * landlock_create_ruleset does not...
- `ll_read_access` (function) [`src/os_sandbox.c:394`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L394) `static uint64_t ll_read_access(uint64_t handled)`
- `ll_file_access` (function) [`src/os_sandbox.c:400`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L400) `static uint64_t ll_file_access(uint64_t handled)`
- `os_landlock_abi` (function) [`src/os_sandbox.c:411`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L411) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:417`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L417) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`
- `fields` (function) [`src/os_sandbox.c:429`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L429) `* long as the unknown trailing fields (net/scoped) are zero, which they are. */ int rfd =...`
- `os_landlock_abi` (function) [`src/os_sandbox.c:460`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L460) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:461`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/os_sandbox.c#L461) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`

## src/page_load.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/link_nav.h), [`include/page_load.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/page_load.h), [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/prefetch.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/url.h), [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/webfont_load.h)
- `dup_n` (function) [`src/page_load.c:21`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L21) `static char *dup_n(const char *s, size_t n)`
- `pgl_css_free` (function) [`src/page_load.c:30`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L30) `void pgl_css_free(pgl_css *c)`
- `css_sink` (function) [`src/page_load.c:40`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L40) `static void css_sink(void *ctx, const char *url, const char *body, size_t len, const char *ctype)` -- c[n] = '\0'; return c; } void pgl_css_free(pgl_css *c) { if (c == NULL) return; for (size_t i = 0; i < c->n; ++i) {...
- `pgl_run` (function) [`src/page_load.c:70`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L70) `void pgl_run(pgl_load *l)`
- `pgl_fonts_new` (function) [`src/page_load.c:108`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L108) `pgl_fonts *pgl_fonts_new(pgl_css *css, const char *html, size_t html_len, const char *url,
      ...`
- `fetch_keep` (function) [`src/page_load.c:130`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L130) `static int fetch_keep(void *ctx, const char *url, int *st, char **body, size_t *len, char **ctype)` -- if (css != NULL) { f->css = *css; memset(css, 0, sizeof *css); } f->fetch = fetch; f->fetch_ctx = fetch_ctx...
- `fetch_kept` (function) [`src/page_load.c:144`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L144) `static int fetch_kept(void *ctx, const char *url, int *st, char **body, size_t *len, char **ctype)` -- static int fetch_keep(void *ctx, const char *url, int *st, char **body, size_t *len, char **ctype) { pgl_fonts *f =...
- `pgl_fonts_run` (function) [`src/page_load.c:157`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L157) `void pgl_fonts_run(pgl_fonts *f)`
- `pgl_fonts_apply` (function) [`src/page_load.c:162`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L162) `int pgl_fonts_apply(pgl_fonts *f)`
- `pgl_fonts_url` (function) [`src/page_load.c:167`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L167) `const char *pgl_fonts_url(const pgl_fonts *f)`
- `pgl_fonts_free` (function) [`src/page_load.c:169`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_load.c#L169) `void pgl_fonts_free(pgl_fonts *f)`

## src/page_view.c
Depends on: [`include/css_import.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/css_import.h), [`include/style_set.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/style_set.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/include/webfont.h), [`src/page_view_internal.h`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view_internal.h)
- `round_font` (function) [`src/page_view.c:34`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L34) `int round_font(double units)` -- Rounds a font-size share (CSS_FONT_ONE units) to int, clamped to the same window one declaration gets.
- `cp1252_to_ucs` (function) [`src/page_view.c:53`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L53) `static unsigned int cp1252_to_ucs(unsigned char c)` -- Unicode scalar for a Windows-1252 byte (only meaningful for c >= 0x80).
- `utf8_encode` (function) [`src/page_view.c:67`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L67) `static size_t utf8_encode(unsigned int cp, char *out)` -- Encodes a BMP scalar (<= 0xFFFF, which covers all Windows-1252 targets) as * UTF-8 into out (up to 3 bytes); returns...
- `utf8_sanitized_dup` (function) [`src/page_view.c:80`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L80) `static char *utf8_sanitized_dup(const char *s)`
- `positions` (function) [`src/page_view.c:103`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L103) `* positions (cp == 0) keep the legacy '?' fallback. */ unsigned int cp = cp1252_to_ucs(c);`
- `dup_n` (function) [`src/page_view.c:114`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L114) `char *dup_n(const char *s, size_t n)`
- `run_init_common` (function) [`src/page_view.c:128`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L128) `static void run_init_common(pv_run *r)` -- Common field initialization shared by all append helpers.
- `pv_ptrmap_slot` (function) [`src/page_view.c:253`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L253) `static size_t pv_ptrmap_slot(const pv_ptrmap *m, const void *k)`
- `pv_ptrmap_get` (function) [`src/page_view.c:263`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L263) `int pv_ptrmap_get(const pv_ptrmap *m, const void *k, int *out)`
- `pv_ptrmap_put` (function) [`src/page_view.c:271`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L271) `void pv_ptrmap_put(pv_ptrmap *m, const void *k, int v)`
- `pv_ptrmap_free` (function) [`src/page_view.c:293`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L293) `void pv_ptrmap_free(pv_ptrmap *m)`
- `pv_node_map_init` (function) [`src/page_view.c:299`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L299) `static int pv_node_map_init(pv_node_map *m)`
- `pv_node_map_free` (function) [`src/page_view.c:309`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L309) `void pv_node_map_free(pv_node_map *m)`
- `pv_node_map_build` (function) [`src/page_view.c:361`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L361) `int pv_node_map_build(pv_node_map *m, const lxb_dom_node_t *root,
                             co...` -- Builds a document-order map of all element nodes under root.
- `pv_new` (function) [`src/page_view.c:372`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L372) `pv_view *pv_new(void)`
- `pv_append` (function) [`src/page_view.c:376`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L376) `pv_status pv_append(pv_view *v, pv_kind kind, int heading, int block_break,
                    c...`
- `pv_append_image` (function) [`src/page_view.c:411`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L411) `pv_status pv_append_image(pv_view *v, int heading, int block_break,
                          con...`
- `pv_append_input` (function) [`src/page_view.c:441`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L441) `pv_status pv_append_input(pv_view *v, int heading, int block_break,
                          pv_...`
- `pv_append_video` (function) [`src/page_view.c:481`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L481) `pv_status pv_append_video(pv_view *v, int heading, int block_break,
                          con...`
- `pv_append_svg` (function) [`src/page_view.c:517`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L517) `pv_status pv_append_svg(pv_view *v, int heading, int block_break,
                        const c...`
- `pv_set_emphasis` (function) [`src/page_view.c:546`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L546) `void pv_set_emphasis(pv_view *v, int bold, int italic)`
- `pv_set_indent` (function) [`src/page_view.c:553`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L553) `void pv_set_indent(pv_view *v, int indent)`
- `pv_set_color` (function) [`src/page_view.c:558`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L558) `void pv_set_color(pv_view *v, int fg_rgb)`
- `pv_set_bgcolor` (function) [`src/page_view.c:563`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L563) `void pv_set_bgcolor(pv_view *v, int bg_rgb)`
- `pv_set_text_style` (function) [`src/page_view.c:568`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L568) `void pv_set_text_style(pv_view *v, int text_align, int font_scale, int font_abs,
                ...`
- `pv_set_grad_text` (function) [`src/page_view.c:579`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L579) `void pv_set_grad_text(pv_view *v, int n, int angle, const int *c4)`
- `pv_settle_weights` (function) [`src/page_view.c:587`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L587) `void pv_settle_weights(pv_view *v)`
- `pv_set_text_ext` (function) [`src/page_view.c:597`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L597) `void pv_set_text_ext(pv_view *v, const pv_text_ext *e)`
- `ignored` (function) [`src/page_view.c:642`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L642) `* source is ignored (fail-visible: never invisible text from half a
     * pattern). A real text-...`
- `pv_set_container` (function) [`src/page_view.c:657`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L657) `void pv_set_container(pv_view *v, int cont_id, int cont_display,
                      int cont_g...`
- `pv_set_row_span` (function) [`src/page_view.c:672`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L672) `void pv_set_row_span(pv_view *v, int row_span)`
- `pv_set_grid_area` (function) [`src/page_view.c:676`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L676) `void pv_set_grid_area(pv_view *v, int row_start, int col_start)`
- `pv_set_grid` (function) [`src/page_view.c:683`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L683) `void pv_set_grid(pv_view *v, const int *col_w, int n, int col_span)`
- `pv_set_grid_rows` (function) [`src/page_view.c:693`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L693) `void pv_set_grid_rows(pv_view *v, int grid_rows)`
- `pv_set_cont_box` (function) [`src/page_view.c:697`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L697) `void pv_set_cont_box(pv_view *v, int cont_box_id)`
- `pv_set_flex` (function) [`src/page_view.c:701`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L701) `void pv_set_flex(pv_view *v, int flex_grow, int flex_shrink, int flex_basis,
                 int...`
- `pv_set_flex_mauto` (function) [`src/page_view.c:713`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L713) `void pv_set_flex_mauto(pv_view *v, int mauto)`
- `pv_set_cont_item` (function) [`src/page_view.c:719`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L719) `void pv_set_cont_item(pv_view *v, int cont_item)`
- `pv_set_float_w` (function) [`src/page_view.c:724`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L724) `void pv_set_float_w(pv_view *v, int float_w, int float_w_pct, int float_box,
                    ...`
- `pv_set_float` (function) [`src/page_view.c:735`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L735) `void pv_set_float(pv_view *v, int float_side, int float_id, int float_clear,
                int ...`
- `pv_set_box` (function) [`src/page_view.c:757`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L757) `void pv_set_box(pv_view *v, int box_l, int box_r, int box_w,
                int box_center, int ...`
- `pv_set_box_pct` (function) [`src/page_view.c:769`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L769) `void pv_set_box_pct(pv_view *v, int box_w_pct, int box_l_pct, int box_r_pct,
                    ...`
- `pv_set_box_maxw` (function) [`src/page_view.c:780`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L780) `void pv_set_box_maxw(pv_view *v, int box_mw, int box_mw_pct)`
- `pv_set_ua_tag` (function) [`src/page_view.c:787`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L787) `void pv_set_ua_tag(pv_view *v, int ua_tag)`
- `pv_set_node_id` (function) [`src/page_view.c:793`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L793) `void pv_set_node_id(pv_view *v, dom_node_id node_id)`
- `pv_set_block_id` (function) [`src/page_view.c:798`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L798) `void pv_set_block_id(pv_view *v, int block_id)`
- `pv_set_own_box` (function) [`src/page_view.c:803`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L803) `void pv_set_own_box(pv_view *v, int box_id)`
- `pv_set_replaced_valign` (function) [`src/page_view.c:808`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L808) `void pv_set_replaced_valign(pv_view *v, const css_style *cs)`
- `pv_set_oof` (function) [`src/page_view.c:817`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L817) `void pv_set_oof(pv_view *v, int oof)`
- `pv_set_justify_self` (function) [`src/page_view.c:822`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L822) `void pv_set_justify_self(pv_view *v, int justify_self)`
- `pv_set_block_node` (function) [`src/page_view.c:827`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L827) `void pv_set_block_node(pv_view *v, dom_node_id id)`
- `pv_set_br_line` (function) [`src/page_view.c:832`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L832) `void pv_set_br_line(pv_view *v, int br_line)`
- `pv_set_input_checked` (function) [`src/page_view.c:837`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L837) `void pv_set_input_checked(pv_view *v, int checked)`
- `pv_set_input_extent` (function) [`src/page_view.c:842`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L842) `void pv_set_input_extent(pv_view *v, int cols, int rows)`
- `pv_set_input_placeholder` (function) [`src/page_view.c:849`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L849) `void pv_set_input_placeholder(pv_view *v, int ph_color)`
- `pv_svg_append_root_attrs` (function) [`src/page_view.c:854`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L854) `char *pv_svg_append_root_attrs(const char *markup, size_t len, const char *attrs,
               ...`
- `pv_placeholder_color` (function) [`src/page_view.c:883`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L883) `int pv_placeholder_color(const css_style *ph)`
- `pv_set_input_select_opts` (function) [`src/page_view.c:891`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L891) `void pv_set_input_select_opts(pv_view *v, const char *select_opts)`
- `pv_add_cont_def` (function) [`src/page_view.c:899`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L899) `pv_status pv_add_cont_def(pv_view *v, const pv_cont_def *d)`
- `pv_cont_count` (function) [`src/page_view.c:912`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L912) `size_t pv_cont_count(const pv_view *v)`
- `pv_cont_at` (function) [`src/page_view.c:916`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L916) `const pv_cont_def *pv_cont_at(const pv_view *v, size_t i)`
- `pv_add_box_def` (function) [`src/page_view.c:921`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L921) `pv_status pv_add_box_def(pv_view *v, const pv_box_def *d)`
- `pv_free` (function) [`src/page_view.c:934`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L934) `void pv_free(pv_view *v)`
- `pv_count` (function) [`src/page_view.c:954`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L954) `size_t pv_count(const pv_view *v)`
- `pv_at` (function) [`src/page_view.c:958`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L958) `const pv_run *pv_at(const pv_view *v, size_t i)`
- `pv_box_count` (function) [`src/page_view.c:963`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L963) `size_t pv_box_count(const pv_view *v)`
- `pv_box_at` (function) [`src/page_view.c:967`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L967) `const pv_box_def *pv_box_at(const pv_view *v, size_t i)`
- `li_ordinal` (function) [`src/page_view.c:977`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L977) `static int li_ordinal(const lxb_dom_node_t *li)` -- 1-based position of an <li> among its <li> siblings (an <ol> counter, basic: the `start`/`value` attributes are out...
- `roman_marker` (function) [`src/page_view.c:1003`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1003) `static void roman_marker(int n, int upper, char *out, size_t cap)` -- int k = 0; if (n < 1) n = 1; while (n > 0 && k < (int)sizeof buf) { int r = (n - 1) % 26; buf[k++] = (char)((upper ?...
- `list_marker` (function) [`src/page_view.c:1028`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1028) `void list_marker(int ordered, const lxb_dom_node_t *li, int list_style,
                        c...` -- Builds the list marker for the first run of an <li>.
- `node_table_role` (function) [`src/page_view.c:1053`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1053) `bx_table_role node_table_role(const lxb_dom_node_t *n, const pv_flow_reg *fr)` -- The table role of an element: its computed `display` when that names one, else the role the HTML user-agent sheet...
- `nearest_table` (function) [`src/page_view.c:1071`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1071) `const lxb_dom_node_t *nearest_table(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
        ...` -- const lxb_char_t *nm = lxb_dom_element_local_name(el, &nl); char tag[BX_TAG_NAME_MAX]; const char *tagp = NULL; if...
- `parent_is_table_internal` (function) [`src/page_view.c:1110`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1110) `int parent_is_table_internal(const lxb_dom_node_t *n, const pv_flow_reg *fr)` -- Nonzero when n's DIRECT parent is table structure that is not a cell -- a table, a row group, a row or a column group.
- `cell_has_nested_table` (function) [`src/page_view.c:1142`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1142) `int cell_has_nested_table(const lxb_dom_node_t *cell, const pv_flow_reg *fr)` -- Nonzero if cell has a descendant table box: it is then a structural CONTAINER, not a leaf cell.
- `next_skip` (function) [`src/page_view.c:1156`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1156) `static lxb_dom_node_t *next_skip(lxb_dom_node_t *n, const lxb_dom_node_t *root)` -- Pre-order successor that does NOT descend into n's children (used to skip an * already-decided subtree during the...
- `cell_span_attr` (function) [`src/page_view.c:1166`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1166) `int cell_span_attr(const lxb_dom_node_t *cell, const char *name, size_t name_len,
               ...` -- Pre-order successor that does NOT descend into n's children (used to skip an * already-decided subtree during the...
- `table_next_row` (function) [`src/page_view.c:1179`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1179) `static const lxb_dom_node_t *table_next_row(const lxb_dom_node_t *table,
                        ...` -- The row after `from` among the rows of `table` in document order (from == NULL: the * first), skipping nested...
- `cell_is_rich` (function) [`src/page_view.c:1240`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1240) `static int cell_is_rich(const lxb_dom_node_t *cell)` -- Nonzero when flattening the cell to one text run would lose structure: it holds a line break, a replaced element or...
- `cell_kind` (function) [`src/page_view.c:1264`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1264) `static unsigned cell_kind(pv_flow_reg *fr, const lxb_dom_node_t *cell)` -- break; } if (is_block_tag(t)) return 1; if (t == LXB_TAG_A) { size_t hl = 0; const lxb_char_t *h =...
- `cell_is_walked` (function) [`src/page_view.c:1275`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1275) `int cell_is_walked(const lxb_dom_node_t *cell, pv_flow_reg *fr)` -- A cell whose content is walked (rich or holding a nested table) rather than collected into one run: *...
- `cell_is_grid_item` (function) [`src/page_view.c:1279`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1279) `int cell_is_grid_item(const lxb_dom_node_t *cell, const lxb_dom_node_t *base,
                   ...`
- `in_collected_cell` (function) [`src/page_view.c:1289`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1289) `int in_collected_cell(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
                      ...` -- Nonzero if n's NEAREST <td>/<th> ancestor (up to base) is a COLLECTED leaf cell: its text was already emitted as one...
- `table_columns` (function) [`src/page_view.c:1305`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1305) `int table_columns(const lxb_dom_node_t *table, const pv_flow_reg *fr)` -- Memoised per table: every run of every rich cell asks, and the scan is the whole table.
- `table_columns_scan` (function) [`src/page_view.c:1314`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1314) `static int table_columns_scan(const lxb_dom_node_t *table, const pv_flow_reg *fr)`
- `style_single_text` (function) [`src/page_view.c:1340`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1340) `static const char *style_single_text(const lxb_dom_node_t *n, size_t *len)` -- The single text child of <style> n (its whole sheet), or NULL when it has none or several: * only a one-piece sheet...
- `append_style_text` (function) [`src/page_view.c:1354`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1354) `static int append_style_text(const lxb_dom_node_t *n, char **buf, size_t *len, size_t *cap)` -- static const char *style_single_text(const lxb_dom_node_t *n, size_t *len) { const char *one = NULL; len = 0; for...
- `style_media` (function) [`src/page_view.c:1377`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1377) `static const char *style_media(const lxb_dom_node_t *n, size_t *len)`
- `append_style_sheet` (function) [`src/page_view.c:1385`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1385) `static int append_style_sheet(const lxb_dom_node_t *n, char **buf, size_t *len, size_t *cap)` -- append_style_text honouring <style media> (HTML 4.2.6): the sheet goes inside "@media <list> {}" so the parser's own...
- `collect_style_text` (function) [`src/page_view.c:1424`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1424) `static char *collect_style_text(lxb_dom_node_t *root, size_t *outlen)` -- Concatenates the text of every <style> element in the document (head included) into one owned, NUL-terminated...
- `in_hidden_subtree` (function) [`src/page_view.c:1476`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1476) `int in_hidden_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
                      ...` -- Nonzero if n or any ancestor up to base has display:none (from the <style> sheet or its inline style=). display:none...
- `in_boilerplate_subtree` (function) [`src/page_view.c:1507`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1507) `int in_boilerplate_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base)` -- Nonzero if n or any ancestor up to base is page boilerplate (<nav>/<header>/ <footer>/<aside>).
- `in_closed_details_subtree` (function) [`src/page_view.c:1522`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1522) `int in_closed_details_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base)` -- Nonzero if n or any ancestor up to base is inside a <details> without an `open` attribute and n is NOT inside its...
- `pv_build` (function) [`src/page_view.c:1542`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1542) `pv_status pv_build(const hp_document *doc, pv_view **out)`
- `pv_build_ex` (function) [`src/page_view.c:1546`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1546) `pv_status pv_build_ex(const hp_document *doc, int js_enabled, pv_view **out)`
- `pv_build_full` (function) [`src/page_view.c:1550`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1550) `pv_status pv_build_full(const hp_document *doc, int js_enabled, int reader,
                     ...`
- `annotate_replaced_run` (function) [`src/page_view.c:1572`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1572) `void annotate_replaced_run(pv_view *v, pv_container_reg *reg,
                                  p...` -- Attaches the layout membership a replaced run needs to take part in its surroundings: flex/grid container identity...
- `pv_root_insets` (function) [`src/page_view.c:1657`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1657) `void pv_root_insets(const css_style *body, int out[4])`
- `adopted_tail` (function) [`src/page_view.c:1669`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1669) `static const char *adopted_tail(const char *ext, size_t len, size_t *head_len, size_t *tail_len)` -- The adopted tail of extern_css: the text after its LAST PV_ADOPTED_MARK (only the page writes on * either side, so a...
- `append_after` (function) [`src/page_view.c:1684`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1684) `static void append_after(char **text, size_t *len, const char *tail, size_t tl)` -- static const char mark[] = PV_ADOPTED_MARK; const size_t ml = sizeof mark - 1; head_len = len; tail_len = 0; for...
- `collect_page_css` (function) [`src/page_view.c:1696`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1696) `char *collect_page_css(lxb_dom_node_t *root, const char *extern_css,
                            ...`
- `pv_cnt_attr` (function) [`src/page_view.c:1729`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1729) `static const char *pv_cnt_attr(void *ctx, const char *name)`
- `pv_cnt_resolve_field` (function) [`src/page_view.c:1742`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1742) `static void pv_cnt_resolve_field(const cnt_state *st, lxb_dom_element_t *el, char *field)` -- static const char *pv_cnt_attr(void *ctx, const char *name) { pv_cnt_attr_ctx *c = (pv_cnt_attr_ctx *)ctx; size_t vl...
- `pv_cnt_enter` (function) [`src/page_view.c:1753`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1753) `static int pv_cnt_enter(cnt_state *st, lxb_dom_node_t *n, int depth, const css_sheet *sheet,
    ...` -- Element entry: its own counter operations, then its ::before's, then the resolution of the generated text.
- `pv_cnt_exit` (function) [`src/page_view.c:1779`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1779) `static void pv_cnt_exit(cnt_state *st, lxb_dom_node_t *n, int depth, const css_sheet *sheet,
    ...` -- Re-read the entry: asking for the pseudo style may have grown (and retired) * the block the first pointer pointed...
- `pv_counters_pass` (function) [`src/page_view.c:1792`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1792) `void pv_counters_pass(lxb_dom_node_t *root, const css_sheet *sheet, pv_style_cache *cache)`
- `pv_build_styled` (function) [`src/page_view.c:1816`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1816) `pv_status pv_build_styled(const hp_document *doc, int js_enabled, int reader,
                   ...`
- `bg_from_inline` (function) [`src/page_view.c:1826`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1826) `int bg_from_inline(const lxb_dom_node_t *p, const lxb_dom_node_t *block,
                        ...` -- True when the background a text run takes (resolve_context: the nearest ancestor's) is an INLINE element's: some...
- `pv_build_cached` (function) [`src/page_view.c:1837`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1837) `pv_status pv_build_cached(const hp_document *doc, int js_enabled, int reader,
                   ...`
- `pv_build_cq` (function) [`src/page_view.c:1844`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1844) `pv_status pv_build_cq(const hp_document *doc, int js_enabled, int reader,
                      i...`
- `append_hidden_controls` (function) [`src/page_view.c:1854`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1854) `int append_hidden_controls(pv_view *v, const lxb_dom_node_t *base, const css_sheet *sheet,
      ...` -- display:none keeps a control out of the page, not out of its form (HTML 4.10.21.4): a CSRF token in a hidden <div>...
- `pv_css_drops` (function) [`src/page_view.c:1884`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1884) `pv_status pv_css_drops(const hp_document *doc, int prefers_dark,
                       const cha...` -- Diagnostic counterpart to pv_build_styled: same document, same collected CSS text, same @media/root-scope context...
- `pv_computed_new` (function) [`src/page_view.c:1914`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1914) `pv_computed *pv_computed_new(const hp_document *doc, int prefers_dark, const char *extern_css,
  ...`
- `pv_computed_new_cached` (function) [`src/page_view.c:1919`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1919) `pv_computed *pv_computed_new_cached(const hp_document *doc, int prefers_dark,
                   ...`
- `inherit_text` (function) [`src/page_view.c:1934`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1934) `static void inherit_text(css_style *st, const css_style *up)` -- const char *extern_css, size_t extern_len, int viewport_w, shc_cache *sheets) { if (doc == NULL) return NULL...
- `pv_computed_get` (function) [`src/page_view.c:1947`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1947) `int pv_computed_get(pv_computed *pc, const void *native_el, css_style *st,
                    do...`
- `pv_computed_free` (function) [`src/page_view.c:1980`](https://github.com/grisuno/FreeDom/blob/810f50161ececfc956887d850ee149f2657b526d/src/page_view.c#L1980) `void pv_computed_free(pv_computed *pc)`


Next: [API_p18.md](Agent-API_p18)
