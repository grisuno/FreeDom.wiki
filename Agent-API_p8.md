# API (page 8 of 10)
Previous: [API_p7.md](Agent-API_p7)

## src/js_trusted.c
Depends on: [`include/js_trusted.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/js_trusted.h), [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/web_storage.h)
- `jt_enable_open` (function) [`src/js_trusted.c:26`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L26) `jd_status jt_enable_open(js_context *ctx)`
- `jt_take_opens` (function) [`src/js_trusted.c:42`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L42) `char *jt_take_opens(js_context *ctx)`
- `jt_enable_ws` (function) [`src/js_trusted.c:120`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L120) `jd_status jt_enable_ws(js_context *ctx)`
- `jt_ws_ops_free` (function) [`src/js_trusted.c:132`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L132) `void jt_ws_ops_free(jt_ws_op *ops, size_t n)`
- `hex_nibble` (function) [`src/js_trusted.c:137`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L137) `static int hex_nibble(char c)`
- `ws_payload` (function) [`src/js_trusted.c:144`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L144) `static char *ws_payload(int kind, const char *s, size_t n, size_t *out_len)` -- } void jt_ws_ops_free(jt_ws_op *ops, size_t n) { if (ops == NULL) return; for (size_t i = 0; i < n; ++i) {...
- `jt_take_ws` (function) [`src/js_trusted.c:168`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L168) `size_t jt_take_ws(js_context *ctx, jt_ws_op *ops, size_t cap)`
- `jt_ws_event` (function) [`src/js_trusted.c:210`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L210) `int jt_ws_event(js_context *ctx, int id, int kind, int code, const char *data, size_t len)`
- `jt_seed_pair` (function) [`src/js_trusted.c:265`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L265) `static void jt_seed_pair(void *vctx, const char *k, size_t kl, const char *v, size_t vl)`
- `jt_enable_storage` (function) [`src/js_trusted.c:275`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L275) `jd_status jt_enable_storage(js_context *ctx, const char *blob, size_t len)`
- `jt_take_storage` (function) [`src/js_trusted.c:296`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L296) `int jt_take_storage(js_context *ctx, char **out, size_t *len)`
- `explicitly` (function) [`src/js_trusted.c:344`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L344) `* explicitly (no window, no document). Delivery is always a timer task. */
static const char JT_W...`
- `jt_enable_worker` (function) [`src/js_trusted.c:425`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/js_trusted.c#L425) `jd_status jt_enable_worker(js_context *ctx)`

## src/link_nav.c
Depends on: [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/link_nav.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/url.h)
- `clean_href` (function) [`src/link_nav.c:19`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L19) `static int clean_href(const char *href, char *out, size_t outsz)` -- Removes tab/newline/CR anywhere and trims leading/trailing spaces, in place * into out.
- `ci_prefix` (function) [`src/link_nav.c:38`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L38) `static int ci_prefix(const char *s, const char *prefix)` -- if (o + 1 >= outsz) return -1; out[o++] = (char)c; } out[o] = '\0'; size_t start = 0; while (out[start] == ' ')...
- `classify_block` (function) [`src/link_nav.c:62`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L62) `static ln_block_reason classify_block(const char *ref)` -- Splits the fragment (everything after the first '#') out of ref: copies the fragment id (without '#') into frag...
- `file_dir_len` (function) [`src/link_nav.c:69`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L69) `static size_t file_dir_len(const char *base)` -- const char *f = hash + 1; size_t fl = strlen(f); if (fl + 1 <= fragsz) memcpy(frag, f, fl + 1); hash = '\0'; } /*...
- `last_seg_is_dotdot` (function) [`src/link_nav.c:79`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L79) `static int last_seg_is_dotdot(const char *body, size_t blen)` -- return LN_BLOCK_UNSUPPORTED; } /* Length of base up to and including the last '/'; 0 when base has no '/'. static...
- `append_seg` (function) [`src/link_nav.c:86`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L86) `static int append_seg(char *body, size_t bodysz, size_t *blen,
                      const char *...` -- for (size_t i = 0; base[i] != '\0'; ++i) { if (base[i] == '/') { last = i; found = 1; } } return found ? last + 1...
- `pop_seg` (function) [`src/link_nav.c:98`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L98) `static void pop_seg(char *body, size_t *blen)` -- /* Appends seg to body (with a '/' separator when non-empty).
- `resolve_file` (function) [`src/link_nav.c:149`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L149) `static int resolve_file(const char *base, const char *ref, char *out, size_t outsz)` -- Resolves a local file reference (relative or absolute path) against base into * out.
- `ln_resolve` (function) [`src/link_nav.c:172`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L172) `ln_status ln_resolve(const char *base, const char *href, ln_result *out)`
- `ln_block_reason_text` (function) [`src/link_nav.c:241`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/link_nav.c#L241) `const char *ln_block_reason_text(ln_block_reason reason)`

## src/local_store.c
Depends on: [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/local_store.h)
- `cipher_for` (function) [`src/local_store.c:728`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L728) `static const EVP_CIPHER *cipher_for(ls_aead aead)`
- `argon2id_derive` (function) [`src/local_store.c:738`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L738) `static ls_status argon2id_derive(const uint8_t *pass, size_t pass_len,
                          ...`
- `ls_derive_key` (function) [`src/local_store.c:767`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L767) `ls_status ls_derive_key(const uint8_t *passphrase, size_t pass_len,
                        const...`
- `aead_encrypt` (function) [`src/local_store.c:776`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L776) `static ls_status aead_encrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `aead_decrypt` (function) [`src/local_store.c:802`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L802) `static ls_status aead_decrypt(const EVP_CIPHER *cipher, const uint8_t *key,
                     ...`
- `seal_core` (function) [`src/local_store.c:830`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L830) `static ls_status seal_core(const uint8_t *key, ls_aead aead, uint8_t kdf_id,
                    ...`
- `decrypt_blob` (function) [`src/local_store.c:867`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L867) `static ls_status decrypt_blob(const uint8_t *key, const uint8_t *blob, size_t blob_len,
         ...`
- `ls_seal` (function) [`src/local_store.c:898`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L898) `ls_status ls_seal(const uint8_t key[LS_KEY_LEN], ls_aead aead,
                  const uint8_t *p...`
- `ls_open` (function) [`src/local_store.c:911`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L911) `ls_status ls_open(const uint8_t key[LS_KEY_LEN],
                  const uint8_t *blob, size_t bl...`
- `ls_seal_passphrase` (function) [`src/local_store.c:922`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L922) `ls_status ls_seal_passphrase(const uint8_t *passphrase, size_t pass_len, ls_aead aead,
          ...`
- `ls_open_passphrase` (function) [`src/local_store.c:943`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L943) `ls_status ls_open_passphrase(const uint8_t *passphrase, size_t pass_len,
                        ...`
- `ls_free` (function) [`src/local_store.c:963`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/local_store.c#L963) `void ls_free(uint8_t *buf, size_t len)`

## src/media_decoder.c
Depends on: [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/media_decoder.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/util.h)
- `open` (function) [`src/media_decoder.c:18`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L18) `*
 * Sandbox: the decoder needs open() for shared libraries (.so loading) and
 * brk/mmap for FFm...`
- `decoder_close` (function) [`src/media_decoder.c:78`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L78) `static void decoder_close(decoder_ctx *dc)` -- AVFrame         *frame;  /* decoded frame (YUV) AVFrame         *rgb;    /* converted frame (ARGB) AVFrame...
- `decoder_init` (function) [`src/media_decoder.c:96`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L96) `static int decoder_init(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Initialises the decoder from the first TS segment bytes.
- `frame_pts_us` (function) [`src/media_decoder.c:215`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L215) `static int64_t frame_pts_us(const AVFrame *f, AVRational tb, int64_t fallback)` -- Rescales a decoded frame's PTS to microseconds using the time base of the * stream it came from; frames without a...
- `av_rescale_q` (function) [`src/media_decoder.c:217`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L217) `return av_rescale_q(f->pts, tb, (AVRational)`
- `send_video_frame` (function) [`src/media_decoder.c:222`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L222) `static void send_video_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->frame (YUV) to BGRA and sends it as MD_FRAME with * the given PTS in microseconds.
- `send_audio_frame` (function) [`src/media_decoder.c:242`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L242) `static void send_audio_frame(decoder_ctx *dc, int64_t pts_us)` -- Converts the current dc->audio_frame to interleaved S16LE PCM and sends it as MD_AUDIO_FRAME with the given PTS in...
- `decode_segment` (function) [`src/media_decoder.c:276`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L276) `static int decode_segment(decoder_ctx *dc, const uint8_t *data, size_t len)` -- Decodes one segment of TS data and sends frames.
- `dropped` (function) [`src/media_decoder.c:369`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L369) `* the codec in permanent EOF state: every segment after the first decoded * one was silently dropped ("plays a...`
- `media_decoder_run` (function) [`src/media_decoder.c:379`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L379) `void media_decoder_run(int out_fd, int cmd_fd)`
- `media_decoder_spawn` (function) [`src/media_decoder.c:449`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L449) `int media_decoder_spawn(pid_t *pid, int *out_fd, int *cmd_fd)`
- `fd` (function) [`src/media_decoder.c:469`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/media_decoder.c#L469) `* prevent the Wayland display fd (inherited from the parent) from * surviving the exec. An inherited Wayland fd...`

## src/net_realm.c
Depends on: [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/net_realm.h)
- `lower` (function) [`src/net_realm.c:17`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L17) `static char lower(char c)`
- `ends_with_realm` (function) [`src/net_realm.c:23`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L23) `static int ends_with_realm(const char *host, size_t n, const char *suffix)` -- True if the lowercased host (length n) ends with ".suffix" AND has at least one * non-empty label before the dot....
- `nr_classify_host` (function) [`src/net_realm.c:34`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L34) `nr_realm nr_classify_host(const char *host)`
- `host_of` (function) [`src/net_realm.c:52`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L52) `static int host_of(const char *url, char *out, size_t out_size)` -- Extracts the host of scheme://host[:port][/...] into out (lowercased not required * here; nr_classify_host lowercases).
- `nr_classify_url` (function) [`src/net_realm.c:68`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L68) `nr_realm nr_classify_url(const char *url)`
- `nr_route_for` (function) [`src/net_realm.c:74`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L74) `nr_route nr_route_for(const char *url, nr_config cfg)`
- `nr_realm_allows_http` (function) [`src/net_realm.c:88`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L88) `int nr_realm_allows_http(nr_realm r)`
- `nr_realm_name` (function) [`src/net_realm.c:94`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L94) `const char *nr_realm_name(nr_realm r)`
- `nr_route_name` (function) [`src/net_realm.c:103`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/net_realm.c#L103) `const char *nr_route_name(nr_route r)`

## src/os_sandbox.c
Depends on: [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/os_sandbox.h)
- `os_policy_allows` (function) [`src/os_sandbox.c:52`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L52) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:59`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L59) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:65`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L65) `int os_prot_allowed(long syscall_nr, unsigned long prot)` -- W^X mirror: mmap/mprotect keep their membership but lose any request that asks * for executable memory.
- `os_no_dump` (function) [`src/os_sandbox.c:75`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L75) `os_status os_no_dump(void)` -- Anti-dump defense in depth: undumpable + no core file, so neither a crash nor a foreign ptrace can exfiltrate worker...
- `excluded` (function) [`src/os_sandbox.c:89`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L89) `* intentionally excluded (they need /proc remounting and a post-unshare fork). */
int os_namespac...`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:94`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L94) `os_status os_isolate_namespaces(void)`
- `os_policy_allows` (function) [`src/os_sandbox.c:106`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L106) `int os_policy_allows(long syscall_nr)`
- `os_policy_size` (function) [`src/os_sandbox.c:107`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L107) `size_t os_policy_size(void)`
- `os_prot_allowed` (function) [`src/os_sandbox.c:108`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L108) `int os_prot_allowed(long syscall_nr, unsigned long prot)`
- `os_no_dump` (function) [`src/os_sandbox.c:111`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L111) `os_status os_no_dump(void)`
- `os_harden` (function) [`src/os_sandbox.c:113`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L113) `os_status os_harden(os_violation action)`
- `os_namespace_flags` (function) [`src/os_sandbox.c:115`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L115) `int os_namespace_flags(void)`
- `os_isolate_namespaces` (function) [`src/os_sandbox.c:116`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L116) `os_status os_isolate_namespaces(void)`
- `os_harden` (function) [`src/os_sandbox.c:145`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L145) `os_status os_harden(os_violation action)`
- `number` (function) [`src/os_sandbox.c:157`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L157) `* number (x32/i386 on x86_64, AArch32 on aarch64). */ prog[n++] = (struct sock_filter)BPF_STMT(BPF_LD | BPF_W |...`
- `headroom` (function) [`src/os_sandbox.c:203`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L203) `* wide headroom (room for ~125 allowed syscalls). */ prog[at_mmap].jt = (unsigned char)(prot_check - (at_mmap + 1));`
- `ll_create_ruleset` (function) [`src/os_sandbox.c:239`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L239) `static long ll_create_ruleset(const struct landlock_ruleset_attr *attr,
                         ...`
- `ll_add_rule` (function) [`src/os_sandbox.c:244`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L244) `static long ll_add_rule(int fd, enum landlock_rule_type type,
                        const void ...`
- `ll_restrict_self` (function) [`src/os_sandbox.c:249`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L249) `static long ll_restrict_self(int fd, uint32_t flags)`
- `ll_handled` (function) [`src/os_sandbox.c:265`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L265) `static uint64_t ll_handled(int abi)` -- The set of FS rights the ruleset handles, masked to what this ABI supports so * landlock_create_ruleset does not...
- `ll_read_access` (function) [`src/os_sandbox.c:279`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L279) `static uint64_t ll_read_access(uint64_t handled)`
- `os_landlock_abi` (function) [`src/os_sandbox.c:285`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L285) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:291`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L291) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`
- `fields` (function) [`src/os_sandbox.c:303`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L303) `* long as the unknown trailing fields (net/scoped) are zero, which they are. */ int rfd =...`
- `os_landlock_abi` (function) [`src/os_sandbox.c:331`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L331) `int os_landlock_abi(void)`
- `os_landlock_restrict` (function) [`src/os_sandbox.c:332`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/os_sandbox.c#L332) `os_status os_landlock_restrict(const os_fs_rule *rules, size_t n)`

## src/page_view.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/box_style.h), [`include/box_tree.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/box_tree.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/css.h), [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/css_chain.h), [`include/css_color.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/css_color.h), [`include/css_decl.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/css_decl.h), [`include/css_length.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/css_length.h), [`include/css_vars.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/css_vars.h), [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/dom.h), [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/flex_layout.h), [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/freedom_config.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/html_parse.h), [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/page_view.h), [`include/svg_render.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/svg_render.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/util.h)
- `cp1252_to_ucs` (function) [`src/page_view.c:89`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L89) `static unsigned int cp1252_to_ucs(unsigned char c)` -- Unicode scalar for a Windows-1252 byte (only meaningful for c >= 0x80).
- `utf8_encode` (function) [`src/page_view.c:103`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L103) `static size_t utf8_encode(unsigned int cp, char *out)` -- Encodes a BMP scalar (<= 0xFFFF, which covers all Windows-1252 targets) as * UTF-8 into out (up to 3 bytes); returns...
- `utf8_sanitized_dup` (function) [`src/page_view.c:116`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L116) `static char *utf8_sanitized_dup(const char *s)`
- `positions` (function) [`src/page_view.c:139`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L139) `* positions (cp == 0) keep the legacy '?' fallback. */ unsigned int cp = cp1252_to_ucs(c);`
- `dup_n` (function) [`src/page_view.c:150`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L150) `static char *dup_n(const char *s, size_t n)`
- `run_init_common` (function) [`src/page_view.c:164`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L164) `static void run_init_common(pv_run *r)` -- Common field initialization shared by all append helpers.
- `pv_ptrmap_slot` (function) [`src/page_view.c:295`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L295) `static size_t pv_ptrmap_slot(const pv_ptrmap *m, const void *k)`
- `pv_ptrmap_get` (function) [`src/page_view.c:305`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L305) `static int pv_ptrmap_get(const pv_ptrmap *m, const void *k, int *out)`
- `pv_ptrmap_put` (function) [`src/page_view.c:313`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L313) `static void pv_ptrmap_put(pv_ptrmap *m, const void *k, int v)`
- `pv_ptrmap_free` (function) [`src/page_view.c:335`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L335) `static void pv_ptrmap_free(pv_ptrmap *m)`
- `pv_node_map_init` (function) [`src/page_view.c:350`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L350) `static int pv_node_map_init(pv_node_map *m)`
- `pv_node_map_free` (function) [`src/page_view.c:359`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L359) `static void pv_node_map_free(pv_node_map *m)`
- `pv_node_map_build` (function) [`src/page_view.c:401`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L401) `static int pv_node_map_build(pv_node_map *m, const lxb_dom_node_t *root)` -- Builds a document-order map of all element nodes under root.
- `pv_new` (function) [`src/page_view.c:410`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L410) `pv_view *pv_new(void)`
- `pv_append` (function) [`src/page_view.c:414`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L414) `pv_status pv_append(pv_view *v, pv_kind kind, int heading, int block_break,
                    c...`
- `pv_append_image` (function) [`src/page_view.c:449`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L449) `pv_status pv_append_image(pv_view *v, int heading, int block_break,
                          con...`
- `pv_append_input` (function) [`src/page_view.c:479`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L479) `pv_status pv_append_input(pv_view *v, int heading, int block_break,
                          pv_...`
- `pv_append_video` (function) [`src/page_view.c:519`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L519) `pv_status pv_append_video(pv_view *v, int heading, int block_break,
                          con...`
- `pv_append_svg` (function) [`src/page_view.c:555`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L555) `pv_status pv_append_svg(pv_view *v, int heading, int block_break,
                        const c...`
- `pv_set_emphasis` (function) [`src/page_view.c:584`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L584) `void pv_set_emphasis(pv_view *v, int bold, int italic)`
- `pv_set_indent` (function) [`src/page_view.c:591`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L591) `void pv_set_indent(pv_view *v, int indent)`
- `pv_set_color` (function) [`src/page_view.c:596`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L596) `void pv_set_color(pv_view *v, int fg_rgb)`
- `pv_set_bgcolor` (function) [`src/page_view.c:601`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L601) `void pv_set_bgcolor(pv_view *v, int bg_rgb)`
- `pv_set_text_style` (function) [`src/page_view.c:606`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L606) `void pv_set_text_style(pv_view *v, int text_align, int font_scale, int font_abs,
                ...`
- `pv_set_grad_text` (function) [`src/page_view.c:617`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L617) `void pv_set_grad_text(pv_view *v, int n, int angle, const int *c4)`
- `pv_set_text_ext` (function) [`src/page_view.c:625`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L625) `void pv_set_text_ext(pv_view *v, const pv_text_ext *e)`
- `ignored` (function) [`src/page_view.c:666`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L666) `* source is ignored (fail-visible: never invisible text from half a
     * pattern). A real text-...`
- `pv_set_container` (function) [`src/page_view.c:681`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L681) `void pv_set_container(pv_view *v, int cont_id, int cont_display,
                      int cont_g...`
- `pv_set_row_span` (function) [`src/page_view.c:696`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L696) `void pv_set_row_span(pv_view *v, int row_span)`
- `pv_set_grid_area` (function) [`src/page_view.c:700`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L700) `void pv_set_grid_area(pv_view *v, int row_start, int col_start)`
- `pv_set_grid` (function) [`src/page_view.c:707`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L707) `void pv_set_grid(pv_view *v, const int *col_w, int n, int col_span)`
- `pv_set_grid_rows` (function) [`src/page_view.c:717`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L717) `void pv_set_grid_rows(pv_view *v, int grid_rows)`
- `pv_set_cont_box` (function) [`src/page_view.c:721`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L721) `void pv_set_cont_box(pv_view *v, int cont_box_id)`
- `pv_set_flex` (function) [`src/page_view.c:725`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L725) `void pv_set_flex(pv_view *v, int flex_grow, int flex_shrink, int flex_basis,
                 int...`
- `pv_set_flex_mauto` (function) [`src/page_view.c:737`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L737) `void pv_set_flex_mauto(pv_view *v, int mauto)`
- `pv_set_cont_item` (function) [`src/page_view.c:743`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L743) `void pv_set_cont_item(pv_view *v, int cont_item)`
- `pv_set_float_w` (function) [`src/page_view.c:748`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L748) `void pv_set_float_w(pv_view *v, int float_w, int float_w_pct, int float_box)`
- `pv_set_float` (function) [`src/page_view.c:755`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L755) `void pv_set_float(pv_view *v, int float_side, int float_id, int float_clear,
                int ...`
- `pv_set_box` (function) [`src/page_view.c:777`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L777) `void pv_set_box(pv_view *v, int box_l, int box_r, int box_w,
                int box_center, int ...`
- `pv_set_box_pct` (function) [`src/page_view.c:789`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L789) `void pv_set_box_pct(pv_view *v, int box_w_pct, int box_l_pct, int box_r_pct,
                    ...`
- `pv_set_box_maxw` (function) [`src/page_view.c:800`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L800) `void pv_set_box_maxw(pv_view *v, int box_mw, int box_mw_pct)`
- `pv_set_ua_tag` (function) [`src/page_view.c:807`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L807) `void pv_set_ua_tag(pv_view *v, int ua_tag)`
- `pv_set_node_id` (function) [`src/page_view.c:813`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L813) `void pv_set_node_id(pv_view *v, dom_node_id node_id)`
- `pv_set_block_id` (function) [`src/page_view.c:818`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L818) `void pv_set_block_id(pv_view *v, int block_id)`
- `pv_set_own_box` (function) [`src/page_view.c:823`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L823) `void pv_set_own_box(pv_view *v, int box_id)`
- `pv_set_oof` (function) [`src/page_view.c:828`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L828) `void pv_set_oof(pv_view *v, int oof)`
- `pv_set_justify_self` (function) [`src/page_view.c:833`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L833) `void pv_set_justify_self(pv_view *v, int justify_self)`
- `pv_set_block_node` (function) [`src/page_view.c:838`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L838) `void pv_set_block_node(pv_view *v, dom_node_id id)`
- `pv_set_br_line` (function) [`src/page_view.c:843`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L843) `void pv_set_br_line(pv_view *v, int br_line)`
- `pv_set_input_checked` (function) [`src/page_view.c:848`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L848) `void pv_set_input_checked(pv_view *v, int checked)`
- `pv_set_input_placeholder` (function) [`src/page_view.c:853`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L853) `void pv_set_input_placeholder(pv_view *v, int ph_color)`
- `pv_svg_append_root_attrs` (function) [`src/page_view.c:858`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L858) `char *pv_svg_append_root_attrs(const char *markup, size_t len, const char *attrs,
               ...`
- `pv_placeholder_color` (function) [`src/page_view.c:887`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L887) `int pv_placeholder_color(const css_style *ph)`
- `pv_set_input_select_opts` (function) [`src/page_view.c:895`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L895) `void pv_set_input_select_opts(pv_view *v, const char *select_opts)`
- `pv_add_cont_def` (function) [`src/page_view.c:903`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L903) `pv_status pv_add_cont_def(pv_view *v, const pv_cont_def *d)`
- `pv_cont_count` (function) [`src/page_view.c:916`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L916) `size_t pv_cont_count(const pv_view *v)`
- `pv_cont_at` (function) [`src/page_view.c:920`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L920) `const pv_cont_def *pv_cont_at(const pv_view *v, size_t i)`
- `pv_add_box_def` (function) [`src/page_view.c:925`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L925) `pv_status pv_add_box_def(pv_view *v, const pv_box_def *d)`
- `pv_free` (function) [`src/page_view.c:938`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L938) `void pv_free(pv_view *v)`
- `pv_count` (function) [`src/page_view.c:956`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L956) `size_t pv_count(const pv_view *v)`
- `pv_at` (function) [`src/page_view.c:960`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L960) `const pv_run *pv_at(const pv_view *v, size_t i)`
- `pv_box_count` (function) [`src/page_view.c:965`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L965) `size_t pv_box_count(const pv_view *v)`
- `pv_box_at` (function) [`src/page_view.c:969`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L969) `const pv_box_def *pv_box_at(const pv_view *v, size_t i)`
- `node_next` (function) [`src/page_view.c:977`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L977) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- } size_t pv_box_count(const pv_view *v) { return (v != NULL) ? v->nbox : 0; } const pv_box_def *pv_box_at(const...
- `is_block_tag` (function) [`src/page_view.c:987`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L987) `static int is_block_tag(lxb_tag_id_t t)`
- `is_block_like` (function) [`src/page_view.c:1012`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1012) `static int is_block_like(lxb_tag_id_t t, css_display display)` -- An element should be treated as block-like (eligible for box registration, hbox, float) when its CSS display...
- `resolves` (function) [`src/page_view.c:1041`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1041) `* box_tree already resolves (R4/R8) had nothing to place -- every badge/close
 * button/tooltip w...`
- `is_block_like_style` (function) [`src/page_view.c:1051`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1051) `static int is_block_like_style(lxb_tag_id_t t, const css_style *cs)` -- is_block_like with the out-of-flow coercion applied.
- `generates_box` (function) [`src/page_view.c:1063`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1063) `static int generates_box(lxb_tag_id_t t, css_display display)`
- `generates_box_style` (function) [`src/page_view.c:1075`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1075) `static int generates_box_style(lxb_tag_id_t t, const css_style *cs)` -- Form controls (input/select/textarea/button) are inline-block by default but can carry author CSS like...
- `causes_block_break` (function) [`src/page_view.c:1082`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1082) `static int causes_block_break(lxb_tag_id_t t, css_display display)` -- Returns 1 when the element should cause a block break (start a new line). display:inline-block and display:inline do...
- `paints` (function) [`src/page_view.c:1091`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1091) `* for it so its box reserves space and paints (spec/page_view.md §4 "Cajas
 * vacías"). Comment a...`
- `ua_tag_of` (function) [`src/page_view.c:1116`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1116) `static bx_ua_tag ua_tag_of(lxb_tag_id_t t)` -- User-agent box identity of a block-level element, from its lexbor tag id.
- `heading_level` (function) [`src/page_view.c:1138`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1138) `static int heading_level(lxb_tag_id_t t)`
- `is_skipped_tag` (function) [`src/page_view.c:1150`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1150) `static int is_skipped_tag(lxb_tag_id_t t)`
- `node_tag` (function) [`src/page_view.c:1171`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1171) `static lxb_tag_id_t node_tag(const lxb_dom_node_t *n)`
- `content` (function) [`src/page_view.c:1176`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1176) `* a <noscript> ancestor also suppresses content (the script would run, so the * fallback is hidden);`
- `in_skipped_subtree` (function) [`src/page_view.c:1179`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1179) `static int in_skipped_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
              ...` -- Nonzero if any ancestor up to base is a non-rendered container.
- `font_color_attr` (function) [`src/page_view.c:1216`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1216) `static int font_color_attr(lxb_dom_element_t *el)`
- `bgcolor_attr` (function) [`src/page_view.c:1222`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1222) `static int bgcolor_attr(lxb_dom_element_t *el)` -- Legacy bgcolor attribute (body/table/tr/td), the background twin of <font * color>: pre-CSS sites (Hacker News'...
- `address` (function) [`src/page_view.c:1244`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1244) `* registry accepts must be one the solver can address (include/box_tree.h). */ _Static_assert(PV_MAX_BOXES <=...`
- `child` (function) [`src/page_view.c:1252`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1252) `* child (NULL = anonymous item: text directly inside the container);`
- `id` (function) [`src/page_view.c:1274`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1274) `* group id (-1 = the nearest IS the outermost: single-level float, the * painter's old path);`
- `item_ordinal` (function) [`src/page_view.c:1342`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1342) `static int item_ordinal(pv_item_track *tr, int cid, const lxb_dom_node_t *item)` -- Ordinal for a run of container `cid` whose direct-child item is `item` (NULL = * anonymous: every such run is its...
- `it` (function) [`src/page_view.c:1371`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1371) `* it (they inherit in CSS). list_style drives the <li> marker (structural);`
- `pv_content_hidden` (function) [`src/page_view.c:1375`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1375) `int pv_content_hidden(int box_hidden, int run_visibility)` -- The author text-presentation extensions struct (pv_text_ext) is public now (include/page_view.h): each field...
- `pv_text_ext_reset` (function) [`src/page_view.c:1381`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1381) `void pv_text_ext_reset(pv_text_ext *e)`
- `pv_text_ext_merge` (function) [`src/page_view.c:1407`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1407) `static void pv_text_ext_merge(pv_text_ext *e, const css_style *cs)` -- Merges one ancestor's resolved css_style into ext, nearest ancestor first (a field * already set is not overwritten...
- `css_has_hbox` (function) [`src/page_view.c:1469`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1469) `static int css_has_hbox(const css_style *cs)` -- True if the resolved style declares any HORIZONTAL box property, in either half of the <length-percentage>: `width...
- `pv_mauto_of` (function) [`src/page_view.c:1483`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1483) `static int pv_mauto_of(const css_style *cs)` -- Pre-resolves the horizontal box (px) into a run's wire fields: l/r insets = padding + non-auto margin of each side...
- `css_hbox_resolve` (function) [`src/page_view.c:1490`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1490) `static void css_hbox_resolve(const css_style *cs, pv_box_info *out)`
- `css_has_position` (function) [`src/page_view.c:1541`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1541) `static int css_has_position(const css_style *cs)` -- A real (non-static) position makes a block box-carrying too, so its position/insets/ * z-index ride the box-def tree...
- `css_has_boxdeco` (function) [`src/page_view.c:1546`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1546) `static int css_has_boxdeco(const css_style *cs)`
- `cont_def_reset` (function) [`src/page_view.c:1690`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1690) `static void cont_def_reset(pv_cont_def *d)` -- Per-container parameters + parent linkage (2026-07-31).
- `container_id` (function) [`src/page_view.c:1709`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1709) `static int container_id(pv_container_reg *reg, const lxb_dom_node_t *node)` -- d->box_id = -1; d->item_grow = -1; d->item_shrink = -1; d->item_basis = CSS_LEN_UNSET; d->item_order =...
- `annotate_flow_run` (function) [`src/page_view.c:1797`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1797) `static void annotate_flow_run(pv_view *v, pv_container_reg *reg, pv_item_track *items,
          ...` -- Stamps the last run with its element's layout annotation: container membership and item slot, flex/grid item...
- `trying` (function) [`src/page_view.c:1839`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1839) `* a real page passes without trying (slashdot's front page saturates it), and past
 * it box_reg_...`
- `box_reg_free` (function) [`src/page_view.c:1868`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1868) `static void box_reg_free(pv_box_reg *r)`
- `boxdef_from_style` (function) [`src/page_view.c:1877`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1877) `static void boxdef_from_style(pv_box_def *d, const css_style *cs)` -- Fills *d (decoration + hbox + bg; parent_id defaults to -1) from a resolved style.
- `here` (function) [`src/page_view.c:1978`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L1978) `* always 0 here (the engine sizes boxes by their content). An intrinsic * keyword on the block axis (CSS Sizing 3...`
- `glyphs` (function) [`src/page_view.c:2022`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2022) `* glyphs (the runs carry it as their fill source);`
- `box_reg_id` (function) [`src/page_view.c:2116`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2116) `static int box_reg_id(pv_box_reg *r, const lxb_dom_node_t *node, const css_style *cs,
           ...` -- Registers (or finds) the box for `node`. font_px is the element's COMPUTED font-size, needed because the user-agent...
- `pseudo_box_reg` (function) [`src/page_view.c:2145`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2145) `static int pseudo_box_reg(pv_box_reg *r, const lxb_dom_node_t *el, int which,
                   ...` -- Registers (or finds) the GENERATED box of el's ::before / ::after (which = CSS_PSEUDO_BEFORE / CSS_PSEUDO_AFTER)...
- `pseudo_generates_box` (function) [`src/page_view.c:2166`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2166) `static int pseudo_generates_box(const css_style *ps)` -- True iff a generated box paints or sizes something of its own: the same gate as any element's box, plus a declared...
- `pseudo_is_oof` (function) [`src/page_view.c:2179`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2179) `static int pseudo_is_oof(const css_style *ps)`
- `pseudo_is_block` (function) [`src/page_view.c:2183`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2183) `static int pseudo_is_block(const css_style *ps)`
- `pseudo_key` (function) [`src/page_view.c:2189`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2189) `static const void *pseudo_key(const lxb_dom_node_t *el, int which)` -- return css_has_boxdeco(ps) || ps->width > 0 || ps->pct[CSS_PCT_WIDTH] > 0 || ps->background >= 0 ||...
- `pv_ptr_hash` (function) [`src/page_view.c:2245`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2245) `static size_t pv_ptr_hash(const void *p)`
- `pv_cache_reindex` (function) [`src/page_view.c:2253`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2253) `static void pv_cache_reindex(pv_style_cache *c)`
- `pv_style_cache_init` (function) [`src/page_view.c:2263`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2263) `static int pv_style_cache_init(pv_style_cache *c)`
- `pv_style_cache_free` (function) [`src/page_view.c:2283`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2283) `static void pv_style_cache_free(pv_style_cache *c)`
- `pv_cache_find` (function) [`src/page_view.c:2298`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2298) `static long pv_cache_find(const pv_style_cache *cache, const lxb_dom_node_t *node)` -- cch_element_style(el, sheet), memoized in *cache.
- `pv_cached_font_px` (function) [`src/page_view.c:2313`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2313) `static double pv_cached_font_px(const pv_style_cache *cache, const lxb_dom_node_t *node)` -- The COMPUTED font-size memoized for `node`, or 0 when it is not in the cache (no cache, or the element's style was...
- `pv_cache_put` (function) [`src/page_view.c:2318`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2318) `static void pv_cache_put(pv_style_cache *cache, const lxb_dom_node_t *node,
                     ...`
- `pv_var_push` (function) [`src/page_view.c:2362`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2362) `static const cvr_chain *pv_var_push(pv_style_cache *cache, cvr_table *own,
                      ...` -- Takes ownership of *own (left zeroed) as a new chain node over `parent`. * Returns the node's chain, or `parent`...
- `pv_parent_element` (function) [`src/page_view.c:2383`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2383) `static lxb_dom_element_t *pv_parent_element(lxb_dom_element_t *el)` -- cache->vn = g; cache->vncap = nc; } pv_var_node *n = (pv_var_node *)calloc(1, sizeof *n); if (n == NULL) {...
- `cached_element_style` (function) [`src/page_view.c:2456`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2456) `static css_style cached_element_style(lxb_dom_element_t *el, const css_sheet *sheet,
            ...`
- `col_free_share` (function) [`src/page_view.c:2560`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2560) `static int col_free_share(const lxb_dom_node_t *el, const css_style *cs, const css_sheet *sheet, pv_style_cache...` -- box_reg_id plus the line alignment an inline-level box needs (see * pv_box_def.line_align).
- `inherited_text_color` (function) [`src/page_view.c:2566`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2566) `static int inherited_text_color(const lxb_dom_node_t *node, const css_sheet *sheet,
             ...` -- The computed `color` of an element: its own declaration, else its nearest ancestor's (`color` inherits). -1 when no...
- `box_reg_id_ex` (function) [`src/page_view.c:2577`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2577) `static int box_reg_id_ex(pv_box_reg *r, const lxb_dom_node_t *node, const css_style *cs,
        ...`
- `none` (function) [`src/page_view.c:2582`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2582) `* inherited when it declares none (every hamburger bar and divider drawn as * a coloured empty box). A box cannot...`
- `cached_pseudo_style` (function) [`src/page_view.c:2601`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2601) `static css_style cached_pseudo_style(lxb_dom_element_t *el, const css_sheet *sheet,
             ...` -- The ::before/::after generated box's style of el (spec/page_view.md "Cajas generadas"): resolved against el's...
- `subtree_is_oof` (function) [`src/page_view.c:2619`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2619) `static int subtree_is_oof(const lxb_dom_node_t *el, const css_sheet *sheet,
                     ...` -- True iff the element itself is out of flow (position:absolute/fixed) or descends from one.
- `size` (function) [`src/page_view.c:2639`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2639) `* viewBox natural size (~100px) instead of the CSS 40px, blowing up flex rows. */
static void app...`
- `css_replaced_h_fixed` (function) [`src/page_view.c:2648`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2648) `static int css_replaced_h_fixed(lxb_dom_element_t *el, const css_sheet *sheet,
                  ...` -- flat model, and auto keeps the intrinsic/attribute size (so the common `img{max-width:100%;height:auto}` rule does...
- `builder` (function) [`src/page_view.c:2666`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2666) `* unresolvable in this flat builder (no containing width in hand). box-sizing:border-box
 * (the ...`
- `css_to_fx_justify` (function) [`src/page_view.c:2695`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2695) `static int css_to_fx_justify(css_justify j)` -- Maps a css_justify (resolved by the css cascade) to a flex_layout fx_justify. * Unset / start / unknown all fall to...
- `is_bold_tag` (function) [`src/page_view.c:2714`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2714) `static int is_bold_tag(lxb_tag_id_t t)` -- Tags the user-agent sheet renders bold.
- `is_italic_tag` (function) [`src/page_view.c:2719`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2719) `static int is_italic_tag(lxb_tag_id_t t)`
- `is_inline_level_style` (function) [`src/page_view.c:2756`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2756) `static int is_inline_level_style(lxb_tag_id_t t, const css_style *cs)` -- Inline-level box (CSS 2.1 9.2.2): display inline or inline-block, or a tag the UA * sheet makes inline, and not...
- `in_mixed_line` (function) [`src/page_view.c:2764`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2764) `static int in_mixed_line(const lxb_dom_node_t *p, const css_sheet *sheet,
                       ...` -- True when `p` shares a line with inline content: a sibling that is non-blank text * or an inline-level element.
- `children_all_inline_block` (function) [`src/page_view.c:2780`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2780) `static int children_all_inline_block(const lxb_dom_node_t *p, const css_sheet *sheet,
           ...`
- `col_has_free_space` (function) [`src/page_view.c:2805`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2805) `static int col_has_free_space(const css_style *cs)` -- True iff a column can have FREE space on its main axis: a px height or a px min-height floor.
- `flex_column_flows_as_block` (function) [`src/page_view.c:2816`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2816) `static int flex_column_flows_as_block(const lxb_dom_node_t *el, const css_style *cs,
            ...` -- A flex COLUMN with the initial geometry (no reverse, no wrap, justify-content start, align-items stretch) stacks...
- `fold_column_gap` (function) [`src/page_view.c:2869`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2869) `static void fold_column_gap(const lxb_dom_node_t *el, css_style *cs,
                            ...` -- The gap of a column that flows as block (above) is the space BETWEEN its items (Flexbox 8.1), so every item but the...
- `is_layout_container` (function) [`src/page_view.c:2893`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2893) `static int is_layout_container(const lxb_dom_node_t *el, const css_style *cs,
                   ...` -- int prev = 0; for (const lxb_dom_node_t *c = el->prev; c != NULL && !prev; c = c->prev) { if (c->type !=...
- `css_has_hmargin` (function) [`src/page_view.c:2919`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2919) `static int css_has_hmargin(const css_style *cs)` -- A flex/grid ITEM: its parent element is a layout container.
- `item_sizes_itself` (function) [`src/page_view.c:2948`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2948) `static int item_sizes_itself(const lxb_dom_node_t *el, const css_style *cs,
                     ...`
- `li_is_list_item` (function) [`src/page_view.c:2964`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2964) `static int li_is_list_item(const lxb_dom_node_t *li, const css_sheet *sheet,
                    ...` -- A marker is generated by a `display:list-item` box (CSS Lists 3 3.1), which is what the UA sheet makes an <li>; an...
- `paints` (function) [`src/page_view.c:2991`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L2991) `* for it so its box reserves space and paints (spec/page_view.md §4 "Cajas vacías").
 *
 * A chil...`
- `subtree_has_own_text` (function) [`src/page_view.c:3034`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3034) `static int subtree_has_own_text(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
            ...` -- True when the subtree holds no non-blank text of its own outside skipped / hidden / closed-details subtrees...
- `element_is_content_leaf` (function) [`src/page_view.c:3054`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3054) `static int element_is_content_leaf(const lxb_dom_node_t *n, const css_sheet *sheet,
             ...`
- `resolve_context` (function) [`src/page_view.c:3077`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3077) `static void resolve_context(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
                ...`
- `outermost` (function) [`src/page_view.c:3305`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3305) `* nearest IS the outermost (single-level float, old path). */ cont->float_oid = container_id(float_reg, p);`
- `opens` (function) [`src/page_view.c:3358`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3358) `* painter applies it when the box opens (band/shared context) — seeding
             * it onto ru...`
- `css_inline_boxdeco` (function) [`src/page_view.c:3389`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3389) `css_inline_boxdeco(&cs) &&
                           !is_layout_item(p, sheet, style_cache))`
- `margins` (function) [`src/page_view.c:3429`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3429) `* margins (boxdef_from_style) and the painter applies them when
                         * it ope...`
- `container` (function) [`src/page_view.c:3551`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3551) `* membership in this container (and none in any container further out,
                 * since i...`
- `walk` (function) [`src/page_view.c:3649`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3649) `* far on this walk (they are all inside this element). */

                        /* The innermo...`
- `float` (function) [`src/page_view.c:3774`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3774) `* genuinely nested float (oid != id) takes the deferred-column path. */
    if (cont->float_oid =...`
- `sz_count` (function) [`src/page_view.c:3819`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3819) `static lxb_status_t sz_count(const lxb_char_t *data, size_t len, void *ctx)` -- Serialises an element subtree (the element itself included) into a fresh NUL-terminated buffer.
- `sz_write` (function) [`src/page_view.c:3833`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3833) `static lxb_status_t sz_write(const lxb_char_t *data, size_t len, void *ctx)`
- `serialize_subtree` (function) [`src/page_view.c:3841`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3841) `static char *serialize_subtree(const lxb_dom_node_t *n, size_t *out_len)`
- `collapse_ws` (function) [`src/page_view.c:3860`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3860) `static char *collapse_ws(const char *s, size_t n)` -- if (total == 0 || total > SV_MAX_INPUT) return NULL; char *buf = (char *)calloc(1, total + 1u); if (buf == NULL)...
- `parse_dim` (function) [`src/page_view.c:3884`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3884) `static int parse_dim(const lxb_char_t *s, size_t len)` -- Parses the leading non-negative integer of an HTML length attribute value (e.g. "640", "640px", "50%").
- `present` (function) [`src/page_view.c:3901`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3901) `* when no width descriptors are present (density-only or bare URLs). */
static void srcset_best_u...`
- `srcset_slot_width` (function) [`src/page_view.c:3996`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L3996) `static int srcset_slot_width(const lxb_char_t *sizes, size_t slen,
                              ...` -- Parses a sizes attribute ("(max-width: 600px) 100vw, 50vw") and returns the effective slot width in px for the given...
- `dimensions` (function) [`src/page_view.c:4042`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4042) `* viewport dimensions (data: inline detection, <picture> <source> scanning). */
static void srcse...`
- `find_body` (function) [`src/page_view.c:4074`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4074) `static lxb_dom_node_t *find_body(lxb_dom_node_t *root)`
- `find_root_els` (function) [`src/page_view.c:4087`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4087) `static pv_root_els find_root_els(lxb_dom_node_t *root)`
- `attributes` (function) [`src/page_view.c:4101`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4101) `* carries those attributes (spec/css.md, "Root matcher"). */
static int root_els_match(void *ctx,...`
- `string` (function) [`src/page_view.c:4112`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4112) `* Returns a heap string (caller frees) or NULL when neither carries a class —
 * NULL simply mean...`
- `forms_free` (function) [`src/page_view.c:4160`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4160) `static void forms_free(form_table *ft)`
- `ascii_ieq` (function) [`src/page_view.c:4167`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4167) `static int ascii_ieq(const char *s, const char *lit)` -- } form_rec; typedef struct form_table { form_rec *recs; size_t    count, cap; } form_table; static void...
- `attr_dup` (function) [`src/page_view.c:4179`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4179) `static char *attr_dup(lxb_dom_element_t *el, const char *name, size_t namelen)` -- Owned NUL-terminated copy of an attribute value, or NULL when the attribute is * absent.
- `forms_add` (function) [`src/page_view.c:4188`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4188) `static int forms_add(form_table *ft, const lxb_dom_node_t *node)` -- Owned NUL-terminated copy of an attribute value, or NULL when the attribute is * absent.
- `form_for` (function) [`src/page_view.c:4208`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4208) `static int form_for(const form_table *ft, const lxb_dom_node_t *n,
                    const lxb_...` -- } lxb_dom_element_t *el = lxb_dom_interface_element((lxb_dom_node_t *)node); char *method = attr_dup(el, "method"...
- `under_unrendered` (function) [`src/page_view.c:4224`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4224) `static int under_unrendered(const lxb_dom_node_t *n, const lxb_dom_node_t *el)` -- Nonzero if a descendant text node sits under a non-rendered element (a <style> or <script> nested in the collected...
- `collect_text` (function) [`src/page_view.c:4237`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4237) `static char *collect_text(const lxb_dom_node_t *el)` -- Concatenates the descendant text of el into an owned NUL-terminated string (the value of a <textarea> / the label of...
- `classify_input` (function) [`src/page_view.c:4261`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4261) `static pv_input_type classify_input(const char *type)`
- `li_ordinal` (function) [`src/page_view.c:4433`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4433) `static int li_ordinal(const lxb_dom_node_t *li)` -- 1-based position of an <li> among its <li> siblings (an <ol> counter, basic: the `start`/`value` attributes are out...
- `roman_marker` (function) [`src/page_view.c:4459`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4459) `static void roman_marker(int n, int upper, char *out, size_t cap)` -- int k = 0; if (n < 1) n = 1; while (n > 0 && k < (int)sizeof buf) { int r = (n - 1) % 26; buf[k++] = (char)((upper ?...
- `list_marker` (function) [`src/page_view.c:4484`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4484) `static void list_marker(int ordered, const lxb_dom_node_t *li, int list_style,
                  ...` -- Builds the list marker for the first run of an <li>.
- `node_table_role` (function) [`src/page_view.c:4525`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4525) `static bx_table_role node_table_role(const lxb_dom_node_t *n, const pv_flow_reg *fr)` -- The table role of an element: its computed `display` when that names one, else the role the HTML user-agent sheet...
- `nearest_table` (function) [`src/page_view.c:4543`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4543) `static const lxb_dom_node_t *nearest_table(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
 ...` -- const lxb_char_t *nm = lxb_dom_element_local_name(el, &nl); char tag[BX_TAG_NAME_MAX]; const char *tagp = NULL; if...
- `parent_is_table_internal` (function) [`src/page_view.c:4582`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4582) `static int parent_is_table_internal(const lxb_dom_node_t *n, const pv_flow_reg *fr)` -- Nonzero when n's DIRECT parent is table structure that is not a cell -- a table, a row group, a row or a column group.
- `nearest_cell` (function) [`src/page_view.c:4609`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4609) `static const lxb_dom_node_t *nearest_cell(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
  ...` -- if (s->type == LXB_DOM_NODE_TYPE_TEXT && text_node_is_blank(s)) continue; if (s->type == LXB_DOM_NODE_TYPE_ELEMENT...
- `cell_has_nested_table` (function) [`src/page_view.c:4624`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4624) `static int cell_has_nested_table(const lxb_dom_node_t *cell, const pv_flow_reg *fr)` -- Nonzero if cell has a descendant table box: it is then a structural CONTAINER, not a leaf cell.
- `next_skip` (function) [`src/page_view.c:4633`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4633) `static lxb_dom_node_t *next_skip(lxb_dom_node_t *n, const lxb_dom_node_t *root)` -- Pre-order successor that does NOT descend into n's children (used to skip an * already-decided subtree during the...
- `cell_anchors` (function) [`src/page_view.c:4644`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4644) `static const lxb_dom_node_t *cell_anchors(const lxb_dom_node_t *cell, int *count)` -- First <a href> element in the cell's subtree, with *count receiving how many * such anchors exist, capped at 2 (only...
- `links` (function) [`src/page_view.c:4662`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4662) `* its links (the Hacker News case: every story link lives inside a <td>), so the
 * caller flows ...`
- `flow_table` (function) [`src/page_view.c:4683`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4683) `static int flow_table(pv_flow_reg *fr, const lxb_dom_node_t *table)`
- `in_flow_table_cell` (function) [`src/page_view.c:4695`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4695) `static int in_flow_table_cell(const lxb_dom_node_t *cell, const lxb_dom_node_t *base,
           ...`
- `table` (function) [`src/page_view.c:4704`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4704) `* FLOW table (multi-link: walked so its links survive) do NOT suppress their
 * content -- their ...`
- `table_columns` (function) [`src/page_view.c:4722`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4722) `static int table_columns(const lxb_dom_node_t *table, const pv_flow_reg *fr)` -- Grid column count of a table: the maximum number of logical columns across all its rows, computed by summing each...
- `in_hidden_subtree` (function) [`src/page_view.c:4796`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4796) `static int in_hidden_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base,
               ...` -- Nonzero if n or any ancestor up to base has display:none (from the <style> sheet or its inline style=). display:none...
- `in_boilerplate_subtree` (function) [`src/page_view.c:4820`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4820) `static int in_boilerplate_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base)` -- Nonzero if n or any ancestor up to base is page boilerplate (<nav>/<header>/ <footer>/<aside>).
- `in_closed_details_subtree` (function) [`src/page_view.c:4835`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4835) `static int in_closed_details_subtree(const lxb_dom_node_t *n, const lxb_dom_node_t *base)` -- Nonzero if n or any ancestor up to base is inside a <details> without an `open` attribute and n is NOT inside its...
- `pv_build` (function) [`src/page_view.c:4855`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4855) `pv_status pv_build(const hp_document *doc, pv_view **out)`
- `pv_build_ex` (function) [`src/page_view.c:4859`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4859) `pv_status pv_build_ex(const hp_document *doc, int js_enabled, pv_view **out)`
- `pv_build_full` (function) [`src/page_view.c:4863`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4863) `pv_status pv_build_full(const hp_document *doc, int js_enabled, int reader,
                     ...`
- `annotate_replaced_run` (function) [`src/page_view.c:4885`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4885) `static void annotate_replaced_run(pv_view *v, pv_container_reg *reg,
                            ...` -- Attaches the layout membership a replaced run needs to take part in its surroundings: flex/grid container identity...
- `pv_root_insets` (function) [`src/page_view.c:4958`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4958) `void pv_root_insets(const css_style *body, int out[4])`
- `collect_page_css` (function) [`src/page_view.c:4968`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4968) `static char *collect_page_css(lxb_dom_node_t *root, const char *extern_css,
                     ...`
- `pv_build_styled` (function) [`src/page_view.c:4997`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L4997) `pv_status pv_build_styled(const hp_document *doc, int js_enabled, int reader,
                   ...`
- `inside` (function) [`src/page_view.c:5114`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L5114) `* page inside (the top one collapses with the first child's margin), so a * margin-only body stays box-less. */...`
- `control` (function) [`src/page_view.c:5439`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L5439) `* caret_color tints the caret of the focused control (2026-07-10). */ pv_set_text_ext(v, &ctl_ext);`
- `px` (function) [`src/page_view.c:5615`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L5615) `* the viewBox extent for intrinsic px (slashdot social-icon balloon). */
                if (iw <...`
- `height` (function) [`src/page_view.c:5696`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L5696) `* times its height (jkanime's donghuas/ovas panes). */ lxb_dom_element_t *el = lxb_dom_interface_element(n);`
- `block_id` (function) [`src/page_view.c:5830`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L5830) `* box block_id (spec/float.md §7d, slashdot rail): without an * anchor the layout layer cannot position it and it...`
- `URL` (function) [`src/page_view.c:5971`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L5971) `* path resolves it against the page URL (ln_resolve). */ lxb_dom_element_t *el = lxb_dom_interface_element(n);`
- `block` (function) [`src/page_view.c:6249`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L6249) `* block (Gecko): it never resolves as its own block here. */ int opens_line = block != n && (pending_break || block...`
- `flow` (function) [`src/page_view.c:6419`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L6419) `* it is removed from flow (CSS 2.1 9.7), so neither a block change nor * a pending break may flush the band through...`
- `engine` (function) [`src/page_view.c:6525`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L6525) `* layout engine (contiguous item gather) drops every cell onto its own row and
         * a 2-col...`
- `line` (function) [`src/page_view.c:6534`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L6534) `* to paint an empty line (Wikipedia: 412 such runs = ~11000px of blank page);`
- `pv_css_drops` (function) [`src/page_view.c:6657`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/page_view.c#L6657) `pv_status pv_css_drops(const hp_document *doc, int prefers_dark,
                       const cha...` -- Diagnostic counterpart to pv_build_styled: same document, same collected CSS text, same @media/root-scope context...

## src/pdf_export.c
Depends on: [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/pdf_export.h)
- `pe_safe_basename` (function) [`src/pdf_export.c:25`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/pdf_export.c#L25) `pe_status pe_safe_basename(const char *title, char *out, size_t outsz)`
- `pe_build_path_ext` (function) [`src/pdf_export.c:66`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/pdf_export.c#L66) `pe_status pe_build_path_ext(const char *dir, const char *title, const char *ext,
                ...`
- `pe_build_path` (function) [`src/pdf_export.c:91`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/pdf_export.c#L91) `pe_status pe_build_path(const char *dir, const char *title, char *out, size_t outsz)`
- `pe_paginate` (function) [`src/pdf_export.c:95`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/pdf_export.c#L95) `size_t pe_paginate(const double *tops, const double *heights, size_t n,
                   double...`

## src/perf_trace.c
Depends on: [`include/perf_trace.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/perf_trace.h)
- `pt_init` (function) [`src/perf_trace.c:16`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L16) `void pt_init(pt_trace *t)`
- `pt_elapsed_us` (function) [`src/perf_trace.c:21`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L21) `uint64_t pt_elapsed_us(uint64_t start_us, uint64_t end_us)`
- `pt_record` (function) [`src/perf_trace.c:26`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L26) `void pt_record(pt_trace *t, pt_stage stage, uint64_t elapsed_us)`
- `pt_count` (function) [`src/perf_trace.c:35`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L35) `size_t pt_count(const pt_trace *t, pt_stage stage)`
- `pt_last_us` (function) [`src/perf_trace.c:40`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L40) `uint64_t pt_last_us(const pt_trace *t, pt_stage stage)`
- `pt_min_us` (function) [`src/perf_trace.c:49`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L49) `uint64_t pt_min_us(const pt_trace *t, pt_stage stage)`
- `pt_max_us` (function) [`src/perf_trace.c:60`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L60) `uint64_t pt_max_us(const pt_trace *t, pt_stage stage)`
- `cmp_u64` (function) [`src/perf_trace.c:71`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L71) `static int cmp_u64(const void *a, const void *b)`
- `pt_median_us` (function) [`src/perf_trace.c:79`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L79) `uint64_t pt_median_us(const pt_trace *t, pt_stage stage)`
- `pt_stage_name` (function) [`src/perf_trace.c:89`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L89) `const char *pt_stage_name(pt_stage stage)`
- `pt_format` (function) [`src/perf_trace.c:109`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/perf_trace.c#L109) `size_t pt_format(const pt_trace *t, char *buf, size_t cap)`

## src/prefetch.c
Depends on: [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/import_map.h), [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/prefetch.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/url.h)
- `is_ws` (function) [`src/prefetch.c:26`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L26) `static int is_ws(char c)`
- `is_name_char` (function) [`src/prefetch.c:30`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L30) `static int is_name_char(char c)`
- `lower` (function) [`src/prefetch.c:35`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L35) `static int lower(int c)`
- `ci_starts` (function) [`src/prefetch.c:40`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L40) `static int ci_starts(const char *p, const char *end, const char *kw)` -- static int is_ws(char c) { return c == ' ' || c == '\t' || c == '\n' || c == '\r' || c == '\f'; } static int...
- `ci_find` (function) [`src/prefetch.c:49`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L49) `static const char *ci_find(const char *p, const char *end, const char *kw)` -- static int lower(int c) { return (c >= 'A' && c <= 'Z') ? c + ('a' - 'A') : c; } /* Case-insensitive: [p,end) starts...
- `ci_eq_span` (function) [`src/prefetch.c:58`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L58) `static int ci_eq_span(const char *s, size_t n, const char *kw)`
- `emit` (function) [`src/prefetch.c:120`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L120) `static void emit(pf_list *out, pf_kind kind, const char *val, size_t vlen)`
- `pf_scan` (function) [`src/prefetch.c:133`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L133) `int pf_scan(const char *html, size_t len, pf_list *out)`
- `pf_list_free` (function) [`src/prefetch.c:196`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L196) `void pf_list_free(pf_list *l)`
- `js_ident_ch` (function) [`src/prefetch.c:207`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L207) `static int js_ident_ch(char c)`
- `js_skip_ws` (function) [`src/prefetch.c:212`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L212) `static size_t js_skip_ws(const char *s, size_t i, size_t n)`
- `js_skip_string` (function) [`src/prefetch.c:219`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L219) `static size_t js_skip_string(const char *s, size_t i, size_t n)` -- /* --- ES module graph (spec/prefetch.md section 8) --- static int js_ident_ch(char c) { return (c >= 'a' && c <=...
- `js_take_spec` (function) [`src/prefetch.c:226`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L226) `static void js_take_spec(const char *s, size_t i, size_t n,
                         char (*out)[...` -- static size_t js_skip_ws(const char *s, size_t i, size_t n) { while (i < n && (s[i] == ' ' || s[i] == '\t' || s[i]...
- `pf_scan_imports` (function) [`src/prefetch.c:241`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L241) `size_t pf_scan_imports(const char *js, size_t len, char (*out)[PF_SPEC_MAX], size_t cap)`
- `pf_pool_add` (function) [`src/prefetch.c:288`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L288) `int pf_pool_add(pf_pool *p, const char *url)`
- `pf_is_js` (function) [`src/prefetch.c:311`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L311) `static int pf_is_js(const char *url, const char *ctype)`
- `pf_url_cb` (function) [`src/prefetch.c:319`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L319) `static int pf_url_cb(void *ctx, const char *base, const char *ref, char *out, size_t outsz)`
- `pf_url_shaped` (function) [`src/prefetch.c:324`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L324) `static int pf_url_shaped(const char *sp)`
- `pf_follow_imports` (function) [`src/prefetch.c:333`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L333) `static void pf_follow_imports(pf_pool *p, const char *base, const char *body, size_t len)` -- Queues the static imports of a fetched module body, resolved the way the module loader resolves them: through the...
- `pf_worker` (function) [`src/prefetch.c:349`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L349) `static void *pf_worker(void *arg)`
- `pf_pool_start` (function) [`src/prefetch.c:387`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L387) `int pf_pool_start(pf_pool *p, const char *const *urls, size_t nurls,
                  pf_fetch_f...`
- `pool_start` (function) [`src/prefetch.c:394`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L394) `static int pool_start(pf_pool *p, const char *const *urls, size_t nurls,
                      pf...` -- map (owned on success) is set BEFORE the threads start: they read it after a * fetch, unlocked, and it never changes...
- `pf_pool_take` (function) [`src/prefetch.c:444`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L444) `int pf_pool_take(pf_pool *p, const char *url, int *rc, int *status,
                 char **body,...`
- `pf_find_importmap` (function) [`src/prefetch.c:483`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L483) `int pf_find_importmap(const char *html, size_t len, size_t *start, size_t *n)`
- `pf_pool_start_page` (function) [`src/prefetch.c:504`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L504) `int pf_pool_start_page(pf_pool *p, const char *html, size_t len, const char *page_url,
          ...`
- `pf_pool_finish` (function) [`src/prefetch.c:540`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L540) `void pf_pool_finish(pf_pool *p)`
- `pf_pooled_fetch` (function) [`src/prefetch.c:561`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefetch.c#L561) `int pf_pooled_fetch(void *vctx, const char *method, const char *url,
                    const ch...`

## src/prefs.c
Depends on: [`include/prefs.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/prefs.h), [`include/zoom.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/zoom.h)
- `url_valid` (function) [`src/prefs.c:26`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L26) `static int url_valid(const char *url)` -- A representable URL: 1..PREFS_MAX_URL-1 bytes, no control bytes, no DEL. * Space is allowed (local paths may carry...
- `title_clean` (function) [`src/prefs.c:39`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L39) `static char *title_clean(const char *src)` -- Copies src into a fresh buffer, mapping control bytes/DEL to ' ' and truncating to PREFS_MAX_TITLE bytes on a UTF-8...
- `prefs_init` (function) [`src/prefs.c:66`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L66) `void prefs_init(prefs_state *p)`
- `prefs_free` (function) [`src/prefs.c:74`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L74) `void prefs_free(prefs_state *p)`
- `bookmark_push` (function) [`src/prefs.c:91`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L91) `static prefs_status bookmark_push(prefs_state *p, const char *url, const char *title)` -- Appends a cleaned bookmark.
- `history_push_back` (function) [`src/prefs.c:109`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L109) `static prefs_status history_push_back(prefs_state *p, const char *url)` -- Appends a history entry at the BACK preserving document order (parser path; * the API path inserts at the front).
- `prefs_bookmark_index` (function) [`src/prefs.c:125`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L125) `int prefs_bookmark_index(const prefs_state *p, const char *url)`
- `prefs_bookmark_toggle` (function) [`src/prefs.c:132`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L132) `prefs_status prefs_bookmark_toggle(prefs_state *p, const char *url,
                             ...`
- `prefs_history_add` (function) [`src/prefs.c:152`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L152) `prefs_status prefs_history_add(prefs_state *p, const char *url)`
- `prefs_format` (function) [`src/prefs.c:183`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L183) `prefs_status prefs_format(const prefs_state *p, char **out, size_t *out_len)`
- `apply_kv` (function) [`src/prefs.c:225`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L225) `static void apply_kv(prefs_state *out, const char *key, long val)` -- } for (size_t i = 0; i < p->history_len; ++i) { size_t space = cap - n; if (space == 0) break; int r = snprintf(buf...
- `prefs_parse` (function) [`src/prefs.c:241`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L241) `prefs_status prefs_parse(const char *text, size_t len, prefs_state *out)`
- `ci_eq` (function) [`src/prefs.c:300`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L300) `static int ci_eq(char a, char b)`
- `ci_starts` (function) [`src/prefs.c:306`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L306) `static int ci_starts(const char *s, const char *q)`
- `ci_contains` (function) [`src/prefs.c:314`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L314) `static int ci_contains(const char *s, const char *q)`
- `url_prefix_match` (function) [`src/prefs.c:323`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L323) `static int url_prefix_match(const char *url, const char *q)` -- Prefix match as the user types it: the raw URL, past the scheme, and past a * leading "www." ("wiki" hits...
- `sugg_push` (function) [`src/prefs.c:335`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L335) `static void sugg_push(char *out, size_t row_len, int max_rows, int *n,
                      cons...` -- Prefix match as the user types it: the raw URL, past the scheme, and past a * leading "www." ("wiki" hits...
- `prefs_suggest` (function) [`src/prefs.c:344`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L344) `int prefs_suggest(const prefs_state *p, const char *query,
                  char *out, size_t ro...`
- `sb_put` (function) [`src/prefs.c:369`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L369) `static void sb_put(sbuf *b, const char *s, size_t n)`
- `sb_str` (function) [`src/prefs.c:384`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L384) `static void sb_str(sbuf *b, const char *s)`
- `sb_esc` (function) [`src/prefs.c:387`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L387) `static void sb_esc(sbuf *b, const char *s)` -- while (nc < b->len + n + 1) nc *= 2; char *nd = (char *)realloc(b->data, nc); if (nd == NULL) { b->oom = 1; return...
- `sb_link_item` (function) [`src/prefs.c:400`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L400) `static void sb_link_item(sbuf *b, const char *url, const char *label)`
- `prefs_bookmarks_page` (function) [`src/prefs.c:408`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/prefs.c#L408) `prefs_status prefs_bookmarks_page(const prefs_state *p, char **out, size_t *out_len)`

## src/profile.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/disk_store.h), [`include/profile.h`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/include/profile.h)
- `join_path` (function) [`src/profile.c:29`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L29) `static int join_path(const profile_ctx *ctx, const char *name,
                     char *out, si...`
- `keyfile_create` (function) [`src/profile.c:36`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L36) `static profile_status keyfile_create(const char *dir, const char *path,
                         ...` -- #include <unistd.h> #include <openssl/crypto.h> #include <openssl/rand.h> #define PROFILE_KEYFILE_LEN (LS_SALT_LEN +...
- `profile_open` (function) [`src/profile.c:59`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L59) `profile_status profile_open(profile_ctx *ctx, const char *dir)`
- `map_ds` (function) [`src/profile.c:98`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L98) `static profile_status map_ds(ds_status ds)`
- `profile_load` (function) [`src/profile.c:112`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L112) `profile_status profile_load(const profile_ctx *ctx, prefs_state *out)`
- `profile_save` (function) [`src/profile.c:133`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L133) `profile_status profile_save(const profile_ctx *ctx, const prefs_state *p)`
- `profile_close` (function) [`src/profile.c:149`](https://github.com/grisuno/FreeDom/blob/e4e2185ca7bb19c8814734f14535aaba63fda4e3/src/profile.c#L149) `void profile_close(profile_ctx *ctx)`


Next: [API_p9.md](Agent-API_p9)
