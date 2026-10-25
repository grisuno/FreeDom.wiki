# API (page 8 of 11)
Previous: [API_p7.md](Agent-API_p7)

## src/hostedit.c
Depends on: [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/hostedit.h)
- `he_lower` (function) [`src/hostedit.c:12`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L12) `static char he_lower(char c)`
- `is_label_char` (function) [`src/hostedit.c:16`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L16) `static int is_label_char(char c)`
- `valid_host` (function) [`src/hostedit.c:22`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L22) `static int valid_host(const char *host, size_t n)` -- #include "hostedit.h" #include <string.h> static char he_lower(char c) { return (c >= 'A' && c <= 'Z') ?
- `he_make_line` (function) [`src/hostedit.c:41`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L41) `he_status he_make_line(const char *host, char *out, size_t cap)`
- `is_ip_token` (function) [`src/hostedit.c:67`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L67) `static int is_ip_token(const char *ts, const char *te)` -- True if the token looks like an IPv4 dotted-quad / contains only digits and dots * (matches hostblock's is_ip_token...
- `he_scan` (function) [`src/hostedit.c:80`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L80) `static int he_scan(const char *text, int (*fn)(const char *, size_t, void *), void *ctx)` -- Visits each domain token (non-comment, non-IP) of a hosts-format text in document order, calling fn(ts, tl, ctx).
- `has_host_cb` (function) [`src/hostedit.c:105`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L105) `static int has_host_cb(const char *ts, size_t tl, void *ctx)`
- `he_text_has_host` (function) [`src/hostedit.c:109`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L109) `int he_text_has_host(const char *text, const char *host)`
- `contains_ci` (function) [`src/hostedit.c:115`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L115) `static int contains_ci(const char *hs, size_t hl, const char *needle)` -- } return 0; } static int has_host_cb(const char *ts, size_t tl, void *ctx) { return token_eq_host(ts, ts + tl...
- `starts_with_ci` (function) [`src/hostedit.c:128`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L128) `static int starts_with_ci(const char *hs, size_t hl, const char *pfx)`
- `suggest_cb` (function) [`src/hostedit.c:144`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L144) `static int suggest_cb(const char *ts, size_t tl, void *vctx)`
- `he_suggest` (function) [`src/hostedit.c:164`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/hostedit.c#L164) `int he_suggest(const char *text, const char *query,
               char results[][HE_MAX_HOST + 1...`

## src/html_parse.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/dom.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/html_parse.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/util.h)
- `dup_bytes` (function) [`src/html_parse.c:27`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L27) `static char *dup_bytes(const lxb_char_t *src, size_t len)`
- `node_next` (function) [`src/html_parse.c:37`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L37) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- }; /* --- helpers --- static char *dup_bytes(const lxb_char_t *src, size_t len) { if (len == (size_t)-1) return...
- `attr_is_event_handler` (function) [`src/html_parse.c:47`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L47) `static int attr_is_event_handler(const lxb_dom_attr_t *attr)`
- `node_is_script` (function) [`src/html_parse.c:54`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L54) `static int node_is_script(const lxb_dom_node_t *node)`
- `strip_scripts` (function) [`src/html_parse.c:60`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L60) `static void strip_scripts(lxb_html_document_t *document)`
- `type_is` (function) [`src/html_parse.c:100`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L100) `static int type_is(const lxb_char_t *t, size_t len, const char *word)` -- HTML "the script element": type="module" (ASCII case-insensitive, whitespace * stripped) is an ES module; nothing...
- `type_is_module` (function) [`src/html_parse.c:117`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L117) `static int type_is_module(const lxb_char_t *t, size_t len)`
- `script_classify` (function) [`src/html_parse.c:121`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L121) `static int script_classify(const lxb_dom_node_t *n,
                           const lxb_char_t *...`
- `hp_extract_script_list` (function) [`src/html_parse.c:164`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L164) `hp_script *hp_extract_script_list(const hp_document *doc, size_t *out_count)` -- Collects each executable <script> as its own entry, in document order: inline source for classic inline scripts, the...
- `lxb_dom_element_has_attribute` (function) [`src/html_parse.c:230`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L230) `&& lxb_dom_element_has_attribute(sel, (const lxb_char_t *)"nomodule", 8);`
- `hp_free_scripts` (function) [`src/html_parse.c:238`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L238) `void hp_free_scripts(hp_script *scripts, size_t count)`
- `attr_has_token_ci` (function) [`src/html_parse.c:251`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L251) `static int attr_has_token_ci(const lxb_char_t *val, size_t vlen, const char *needle)` -- Whitespace-separated token test over a length-delimited attribute value, ASCII case-insensitive: rel="preload...
- `link_is_active_stylesheet` (function) [`src/html_parse.c:272`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L272) `static int link_is_active_stylesheet(lxb_dom_element_t *el,
                                     ...` -- An applicable stylesheet <link>: rel token "stylesheet" and not "alternate"; a non-empty href; media absent/empty or...
- `hp_extract_stylesheet_hrefs` (function) [`src/html_parse.c:294`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L294) `char **hp_extract_stylesheet_hrefs(const hp_document *doc, size_t *out_count)`
- `hp_free_stylesheet_hrefs` (function) [`src/html_parse.c:328`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L328) `void hp_free_stylesheet_hrefs(char **hrefs, size_t count)`
- `strip_event_handlers` (function) [`src/html_parse.c:334`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L334) `static void strip_event_handlers(lxb_html_document_t *document)`
- `hp_config_default` (function) [`src/html_parse.c:357`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L357) `hp_config hp_config_default(void)`
- `hp_validate_input` (function) [`src/html_parse.c:365`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L365) `hp_status hp_validate_input(const char *html, size_t len, const hp_config *cfg)`
- `hp_parse` (function) [`src/html_parse.c:375`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L375) `hp_status hp_parse(const char *html, size_t len, const hp_config *cfg, hp_document **out)`
- `hp_element_count` (function) [`src/html_parse.c:409`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L409) `size_t hp_element_count(const hp_document *doc)`
- `hp_script_count` (function) [`src/html_parse.c:419`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L419) `size_t hp_script_count(const hp_document *doc)`
- `hp_event_handler_count` (function) [`src/html_parse.c:429`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L429) `size_t hp_event_handler_count(const hp_document *doc)`
- `hp_extract_text` (function) [`src/html_parse.c:445`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L445) `char *hp_extract_text(const hp_document *doc, size_t *out_len)`
- `hp_get_title` (function) [`src/html_parse.c:464`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L464) `char *hp_get_title(const hp_document *doc, size_t *out_len)`
- `hp_free` (function) [`src/html_parse.c:479`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L479) `void hp_free(char *buf)`
- `hp_document_free` (function) [`src/html_parse.c:483`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L483) `void hp_document_free(hp_document *doc)`
- `hp_document_root` (function) [`src/html_parse.c:489`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/html_parse.c#L489) `const void *hp_document_root(const hp_document *doc)`

## src/http_cache.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/disk_store.h), [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/http_cache.h), [`include/pq_seal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/pq_seal.h)
- `days_in_month` (function) [`src/http_cache.c:39`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L39) `static int days_in_month(int y, int m)`
- `days_from_civil` (function) [`src/http_cache.c:46`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L46) `static long days_from_civil(int y, int m, int d)` -- #define HC_MAGIC      "FHC1\n" #define HC_NAME_HEX   64u #define HC_EVICT_EVERY 16u #define HC_MAX_AGE_CAP 31536000L...
- `hc_parse_http_date` (function) [`src/http_cache.c:55`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L55) `time_t hc_parse_http_date(const char *s)`
- `cc_find` (function) [`src/http_cache.c:74`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L74) `static int cc_find(const char *cc, const char *name, const char **val)` -- char mon[4] = ""; if (sscanf(c + 1, " %d %3s %d %d:%d:%d GMT", &d, mon, &y, &hh, &mm, &ss) != 6) return (time_t)-1...
- `cc_max_age` (function) [`src/http_cache.c:92`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L92) `static int cc_max_age(const char *cc, long *out)` -- while (*p == ',' || *p == ' ' || *p == '\t') ++p; const char *e = p; while (*e != '\0' && *e != ',' && *e != '=' &&...
- `hc_storable` (function) [`src/http_cache.c:107`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L107) `int hc_storable(long http_code, const hc_meta *m, size_t body_len)`
- `hc_lifetime` (function) [`src/http_cache.c:115`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L115) `long hc_lifetime(const hc_meta *m)`
- `hc_classify` (function) [`src/http_cache.c:136`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L136) `hc_class hc_classify(const hc_meta *m, time_t now)`
- `hex_of` (function) [`src/http_cache.c:155`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L155) `static void hex_of(const uint8_t *b, size_t n, char *out)`
- `entry_path` (function) [`src/http_cache.c:162`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L162) `static int entry_path(const hc_store *s, char kind, const char *partition, const char *url,
     ...` -- uint8_t    wrap[LS_KEY_LEN]; uint8_t    name_key[LS_KEY_LEN]; pqs_keys  *keys; unsigned   puts; pthread_mutex_t...
- `remove_entries` (function) [`src/http_cache.c:180`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L180) `static void remove_entries(const char *dir)`
- `write_atomic` (function) [`src/http_cache.c:192`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L192) `static int write_atomic(const char *path, const uint8_t *data, size_t len)`
- `read_file` (function) [`src/http_cache.c:208`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L208) `static uint8_t *read_file(const char *path, size_t max, size_t *len)`
- `hc_open` (function) [`src/http_cache.c:230`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L230) `hc_status hc_open(hc_store **out, const char *dir, const uint8_t wrap[LS_KEY_LEN])`
- `hc_close` (function) [`src/http_cache.c:279`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L279) `void hc_close(hc_store *s)`
- `hc_body_free` (function) [`src/http_cache.c:287`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L287) `void hc_body_free(uint8_t *body, size_t len)`
- `has_nl` (function) [`src/http_cache.c:293`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L293) `static int has_nl(const char *s)`
- `meta_ok` (function) [`src/http_cache.c:295`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L295) `static int meta_ok(const hc_meta *m)`
- `store_entry` (function) [`src/http_cache.c:302`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L302) `static hc_status store_entry(hc_store *s, const char *path, const hc_meta *m,
                   ...` -- if (body == NULL) return; OPENSSL_cleanse(body, len); free(body); } static int has_nl(const char *s) { return...
- `load_entry` (function) [`src/http_cache.c:327`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L327) `static hc_status load_entry(hc_store *s, const char *path, hc_meta *m, uint8_t **body,
          ...` -- memcpy(pt, head, (size_t)hn); if (body_len != 0) memcpy(pt + hn, body, body_len); uint8_t *blob = NULL; size_t bl =...
- `get_locked` (function) [`src/http_cache.c:385`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L385) `static hc_status get_locked(hc_store *s, const char *partition, const char *url, hc_meta *meta,
 ...`
- `evict` (function) [`src/http_cache.c:396`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L396) `static void evict(hc_store *s)` -- return rc; } static hc_status get_locked(hc_store *s, const char *partition, const char *url, hc_meta *meta, uint8_t...
- `put_locked` (function) [`src/http_cache.c:434`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L434) `static hc_status put_locked(hc_store *s, const char *partition, const char *url, const hc_meta *m...`
- `redirect_put_locked` (function) [`src/http_cache.c:446`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L446) `static hc_status redirect_put_locked(hc_store *s, const char *from, const char *to, time_t now)`
- `redirect_get_locked` (function) [`src/http_cache.c:459`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L459) `static hc_status redirect_get_locked(hc_store *s, const char *from, time_t now, char *out, size_t...`
- `hc_clear` (function) [`src/http_cache.c:473`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L473) `void hc_clear(hc_store *s)`
- `hc_get` (function) [`src/http_cache.c:480`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L480) `hc_status hc_get(hc_store *s, const char *partition, const char *url, hc_meta *meta,
            ...`
- `hc_put` (function) [`src/http_cache.c:489`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L489) `hc_status hc_put(hc_store *s, const char *partition, const char *url, const hc_meta *meta,
      ...`
- `hc_redirect_put` (function) [`src/http_cache.c:498`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L498) `hc_status hc_redirect_put(hc_store *s, const char *from, const char *to, time_t now)`
- `hc_redirect_get` (function) [`src/http_cache.c:506`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/http_cache.c#L506) `hc_status hc_redirect_get(hc_store *s, const char *from, time_t now, char *out, size_t cap)`

## src/identity.c
Depends on: [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/anti_fp.h), [`include/identity.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/identity.h)
- `is_alpha` (function) [`src/identity.c:20`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L20) `static int is_alpha(char c)`
- `is_alnum` (function) [`src/identity.c:21`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L21) `static int is_alnum(char c)`
- `idn_defaults` (function) [`src/identity.c:23`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L23) `void idn_defaults(idn_config *c)`
- `idn_is_default` (function) [`src/identity.c:29`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L29) `int idn_is_default(const idn_config *c)`
- `idn_set_user_agent` (function) [`src/identity.c:34`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L34) `int idn_set_user_agent(idn_config *c, const char *ua)`
- `tag_valid` (function) [`src/identity.c:50`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L50) `static int tag_valid(const char *s, size_t n)` -- size_t n = strlen(ua); if (n >= IDN_UA_MAX) return -1; int printable = 0; for (size_t i = 0; i < n; ++i) { unsigned...
- `idn_set_languages` (function) [`src/identity.c:63`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L63) `int idn_set_languages(idn_config *c, const char *list)`
- `idn_set_geo` (function) [`src/identity.c:91`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L91) `int idn_set_geo(idn_config *c, double lat, double lon, double accuracy_m)`
- `idn_clear_geo` (function) [`src/identity.c:103`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L103) `void idn_clear_geo(idn_config *c)`
- `idn_user_agent` (function) [`src/identity.c:109`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L109) `const char *idn_user_agent(const idn_config *c)`
- `idn_accept_language` (function) [`src/identity.c:113`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L113) `size_t idn_accept_language(const idn_config *c, char *out, size_t cap)`
- `idn_primary_language` (function) [`src/identity.c:143`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L143) `size_t idn_primary_language(const idn_config *c, char *out, size_t cap)`
- `hexval` (function) [`src/identity.c:157`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L157) `static int hexval(int ch)`
- `pct_decode` (function) [`src/identity.c:166`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L166) `static long pct_decode(const char *s, size_t n, char *out, size_t cap, int plus)` -- Decodes %XX (and '+' when plus) from [s, s+n) into out.
- `append` (function) [`src/identity.c:186`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L186) `static int append(char *buf, size_t *n, size_t cap, const char *fmt, ...)`
- `append_pct` (function) [`src/identity.c:197`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L197) `static int append_pct(char *buf, size_t *n, size_t cap, const char *s)`
- `idn_serialize` (function) [`src/identity.c:206`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L206) `size_t idn_serialize(const idn_config *c, char *out, size_t cap)`
- `parse_geo` (function) [`src/identity.c:223`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L223) `static int parse_geo(const char *s, double *lat, double *lon, double *acc)` -- if (c == NULL) return 0; size_t n = 0; if (append(out, &n, cap, "ua=") != 0 || append_pct(out, &n, cap...
- `idn_parse` (function) [`src/identity.c:236`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L236) `void idn_parse(idn_config *c, const char *text)`
- `parse_number` (function) [`src/identity.c:268`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L268) `static int parse_number(const char *s, double *out)`
- `idn_apply_query` (function) [`src/identity.c:275`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L275) `unsigned idn_apply_query(idn_config *c, const char *query)`
- `esc_append` (function) [`src/identity.c:346`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L346) `static int esc_append(char *buf, size_t *n, size_t cap, const char *s)`
- `idn_render_page` (function) [`src/identity.c:362`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/identity.c#L362) `size_t idn_render_page(const idn_config *c, char *out, size_t cap)`

## src/image_decode.c
Depends on: [`include/image_decode.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/image_decode.h)
- `exit` (function) [`src/image_decode.c:6`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L6) `* malformed stream fails closed instead of calling exit(). GIF uses an own pure-C * bounded LZW decoder (no giflib)....`
- `read_be32` (function) [`src/image_decode.c:52`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L52) `static uint32_t read_be32(const uint8_t *p)`
- `img_png_dimensions` (function) [`src/image_decode.c:57`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L57) `img_status img_png_dimensions(const uint8_t *bytes, size_t len,
                              uin...`
- `img_dimensions_ok` (function) [`src/image_decode.c:68`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L68) `int img_dimensions_ok(uint32_t w, uint32_t h)`
- `img_fit` (function) [`src/image_decode.c:76`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L76) `void img_fit(uint32_t iw, uint32_t ih, double box_w, double box_h,
             double *out_w, do...`
- `premultiply` (function) [`src/image_decode.c:90`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L90) `static void premultiply(uint8_t *data, size_t pixels)` -- void img_fit(uint32_t iw, uint32_t ih, double box_w, double box_h, double *out_w, double *out_h) { if (out_w == NULL...
- `img_decode_png` (function) [`src/image_decode.c:102`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L102) `img_status img_decode_png(const uint8_t *bytes, size_t len, img_pixels *out)`
- `jpeg_error_longjmp` (function) [`src/image_decode.c:158`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L158) `static void jpeg_error_longjmp(j_common_ptr cinfo)`
- `jpeg_silence` (function) [`src/image_decode.c:164`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L164) `static void jpeg_silence(j_common_ptr cinfo)` -- libjpeg error manager that longjmps instead of calling exit(), so a hostile JPEG * fails closed (IMG_ERR_DECODE)...
- `img_decode_jpeg` (function) [`src/image_decode.c:166`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L166) `img_status img_decode_jpeg(const uint8_t *bytes, size_t len, img_pixels *out)`
- `gr_u8` (function) [`src/image_decode.c:260`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L260) `static int gr_u8(gif_reader *r, uint8_t *out)`
- `gr_u16le` (function) [`src/image_decode.c:266`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L266) `static int gr_u16le(gif_reader *r, uint16_t *out)`
- `gr_skip` (function) [`src/image_decode.c:273`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L273) `static int gr_skip(gif_reader *r, size_t n)`
- `gr_skip_subblocks` (function) [`src/image_decode.c:280`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L280) `static int gr_skip_subblocks(gif_reader *r)` -- static int gr_u16le(gif_reader *r, uint16_t *out) { if (r->pos + 2u > r->len) return 0; out =...
- `gb_next_code` (function) [`src/image_decode.c:298`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L298) `static int gb_next_code(gif_bits *b, unsigned width, unsigned *out)`
- `gif_deinterlace_row` (function) [`src/image_decode.c:319`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L319) `static uint32_t gif_deinterlace_row(uint32_t r, uint32_t fh)` -- } uint8_t byte; if (!gr_u8(b->r, &byte)) return 0; b->block_left--; b->acc |= (uint32_t)byte << b->nbits; b->nbits...
- `gif_put_pixel` (function) [`src/image_decode.c:334`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L334) `static void gif_put_pixel(uint32_t *canvas, uint32_t cw, uint32_t ch,
                          u...` -- Writes one palette pixel into the canvas at frame-relative index i (clipped to * the canvas; transparent index ->...
- `img_decode_gif` (function) [`src/image_decode.c:354`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L354) `img_status img_decode_gif(const uint8_t *bytes, size_t len, img_pixels *out)`
- `img_decode_webp` (function) [`src/image_decode.c:520`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L520) `img_status img_decode_webp(const uint8_t *bytes, size_t len, img_pixels *out)`
- `img_decode` (function) [`src/image_decode.c:553`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L553) `img_status img_decode(const uint8_t *bytes, size_t len, img_pixels *out)`
- `img_pixels_free` (function) [`src/image_decode.c:566`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L566) `void img_pixels_free(img_pixels *p)`
- `img_format_name` (function) [`src/image_decode.c:575`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/image_decode.c#L575) `const char *img_format_name(img_format f)`

## src/import_map.c
Depends on: [`include/import_map.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/import_map.h)
- `ws` (function) [`src/import_map.c:39`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L39) `static void ws(jr *r)`
- `eat` (function) [`src/import_map.c:44`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L44) `static int eat(jr *r, char c)`
- `hex4` (function) [`src/import_map.c:50`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L50) `static int hex4(const char *s, uint32_t *out)`
- `put_utf8` (function) [`src/import_map.c:64`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L64) `static size_t put_utf8(char *o, uint32_t cp)`
- `str` (function) [`src/import_map.c:78`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L78) `static char *str(jr *r)` -- A JSON string into an owned UTF-8 buffer (escapes decoded; a lone surrogate or a * raw control character is malformed).
- `skip` (function) [`src/import_map.c:128`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L128) `static void skip(jr *r, int depth)` -- } n += put_utf8(o + n, cp);   /* <= the 6/12 escape bytes it replaces break; } default: goto fail; } } fail...
- `url_like` (function) [`src/import_map.c:156`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L156) `static int url_like(const char *s)`
- `dup_s` (function) [`src/import_map.c:168`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L168) `static char *dup_s(const char *s)`
- `clear` (function) [`src/import_map.c:175`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L175) `static void clear(im_map *m)`
- `add` (function) [`src/import_map.c:185`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L185) `static int add(im_map *m, int scope, const char *key, const char *addr, const char *doc_url,
    ...` -- if (d != NULL) memcpy(d, s, n + 1); return d; } static void clear(im_map *m) { for (size_t i = 0; i < m->n; ++i) {...
- `specifier_map` (function) [`src/import_map.c:209`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L209) `static void specifier_map(jr *r, im_map *m, int scope, const char *doc_url,
                     ...` -- if (m->n == m->cap) { size_t nc = m->cap ? m->cap * 2 : 16; im_entry *g = (im_entry *)realloc(m->e, nc * sizeof *g)...
- `im_parse` (function) [`src/import_map.c:225`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L225) `im_map *im_parse(const char *json, size_t len, const char *doc_url, im_url_fn resolve, void *ctx)`
- `match` (function) [`src/import_map.c:272`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L272) `static int match(const im_map *m, int scope, const char *key, char *out, size_t outsz)` -- WHATWG "resolve an imports match" within one specifier map (scope).
- `im_resolve` (function) [`src/import_map.c:301`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L301) `int im_resolve(const im_map *m, const char *base, const char *specifier,
               im_url_fn...`
- `im_count` (function) [`src/import_map.c:339`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L339) `size_t im_count(const im_map *m)`
- `im_free` (function) [`src/import_map.c:343`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/import_map.c#L343) `void im_free(im_map *m)`

## src/interp.c
Depends on: [`include/interp.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/interp.h)
- `sample_bezier_x` (function) [`src/interp.c:18`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L18) `static double sample_bezier_x(double t, double cx1, double cx2)`
- `sample_bezier_dx` (function) [`src/interp.c:23`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L23) `static double sample_bezier_dx(double t, double cx1, double cx2)`
- `sample_bezier_y` (function) [`src/interp.c:29`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L29) `static double sample_bezier_y(double t, double cy1, double cy2)`
- `solve_bezier_t` (function) [`src/interp.c:35`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L35) `static double solve_bezier_t(double x, double cx1, double cx2)` -- } static double sample_bezier_dx(double t, double cx1, double cx2) { return 3.0 * cx1 * (1.0 - 4.0 * t + 3.0 * t *...
- `ip_ease` (function) [`src/interp.c:55`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L55) `double ip_ease(double t, const ip_ease_fn *fn)`
- `ip_ease` (function) [`src/interp.c:64`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L64) `case IP_EASE_EASE:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_ease` (function) [`src/interp.c:70`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L70) `case IP_EASE_EASE_IN:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_ease` (function) [`src/interp.c:76`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L76) `case IP_EASE_EASE_OUT:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_ease` (function) [`src/interp.c:82`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L82) `case IP_EASE_EASE_IN_OUT:
        return ip_ease(t, &(ip_ease_fn)`
- `ip_lerp` (function) [`src/interp.c:134`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L134) `double ip_lerp(double a, double b, double t)`
- `ip_lerp_color` (function) [`src/interp.c:139`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L139) `uint32_t ip_lerp_color(uint32_t c1, uint32_t c2, double t)`
- `ip_interp` (function) [`src/interp.c:162`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L162) `double ip_interp(ip_val_kind kind, double a, double b, double t)`
- `ip_kf_interp` (function) [`src/interp.c:175`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L175) `double ip_kf_interp(ip_val_kind val_kind, const ip_keyframe *kf,
                    int n_kf, do...`
- `ip_anim_init` (function) [`src/interp.c:196`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L196) `void ip_anim_init(ip_anim *a, ip_val_kind vk, const ip_ease_fn *ease,
                  const ip_...`
- `anim_effective_dir_for` (function) [`src/interp.c:222`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L222) `static int anim_effective_dir_for(const ip_anim *a, int iter)`
- `anim_effective_dir` (function) [`src/interp.c:232`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L232) `static int anim_effective_dir(const ip_anim *a)`
- `ip_anim_tick` (function) [`src/interp.c:236`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L236) `int ip_anim_tick(ip_anim *a, double dt_ms)`
- `ip_anim_current` (function) [`src/interp.c:282`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L282) `double ip_anim_current(const ip_anim *a)`
- `ip_anim_done` (function) [`src/interp.c:320`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/interp.c#L320) `int ip_anim_done(const ip_anim *a)`

## src/js_custom_elements.c
Depends on: [`src/js_custom_elements.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_custom_elements.h)
- `jdce_install` (function) [`src/js_custom_elements.c:183`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_custom_elements.c#L183) `int jdce_install(JSContext *ctx)`

## src/js_custom_elements.h
Imported by: [`src/js_custom_elements.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_custom_elements.c), [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c)
- `jdce_install` (function) [`src/js_custom_elements.h:9`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_custom_elements.h#L9) `int jdce_install(JSContext *ctx);`

## src/js_dom.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h), [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/web_storage.h), [`src/js_custom_elements.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_custom_elements.h), [`src/js_dom_ext.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h), [`src/js_location_internal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location_internal.h)
- `jd_opaque_get` (function) [`src/js_dom.c:27`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L27) `jd_opaque *jd_opaque_get(JSContext *ctx)`
- `jd_idx` (function) [`src/js_dom.c:31`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L31) `dom_index *jd_idx(JSContext *ctx)`
- `jd_handle` (function) [`src/js_dom.c:40`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L40) `int jd_handle(JSContext *ctx, JSValueConst v, dom_node_id *out)` -- Coerces a JS argument to a node handle.
- `jd_handle_or_null` (function) [`src/js_dom.c:47`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L47) `JSValue jd_handle_or_null(JSContext *ctx, dom_node_id h)`
- `m_node_count` (function) [`src/js_dom.c:53`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L53) `static JSValue m_node_count(JSContext *ctx, JSValueConst this_val,
                            in...`
- `m_get_element_by_id` (function) [`src/js_dom.c:59`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L59) `static JSValue m_get_element_by_id(JSContext *ctx, JSValueConst this_val,
                       ...`
- `jd_query_list` (function) [`src/js_dom.c:70`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L70) `static JSValue jd_query_list(JSContext *ctx, JSValueConst arg, int by_class)` -- return JS_NewInt64(ctx, (int64_t)dom_node_count(jd_idx(ctx))); } static JSValue m_get_element_by_id(JSContext *ctx...
- `m_get_by_tag` (function) [`src/js_dom.c:100`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L100) `static JSValue m_get_by_tag(JSContext *ctx, JSValueConst this_val,
                            in...`
- `m_get_by_class` (function) [`src/js_dom.c:106`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L106) `static JSValue m_get_by_class(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_tag_name` (function) [`src/js_dom.c:112`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L112) `static JSValue m_tag_name(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_get_attribute` (function) [`src/js_dom.c:122`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L122) `static JSValue m_get_attribute(JSContext *ctx, JSValueConst this_val,
                           ...`
- `m_parent` (function) [`src/js_dom.c:135`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L135) `static JSValue m_parent(JSContext *ctx, JSValueConst this_val,
                        int argc, ...`
- `m_first_child` (function) [`src/js_dom.c:143`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L143) `static JSValue m_first_child(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_node_kind` (function) [`src/js_dom.c:152`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L152) `static JSValue m_node_kind(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom_node_id h; if (jd_handle(ctx, argv[0], &h) < 0) return JS_EXCEPTION; return jd_handle_or_null(ctx...
- `m_child_node` (function) [`src/js_dom.c:159`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L159) `static JSValue m_child_node(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `m_sibling_node` (function) [`src/js_dom.c:166`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L166) `static JSValue m_sibling_node(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)`
- `m_create_char` (function) [`src/js_dom.c:174`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L174) `static JSValue m_create_char(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- (void)this_val; (void)argc; dom_node_id h; if (jd_handle(ctx, argv[0], &h) < 0) return JS_EXCEPTION; return...
- `m_next_sibling` (function) [`src/js_dom.c:188`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L188) `static JSValue m_next_sibling(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_precedes` (function) [`src/js_dom.c:196`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L196) `static JSValue m_precedes(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_text_content` (function) [`src/js_dom.c:207`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L207) `static JSValue m_text_content(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_set_text` (function) [`src/js_dom.c:217`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L217) `static JSValue m_set_text(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_get_title` (function) [`src/js_dom.c:231`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L231) `static JSValue m_get_title(JSContext *ctx, JSValueConst this_val,
                           int ...`
- `m_set_title` (function) [`src/js_dom.c:239`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L239) `static JSValue m_set_title(JSContext *ctx, JSValueConst this_val,
                           int ...`
- `m_create_element` (function) [`src/js_dom.c:252`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L252) `static JSValue m_create_element(JSContext *ctx, JSValueConst this_val,
                          ...`
- `m_append_child` (function) [`src/js_dom.c:264`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L264) `static JSValue m_append_child(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_move_children` (function) [`src/js_dom.c:275`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L275) `static JSValue m_move_children(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom.moveChildren(src, parent, where, ref|null): every child node of src (text * included) into parent at where (0...
- `m_clone_node` (function) [`src/js_dom.c:289`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L289) `static JSValue m_clone_node(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- static JSValue m_move_children(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv) {...
- `m_insert_before` (function) [`src/js_dom.c:299`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L299) `static JSValue m_insert_before(JSContext *ctx, JSValueConst this_val,
                           ...` -- return JS_NewBool(ctx, dom_move_children(jd_idx(ctx), src, parent, (dom_place)where, ref) == DOM_OK); } /*...
- `m_remove_child` (function) [`src/js_dom.c:311`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L311) `static JSValue m_remove_child(JSContext *ctx, JSValueConst this_val,
                            ...`
- `m_set_attribute` (function) [`src/js_dom.c:320`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L320) `static JSValue m_set_attribute(JSContext *ctx, JSValueConst this_val,
                           ...`
- `m_remove_attribute` (function) [`src/js_dom.c:336`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L336) `static JSValue m_remove_attribute(JSContext *ctx, JSValueConst this_val,
                        ...`
- `m_set_inner_html` (function) [`src/js_dom.c:348`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L348) `static JSValue m_set_inner_html(JSContext *ctx, JSValueConst this_val,
                          ...`
- `m_get_inner_html` (function) [`src/js_dom.c:364`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L364) `static JSValue m_get_inner_html(JSContext *ctx, JSValueConst this_val,
                          ...` -- innerHTML getter (2026-07-11): serializes the node's children (bounded in dom.c; * over-cap or invalid handle yields...
- `m_rect` (function) [`src/js_dom.c:397`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L397) `static JSValue m_rect(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom.rect(h): [x, y, w, h] of h in document coordinates from the installed * layout geometry, or null (no table, or...
- `m_computed` (function) [`src/js_dom.c:418`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L418) `static JSValue m_computed(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom.computed(h, prop): the cascade's computed value of `prop` (kebab-case) for h as a string, "" for an unknown...
- `m_query_selector` (function) [`src/js_dom.c:463`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L463) `static JSValue m_query_selector(JSContext *ctx, JSValueConst this_val,
                          ...` -- return a; } /* --- install --- typedef struct jd_method { const char *name; JSCFunction *fn; int          nargs; }...
- `m_query_selector_all` (function) [`src/js_dom.c:478`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L478) `static JSValue m_query_selector_all(JSContext *ctx, JSValueConst this_val,
                      ...` -- int argc, JSValueConst *argv) { (void)this_val; (void)argc; dom_node_id root; if (jd_handle(ctx, argv[0], &root) <...
- `m_matches` (function) [`src/js_dom.c:512`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L512) `static JSValue m_matches(JSContext *ctx, JSValueConst this_val,
                         int argc...`
- `m_closest` (function) [`src/js_dom.c:524`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L524) `static JSValue m_closest(JSContext *ctx, JSValueConst this_val,
                         int argc...`
- `m_attr_names` (function) [`src/js_dom.c:536`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L536) `static JSValue m_attr_names(JSContext *ctx, JSValueConst this_val,
                            in...`
- `jd_is_mutator` (function) [`src/js_dom.c:603`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L603) `static int jd_is_mutator(const char *name)`
- `jd_freeze_mutators` (function) [`src/js_dom.c:609`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L609) `static int jd_freeze_mutators(JSContext *jsctx)`
- `table` (function) [`src/js_dom.c:639`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L639) `* a table (dom.viewport() non-null);`
- `attrNames` (function) [`src/js_dom.c:680`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L680) `* native attrNames(). jQuery's feature detection reads attrs[name].expando, so
     * a missing '...`
- `scripts` (function) [`src/js_dom.c:852`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L852) `* player scripts (canPlayType feature-detection, play/pause, muted/loop * reflection, buffered ranges) run without...`
- `enough` (function) [`src/js_dom.c:1025`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1025) `* enough (cloneNode/lastChild/removeChild/insertBefore) that library feature * detection does not throw: jQuery...`
- `ms` (function) [`src/js_dom.c:1196`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1196) `* due is the remaining virtual ms (the trusted parent advances the clock via * OP_TICK -> __tickTimers(elapsed);`
- `empty` (function) [`src/js_dom.c:1385`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1385) `* inert: DOM interface constructors are empty (instanceof yields false, harmless);`
- `geometry` (function) [`src/js_dom.c:1387`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1387) `* constant geometry (zero real leak);`
- `size` (function) [`src/js_dom.c:1390`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1390) `* the viewport reads a fixed normalized size (matches the 1920 width * anti_fp uses for @media, not the real window);`
- `js_env` (function) [`src/js_dom.c:1393`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1393) `* are owned by js_env (anti_fp) and are NOT redefined here. Runs after the
 * document shim (uses...`
- `jd_install` (function) [`src/js_dom.c:1928`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L1928) `jd_status jd_install(js_context *ctx, dom_index *idx, jd_opaque *opaque)`
- `jd_flush_custom_elements` (function) [`src/js_dom.c:2010`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2010) `void jd_flush_custom_elements(js_context *ctx)`
- `fails` (function) [`src/js_dom.c:2024`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2024) `* cap is reached or an allocation fails (caller stops), else 0. */
static int cb_append(char **bu...`
- `jd_install_console` (function) [`src/js_dom.c:2138`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2138) `jd_status jd_install_console(js_context *ctx, fb_buffer *log)`
- `jd_set_cookies` (function) [`src/js_dom.c:2175`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2175) `jd_status jd_set_cookies(js_context *ctx, const char *cookies)`
- `jd_get_cookies` (function) [`src/js_dom.c:2195`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2195) `int jd_get_cookies(js_context *ctx, char *buf, size_t bufsz)`
- `jd_set_computed` (function) [`src/js_dom.c:2218`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2218) `jd_status jd_set_computed(js_context *ctx, jd_computed_fn fn, void *fn_ctx)`
- `jd_set_geometry` (function) [`src/js_dom.c:2229`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c#L2229) `jd_status jd_set_geometry(js_context *ctx, const jg_table *geom)`

## src/js_dom_ext.c
Depends on: [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h), [`src/js_dom_ext.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.h)
- `identity` (function) [`src/js_dom_ext.c:102`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L102) `* identity (host/shadowRoot/mode preserved) but every mutation ALSO mirrors * into the host's light DOM via dom.*...`
- `registration` (function) [`src/js_dom_ext.c:385`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L385) `* registration (options, attributeFilter, subtree) and delivered in one microtask. An
 * observer...`
- `run` (function) [`src/js_dom_ext.c:1135`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L1135) `static int run(JSContext *ctx, const char *src, size_t len, const char *name)`
- `jdx_install` (function) [`src/js_dom_ext.c:1200`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L1200) `int jdx_install(JSContext *ctx)`
- `jd_install_repl_api` (function) [`src/js_dom_ext.c:1209`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L1209) `jd_status jd_install_repl_api(js_context *ctx)`
- `jd_set_repl_css` (function) [`src/js_dom_ext.c:1217`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L1217) `jd_status jd_set_repl_css(js_context *ctx, const char *css, size_t len)`
- `jd_install_geolocation` (function) [`src/js_dom_ext.c:1230`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L1230) `jd_status jd_install_geolocation(js_context *ctx, double lat, double lon, double accuracy_m)`
- `jd_install_indexeddb` (function) [`src/js_dom_ext.c:1249`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c#L1249) `jd_status jd_install_indexeddb(js_context *ctx)`

## src/js_dom_ext.h
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c), [`src/js_dom_ext.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.c)
- `jdx_install` (function) [`src/js_dom_ext.h:10`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_ext.h#L10) `int jdx_install(JSContext *ctx);`

## src/js_dom_internal.h
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/dom.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h)
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c), [`src/js_embed.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_embed.c), [`src/js_events.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c), [`src/js_fetch.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c)
- `jd_opaque_get` (function) [`src/js_dom_internal.h:11`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h#L11) `jd_opaque *jd_opaque_get(JSContext *ctx);`
- `jd_idx` (function) [`src/js_dom_internal.h:12`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h#L12) `dom_index *jd_idx(JSContext *ctx);`
- `jd_handle` (function) [`src/js_dom_internal.h:14`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h#L14) `int jd_handle(JSContext *ctx, JSValueConst v, dom_node_id *out);` -- Private to the js_dom family (js_dom.c, js_fetch.c, js_events.c, js_embed.c): * the context accessors every native...

## src/js_embed.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h)
- `try_create_iframe_from_script` (function) [`src/js_embed.c:86`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_embed.c#L86) `static int try_create_iframe_from_script(dom_index *idx,
                                        ...` -- Scans an inline script body for `video[N]` or `video_data` assignment and extracts the first usable iframe src.
- `jd_video_from_scripts` (function) [`src/js_embed.c:203`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_embed.c#L203) `size_t jd_video_from_scripts(dom_index *idx, const char *const *script_texts,
                   ...`
- `jd_inject_video_shim` (function) [`src/js_embed.c:242`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_embed.c#L242) `jd_status jd_inject_video_shim(js_context *ctx)`
- `scan_video_url` (function) [`src/js_embed.c:256`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_embed.c#L256) `static int scan_video_url(const char *body, size_t blen,
                           char *out, si...` -- Scans a body buffer for `.m3u8` (HLS) or `.mp4` (progressive) video URLs.
- `jd_process_iframes` (function) [`src/js_embed.c:294`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_embed.c#L294) `void jd_process_iframes(js_context *ctx, dom_index *idx,
                        jd_fetch_fn fn, ...`

## src/js_env.c
Depends on: [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/anti_fp.h), [`include/js_env.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_env.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h)
- `primitives` (function) [`src/js_env.c:6`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L6) `* the pure anti_fp primitives (one audited source of normalized constants);`
- `wall_clock_ms` (function) [`src/js_env.c:35`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L35) `static uint64_t wall_clock_ms(void)`
- `monotonic_ms` (function) [`src/js_env.c:41`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L41) `static double monotonic_ms(void)`
- `m_date_now` (function) [`src/js_env.c:49`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L49) `static JSValue m_date_now(JSContext *ctx, JSValueConst this_val,
                          int ar...`
- `m_perf_now` (function) [`src/js_env.c:57`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L57) `static JSValue m_perf_now(JSContext *ctx, JSValueConst this_val,
                          int ar...` -- performance.now: coarsened elapsed since the origin bound at install time, so * it never leaks the host uptime.
- `m_empty_array` (function) [`src/js_env.c:77`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L77) `static JSValue m_empty_array(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_get_random_values` (function) [`src/js_env.c:85`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L85) `static JSValue m_get_random_values(JSContext *ctx, JSValueConst this_val,
                       ...`
- `m_random_uuid` (function) [`src/js_env.c:125`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L125) `static JSValue m_random_uuid(JSContext *ctx, JSValueConst this_val,
                             ...`
- `m_subtle_null` (function) [`src/js_env.c:142`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L142) `static JSValue m_subtle_null(JSContext *ctx, JSValueConst this_val,
                             ...`
- `def_val` (function) [`src/js_env.c:153`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L153) `static int def_val(JSContext *ctx, JSValueConst obj, const char *name, JSValue v)` -- Always takes ownership of v: JS_DefinePropertyValueStr consumes it (freeing it even when the define fails).
- `def_str` (function) [`src/js_env.c:159`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L159) `static int def_str(JSContext *ctx, JSValueConst obj, const char *name, const char *s)`
- `def_int` (function) [`src/js_env.c:163`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L163) `static int def_int(JSContext *ctx, JSValueConst obj, const char *name, int32_t n)`
- `def_fn` (function) [`src/js_env.c:167`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L167) `static int def_fn(JSContext *ctx, JSValueConst obj, const char *name,
                  JSCFuncti...`
- `build_languages` (function) [`src/js_env.c:174`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L174) `static JSValue build_languages(JSContext *ctx, const char *langs)` -- navigator.languages: a sealed array built by splitting fp_accept_language() * (e.g. "en-US,en") on commas.
- `build_navigator` (function) [`src/js_env.c:197`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L197) `static int build_navigator(JSContext *ctx, JSValueConst global, const char *ua_override,
        ...`
- `methods` (function) [`src/js_env.c:201`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L201) `* capability methods (sendBeacon, spec/js_dom.md 7h) without touching any * fingerprintable field. An untrusted...`
- `build_screen` (function) [`src/js_env.c:309`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L309) `static int build_screen(JSContext *ctx, JSValueConst global, int w, int h)`
- `build_crypto` (function) [`src/js_env.c:353`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L353) `static int build_crypto(JSContext *ctx, JSValueConst global)`
- `build_perf_timing` (function) [`src/js_env.c:381`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L381) `static int build_perf_timing(JSContext *ctx, JSValueConst perf)`
- `build_perf_navigation` (function) [`src/js_env.c:395`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L395) `static int build_perf_navigation(JSContext *ctx, JSValueConst perf)`
- `build_performance` (function) [`src/js_env.c:407`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L407) `static int build_performance(JSContext *ctx, JSValueConst global)`
- `override_date_now` (function) [`src/js_env.c:439`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L439) `static int override_date_now(JSContext *ctx, JSValueConst global)` -- Replaces the built-in Date.now with the coarsened version, non-writable and * non-configurable so a script cannot...
- `make_readback` (function) [`src/js_env.c:483`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L483) `static JSValue make_readback(JSContext *ctx, uint64_t key)`
- `build_readback_obj` (function) [`src/js_env.c:491`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L491) `static int build_readback_obj(JSContext *ctx, JSValueConst global,
                              ...`
- `je_install` (function) [`src/js_env.c:504`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L504) `je_status je_install(js_context *ctx, int screen_w, int screen_h)`
- `je_install_identity` (function) [`src/js_env.c:508`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L508) `je_status je_install_identity(js_context *ctx, int screen_w, int screen_h,
                      ...`
- `je_install_canvas` (function) [`src/js_env.c:528`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_env.c#L528) `je_status je_install_canvas(js_context *ctx, uint64_t readback_key)`

## src/js_events.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h)
- `jd_click_state_new` (function) [`src/js_events.c:29`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L29) `jd_click_state *jd_click_state_new(void)`
- `jd_click_state_free` (function) [`src/js_events.c:34`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L34) `void jd_click_state_free(jd_click_state *s)`
- `jd_install_events` (function) [`src/js_events.c:38`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L38) `jd_status jd_install_events(js_context *ctx, jd_click_state *state)`
- `jd_eval_default_action` (function) [`src/js_events.c:52`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L52) `static int jd_eval_default_action(JSContext *jsctx, const char *src, size_t n,
                  ...` -- Runs one engine event-dispatch expression and maps its result to the C contract: 1 = default action proceeds, 0 = a...
- `jd_fire_click` (function) [`src/js_events.c:66`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L66) `int jd_fire_click(js_context *ctx, dom_node_id node_id)`
- `jd_fire_submit` (function) [`src/js_events.c:78`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L78) `int jd_fire_submit(js_context *ctx, dom_node_id form_node_id)` -- Fires the submit event for form_node_id.
- `jd_escape_js_str` (function) [`src/js_events.c:91`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L91) `static size_t jd_escape_js_str(const char *src, char *dst, size_t dstsz)` -- Escapes a string for safe interpolation into JS double-quoted string literal: replaces backslash with \\ and...
- `jd_fire_mouse_event` (function) [`src/js_events.c:163`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_events.c#L163) `int jd_fire_mouse_event(js_context *ctx, dom_node_id node_id,
                        const char ...`

## src/js_fetch.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/dom.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/freebug.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/html_parse.h), [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h), [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h), [`src/js_dom_internal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom_internal.h)
- `jd_pack_ptr` (function) [`src/js_fetch.c:28`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c#L28) `static void jd_pack_ptr(JSContext *ctx, JSValue *out2, const void *p)` -- Carry the host fetch fn + its ctx as a function's closure data, each split into 32-bit halves (no assumption about...
- `jd_unpack_ptr` (function) [`src/js_fetch.c:33`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c#L33) `static void *jd_unpack_ptr(JSContext *ctx, JSValueConst lo, JSValueConst hi)`
- `m_host_fetch` (function) [`src/js_fetch.c:46`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c#L46) `static JSValue m_host_fetch(JSContext *ctx, JSValueConst this_val,
                            in...` -- __hostFetch(method, url, body) -> { status, body, contentType }.
- `send` (function) [`src/js_fetch.c:92`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c#L92) `* callbacks fire right after send();`
- `task` (function) [`src/js_fetch.c:188`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c#L188) `* current task (the page never waits on it);`
- `jd_install_xhr` (function) [`src/js_fetch.c:212`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_fetch.c#L212) `jd_status jd_install_xhr(js_context *ctx, jd_fetch_fn fn, void *fetch_ctx)`

## src/js_geom.c
Depends on: [`include/js_geom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_geom.h)
- `jg_init` (function) [`src/js_geom.c:17`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L17) `void jg_init(jg_table *t)`
- `jg_free` (function) [`src/js_geom.c:21`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L21) `void jg_free(jg_table *t)`
- `clamp_coord` (function) [`src/js_geom.c:27`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L27) `static int32_t clamp_coord(double v, double lo)`
- `grow` (function) [`src/js_geom.c:33`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L33) `static int grow(jg_table *t)`
- `push` (function) [`src/js_geom.c:45`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L45) `static int push(jg_table *t, dom_node_id node, int32_t x, int32_t y, int32_t w, int32_t h)`
- `jg_add` (function) [`src/js_geom.c:52`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L52) `int jg_add(jg_table *t, dom_node_id node, double x, double y, double w, double h)`
- `unite` (function) [`src/js_geom.c:63`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L63) `static int unite(jg_rect *a, const jg_rect *b)` -- Bounding box of a and b into a; returns 1 if a changed.
- `cmp_node` (function) [`src/js_geom.c:78`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L78) `static int cmp_node(const void *pa, const void *pb)`
- `jg_finish` (function) [`src/js_geom.c:83`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L83) `int jg_finish(jg_table *t)`
- `jg_find` (function) [`src/js_geom.c:96`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L96) `const jg_rect *jg_find(const jg_table *t, dom_node_id node)`
- `slot_of` (function) [`src/js_geom.c:102`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L102) `static uint32_t slot_of(dom_node_id n)`
- `index_of` (function) [`src/js_geom.c:109`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L109) `static size_t index_of(jg_table *t, uint32_t *slots, dom_node_id node, const jg_rect *seed,
     ...` -- Index of node in t->r via the local hash, inserting an empty-at-rect entry * (a copy of seed) when absent.
- `jg_aggregate` (function) [`src/js_geom.c:124`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L124) `int jg_aggregate(jg_table *t, dom_node_id (*parent)(void *ctx, dom_node_id node), void *ctx)`
- `jg_wire_len` (function) [`src/js_geom.c:163`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L163) `size_t jg_wire_len(const jg_table *t)`
- `jg_encode` (function) [`src/js_geom.c:167`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L167) `int jg_encode(const jg_table *t, int32_t *out, size_t cap)`
- `in_range` (function) [`src/js_geom.c:182`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L182) `static int in_range(int32_t v, int32_t lo)`
- `jg_decode` (function) [`src/js_geom.c:186`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L186) `int jg_decode(const int32_t *in, size_t n, jg_table *out)`
- `fnv` (function) [`src/js_geom.c:212`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L212) `static uint64_t fnv(uint64_t h, int32_t v)`
- `jg_hash` (function) [`src/js_geom.c:221`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_geom.c#L221) `uint64_t jg_hash(const jg_table *t)`

## src/js_location.c
Depends on: [`include/js_dom.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_dom.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/url.h), [`src/js_location_internal.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location_internal.h)
- `jd_lp_set` (function) [`src/js_location.c:24`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c#L24) `static void jd_lp_set(JSContext *ctx, JSValue obj, const char *name,
                      const ...` -- Defines a string property on the __locParts data object from a (ptr,len) span. * The span is copied into an engine...
- `jl_m_hist_target` (function) [`src/js_location.c:35`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c#L35) `JSValue jl_m_hist_target(JSContext *ctx, JSValueConst this_val, int argc, JSValueConst *argv)` -- dom.histTarget(base, ref): the same-origin target of history.pushState/replaceState (url_history_target) as a...
- `jd_set_location` (function) [`src/js_location.c:139`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c#L139) `jd_status jd_set_location(js_context *ctx, const char *href, const url_parts *parts)`
- `jd_take_nav_request` (function) [`src/js_location.c:173`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c#L173) `int jd_take_nav_request(js_context *ctx, char *buf, size_t bufsz, int *replace)`
- `jd_take_history` (function) [`src/js_location.c:219`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c#L219) `char *jd_take_history(js_context *ctx, int *go)`
- `jd_pop_state` (function) [`src/js_location.c:250`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c#L250) `int jd_pop_state(js_context *ctx, int index)`

## src/js_location_internal.h
Imported by: [`src/js_dom.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_dom.c), [`src/js_location.c`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location.c)
- `header` (function) [`src/js_location_internal.h:6`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_location_internal.h#L6) `* stay out of every public header (include/ never sees quickjs.h). */ #include "quickjs.h" JSValue...`

## src/js_policy.c
Depends on: [`include/js_policy.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_policy.h)
- `eq_ci` (function) [`src/js_policy.c:12`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_policy.c#L12) `static int eq_ci(const char *a, const char *b)` -- js_policy — implementation: pure per-host JavaScript policy decision.
- `jsp_enabled` (function) [`src/js_policy.c:22`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_policy.c#L22) `bool jsp_enabled(jsp_mode mode, int host_allowlisted)`
- `jsp_trusted` (function) [`src/js_policy.c:31`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_policy.c#L31) `bool jsp_trusted(bool js_enabled, int host_allowlisted)`
- `jsp_present_trusted` (function) [`src/js_policy.c:35`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_policy.c#L35) `bool jsp_present_trusted(int host_allowlisted)`
- `jsp_mode_from_str` (function) [`src/js_policy.c:39`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_policy.c#L39) `jsp_mode jsp_mode_from_str(const char *s)`
- `jsp_mode_str` (function) [`src/js_policy.c:51`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_policy.c#L51) `const char *jsp_mode_str(jsp_mode mode)`

## src/js_sandbox.c
Depends on: [`include/js_sandbox.h`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/include/js_sandbox.h)
- `rej_remove` (function) [`src/js_sandbox.c:71`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L71) `static void rej_remove(js_context *c, size_t i)`
- `js_rejection_cb` (function) [`src/js_sandbox.c:79`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L79) `static void js_rejection_cb(JSContext *jc, JSValueConst promise, JSValueConst reason,
           ...`
- `rej_report` (function) [`src/js_sandbox.c:98`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L98) `static void rej_report(js_context *c)` -- Hands each still-unhandled rejection to the page, oldest first.
- `jm_malloc` (function) [`src/js_sandbox.c:123`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L123) `static void *jm_malloc(void *opaque, size_t size)`
- `jm_calloc` (function) [`src/js_sandbox.c:131`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L131) `static void *jm_calloc(void *opaque, size_t count, size_t size)`
- `jm_free` (function) [`src/js_sandbox.c:141`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L141) `static void jm_free(void *opaque, void *ptr)`
- `jm_realloc` (function) [`src/js_sandbox.c:147`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L147) `static void *jm_realloc(void *opaque, void *ptr, size_t size)`
- `jm_usable_size` (function) [`src/js_sandbox.c:157`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L157) `static size_t jm_usable_size(const void *ptr)`
- `host_dup` (function) [`src/js_sandbox.c:167`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L167) `static char *host_dup(const char *src, size_t len)`
- `timespec_reached` (function) [`src/js_sandbox.c:176`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L176) `static int timespec_reached(const struct timespec *now, const struct timespec *deadline)`
- `timespec_diff_ms` (function) [`src/js_sandbox.c:181`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L181) `static long timespec_diff_ms(const struct timespec *a, const struct timespec *b)`
- `profile_sample` (function) [`src/js_sandbox.c:186`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L186) `static void profile_sample(js_context *c, unsigned weight_ms)` -- out[len] = '\0'; return out; } static int timespec_reached(const struct timespec *now, const struct timespec...
- `js_profile_enable` (function) [`src/js_sandbox.c:218`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L218) `void js_profile_enable(js_context *ctx)`
- `js_profile_report` (function) [`src/js_sandbox.c:224`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L224) `size_t js_profile_report(js_context *ctx, char *out, size_t cap, size_t top_n)`
- `js_interrupt_cb` (function) [`src/js_sandbox.c:247`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L247) `static int js_interrupt_cb(JSRuntime *rt, void *opaque)` -- if (!used[i] && (best == ctx->prof_n || ctx->prof[i].hits > ctx->prof[best].hits)) best = i; if (best ==...
- `is_ascii_digit` (function) [`src/js_sandbox.c:271`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L271) `static int is_ascii_digit(char c)`
- `js_loc_from_stack` (function) [`src/js_sandbox.c:273`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L273) `int js_loc_from_stack(const char *stack, char *file_out, size_t file_cap,
                      i...`
- `undefined` (function) [`src/js_sandbox.c:365`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L365) `* yields undefined (or a getter throws), in which case we leave it unknown. */ JSValue st = JS_GetPropertyStr(ctx...`
- `js_stack_limit_for` (function) [`src/js_sandbox.c:392`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L392) `size_t js_stack_limit_for(size_t soft_stack)`
- `process_soft_stack` (function) [`src/js_sandbox.c:403`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L403) `static size_t process_soft_stack(void)`
- `js_prime_stack_limit` (function) [`src/js_sandbox.c:413`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L413) `void js_prime_stack_limit(void)`
- `js_limits_default` (function) [`src/js_sandbox.c:415`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L415) `js_limits js_limits_default(void)`
- `limits_resolve` (function) [`src/js_sandbox.c:424`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L424) `static js_limits limits_resolve(const js_limits *lim)`
- `js_validate_source` (function) [`src/js_sandbox.c:433`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L433) `js_status js_validate_source(const char *src, size_t len, const js_limits *lim)`
- `js_context_new` (function) [`src/js_sandbox.c:444`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L444) `js_status js_context_new(const js_limits *lim, js_context **out)`
- `js_context_free` (function) [`src/js_sandbox.c:484`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L484) `void js_context_free(js_context *ctx)`
- `arm_deadline` (function) [`src/js_sandbox.c:496`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L496) `static void arm_deadline(js_context *ctx, uint64_t budget_ms)`
- `js_set_time_budget` (function) [`src/js_sandbox.c:511`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L511) `void js_set_time_budget(js_context *ctx, uint64_t budget_ms)`
- `js_eval` (function) [`src/js_sandbox.c:516`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L516) `js_status js_eval(js_context *ctx, const char *src, size_t len, js_result *res)`
- `js_eval_named` (function) [`src/js_sandbox.c:520`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L520) `js_status js_eval_named(js_context *ctx, const char *src, size_t len,
                        con...`
- `js_pump_jobs` (function) [`src/js_sandbox.c:603`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L603) `int js_pump_jobs(js_context *ctx, int max_jobs)`
- `js_eval_once` (function) [`src/js_sandbox.c:622`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L622) `js_status js_eval_once(const char *src, size_t len, const js_limits *lim, js_result *res)`
- `js_result_free` (function) [`src/js_sandbox.c:635`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L635) `void js_result_free(js_result *res)`
- `js_set_current_script` (function) [`src/js_sandbox.c:659`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L659) `void js_set_current_script(js_context *ctx, const char *src, const char *type)`
- `js_context_raw` (function) [`src/js_sandbox.c:692`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L692) `void *js_context_raw(js_context *ctx)`
- `mod_set_meta` (function) [`src/js_sandbox.c:724`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L724) `static void mod_set_meta(JSContext *jc, JSValueConst compiled, const char *url)` -- size_t cap = nlen + JS_MODULE_URL_MAX; char *out = (char *)calloc(cap, 1); if (out == NULL) {...
- `mod_loader` (function) [`src/js_sandbox.c:733`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L733) `static JSModuleDef *mod_loader(JSContext *jc, const char *name, void *opaque)` -- free(out); return r; } /* Sets import.meta.url of a compiled module to its absolute URL. static void...
- `mod_normalize` (function) [`src/js_sandbox.c:769`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L769) `static char *mod_normalize(JSContext *jc, const char *base, const char *name, void *opaque);`
- `js_set_module_host` (function) [`src/js_sandbox.c:772`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L772) `void js_set_module_host(js_context *ctx, js_module_resolve_fn resolve,
                        js...`
- `mod_fail` (function) [`src/js_sandbox.c:787`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L787) `static js_status mod_fail(js_context *ctx, js_result *res, JSValue reason, int use_reason,
      ...` -- Fills res from the pending exception (or the given rejection value, which is * thrown first so the one capture path...
- `js_eval_module` (function) [`src/js_sandbox.c:802`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L802) `js_status js_eval_module(js_context *ctx, const char *src, size_t len, const char *name,
        ...`
- `realm_of` (function) [`src/js_sandbox.c:869`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L869) `static JSContext *realm_of(js_context *c, JSValueConst g)` -- The owning js_context rides in each native's closure data, split into 32-bit * halves (no assumption about JS number...
- `throw_named` (function) [`src/js_sandbox.c:882`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L882) `static JSValue throw_named(JSContext *ctx, const char *name, const char *msg)`
- `m_realm_new` (function) [`src/js_sandbox.c:892`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L892) `static JSValue m_realm_new(JSContext *ctx, JSValueConst this_val, int argc,
                     ...`
- `m_realm_eval` (function) [`src/js_sandbox.c:906`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L906) `static JSValue m_realm_eval(JSContext *ctx, JSValueConst this_val, int argc,
                    ...` -- __realmEval(global, code, name): a classic script in that realm.
- `m_realm_clone` (function) [`src/js_sandbox.c:942`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L942) `static JSValue m_realm_clone(JSContext *ctx, JSValueConst this_val, int argc,
                   ...` -- __realmClone(value, global): structured copy into global's realm through the * serializer WITHOUT bytecode -- a...
- `js_install_realms` (function) [`src/js_sandbox.c:964`](https://github.com/grisuno/FreeDom/blob/8936453139253c85f0d19ebe41ba9baaa42e06db/src/js_sandbox.c#L964) `js_status js_install_realms(js_context *ctx)`


Next: [API_p9.md](Agent-API_p9)
