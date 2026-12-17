# API (page 12 of 20)
Previous: [API_p11.md](Agent-API_p11)

## src/css_vars.c
Depends on: [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/css_select.h), [`include/css_vars.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/css_vars.h)
- `name_hash` (function) [`src/css_vars.c:12`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L12) `static size_t name_hash(const char *s, size_t n)`
- `dup_n` (function) [`src/css_vars.c:21`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L21) `static char *dup_n(const char *s, size_t n)`
- `find_slot` (function) [`src/css_vars.c:32`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L32) `static size_t find_slot(const cvr_table *t, const char *name, size_t nlen)` -- Index into t->slot where name lives, or the empty slot where it would go. * Requires t->nslot > t->n (the index is...
- `grow` (function) [`src/css_vars.c:45`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L45) `static int grow(cvr_table *t)` -- Requires t->nslot > t->n (the index is never full). static size_t find_slot(const cvr_table *t, const char *name...
- `cvr_set` (function) [`src/css_vars.c:67`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L67) `int cvr_set(cvr_table *t, const char *name, size_t nlen, const char *value, size_t vlen)`
- `cvr_get` (function) [`src/css_vars.c:94`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L94) `const char *cvr_get(const cvr_table *t, const char *name, size_t nlen)`
- `cvr_count` (function) [`src/css_vars.c:100`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L100) `size_t cvr_count(const cvr_table *t)`
- `cvr_reset` (function) [`src/css_vars.c:102`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L102) `void cvr_reset(cvr_table *t)`
- `cvr_free` (function) [`src/css_vars.c:112`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L112) `void cvr_free(cvr_table *t)`
- `is_ws` (function) [`src/css_vars.c:120`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L120) `static int is_ws(char c)`
- `without_important` (function) [`src/css_vars.c:124`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L124) `static size_t without_important(const char *val, size_t n)` -- Length of val[0,n) once a trailing !important (optional blanks around the '!') * is removed, trailing blanks included.
- `cvr_collect_decls` (function) [`src/css_vars.c:139`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L139) `void cvr_collect_decls(cvr_table *t, const char *s, size_t a, size_t b)`
- `wide_keyword` (function) [`src/css_vars.c:168`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L168) `static int wide_keyword(const char *v)` -- A stored value that is a CSS-wide keyword (Cascade 5 §7.3), compared whole and case-insensitively: 1 = initial /...
- `scope_get` (function) [`src/css_vars.c:179`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L179) `static const char *scope_get(const cvr_scope *sc, const char *name, size_t nlen)`
- `env_value` (function) [`src/css_vars.c:204`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L204) `static const char *env_value(const char *name, size_t n)` -- The value an env() name resolves to on this device class (CSS Environment Variables 1): a desktop window has no...
- `resolve_rec` (function) [`src/css_vars.c:214`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L214) `static int resolve_rec(const char *val, size_t vlen, char *out, size_t outcap,
                  ...`
- `cvr_resolve` (function) [`src/css_vars.c:303`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L303) `int cvr_resolve(const char *val, char *out, size_t outcap, const cvr_scope *sc)`
- `cvr_lookup` (function) [`src/css_vars.c:312`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/css_vars.c#L312) `const char *cvr_lookup(const cvr_scope *sc, const char *name, size_t nlen)`

## src/data_url.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/data_url.h)
- `lower` (function) [`src/data_url.c:16`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L16) `static int lower(char c)`
- `ci_starts_with` (function) [`src/data_url.c:20`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L20) `static int ci_starts_with(const char *s, const char *prefix)`
- `du_is_data_url` (function) [`src/data_url.c:28`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L28) `int du_is_data_url(const char *url)`
- `du_base64_payload` (function) [`src/data_url.c:32`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L32) `du_status du_base64_payload(const char *url, const char **payload, size_t *payload_len)`
- `du_shape_ok` (function) [`src/data_url.c:59`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L59) `du_status du_shape_ok(const char *url)`
- `b64_val` (function) [`src/data_url.c:70`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L70) `static int b64_val(unsigned char c)` -- 0-63 for a base64 alphabet character, -1 otherwise.
- `du_base64_decode` (function) [`src/data_url.c:79`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L79) `du_status du_base64_decode(const char *b64, size_t b64_len, uint8_t **out, size_t *out_len)`
- `hexval` (function) [`src/data_url.c:117`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L117) `static int hexval(char c)`
- `ascii_ws` (function) [`src/data_url.c:124`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L124) `static int ascii_ws(char c)`
- `ends_ci` (function) [`src/data_url.c:129`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L129) `static int ends_ci(const char *s, size_t n, const char *suf)` -- } static int hexval(char c) { if (c >= '0' && c <= '9') return c - '0'; if (c >= 'a' && c <= 'f') return c - 'a' +...
- `du_decode` (function) [`src/data_url.c:140`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/data_url.c#L140) `du_status du_decode(const char *url, char *mime, size_t mime_cap, uint8_t **out, size_t *out_len)`

## src/disk_store.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/disk_store.h), [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/local_store.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/util.h)
- `fsync_dir` (function) [`src/disk_store.c:32`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/disk_store.c#L32) `static void fsync_dir(const char *path)` -- Best-effort fsync of the directory holding path, for crash durability of the * rename.
- `map_ls` (function) [`src/disk_store.c:50`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/disk_store.c#L50) `static ds_status map_ls(ls_status s)`
- `ds_write` (function) [`src/disk_store.c:66`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/disk_store.c#L66) `ds_status ds_write(const char *path, const uint8_t key[LS_KEY_LEN], ls_aead aead,
               ...`
- `ds_read` (function) [`src/disk_store.c:103`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/disk_store.c#L103) `ds_status ds_read(const char *path, const uint8_t key[LS_KEY_LEN],
                  uint8_t **ou...`
- `ds_free` (function) [`src/disk_store.c:136`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/disk_store.c#L136) `void ds_free(uint8_t *buf, size_t len)`

## src/dnr.c
Depends on: [`include/dnr.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/dnr.h), [`include/dnr_regex.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/dnr_regex.h), [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/json_lite.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/request_policy.h)
- `act_rank` (function) [`src/dnr.c:19`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L19) `static int act_rank(int a)`
- `dnr_type_from_name` (function) [`src/dnr.c:63`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L63) `int dnr_type_from_name(const char *name)`
- `method_bit` (function) [`src/dnr.c:69`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L69) `static unsigned method_bit(const char *m)`
- `grow` (function) [`src/dnr.c:80`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L80) `static int grow(void **p, size_t *cap, size_t need, size_t elem, size_t max)`
- `arena_put` (function) [`src/dnr.c:93`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L93) `static size_t arena_put(dnr_engine *e, const char *s, size_t len, int lower)`
- `dnr_new` (function) [`src/dnr.c:106`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L106) `dnr_engine *dnr_new(void)`
- `dnr_rule_count` (function) [`src/dnr.c:108`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L108) `size_t dnr_rule_count(const dnr_engine *e)`
- `hindex_free` (function) [`src/dnr.c:110`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L110) `static void hindex_free(hindex *x)`
- `dnr_free` (function) [`src/dnr.c:112`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L112) `void dnr_free(dnr_engine *e)`
- `ascii_printable` (function) [`src/dnr.c:128`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L128) `static int ascii_printable(const char *s, size_t n)`
- `str_cmp` (function) [`src/dnr.c:133`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L133) `static int str_cmp(const void *a, const void *b)`
- `parse_domains` (function) [`src/dnr.c:136`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L136) `static int parse_domains(dnr_engine *e, const jsl_doc *d, int obj, const char *key, dlist *out, i...` -- free(e->rx); free(e); } /* --- parsing --- static int ascii_printable(const char *s, size_t n) { for (size_t i = 0...
- `parse_types` (function) [`src/dnr.c:175`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L175) `static int parse_types(const jsl_doc *d, int obj, const char *key, uint32_t *mask, int *present)`
- `parse_methods` (function) [`src/dnr.c:195`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L195) `static int parse_methods(const jsl_doc *d, int obj, const char *key, uint32_t *mask)`
- `int_field` (function) [`src/dnr.c:214`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L214) `static int int_field(const jsl_doc *d, int obj, const char *key, int dflt, int *out)`
- `parse_rule` (function) [`src/dnr.c:225`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L225) `static int parse_rule(dnr_engine *e, int ext, const jsl_doc *d, int obj, rule *r)` -- return 0; } static int int_field(const jsl_doc *d, int obj, const char *key, int dflt, int *out) { int node =...
- `dnr_add_rules` (function) [`src/dnr.c:309`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L309) `long dnr_add_rules(dnr_engine *e, int ext, const char *json, size_t len)`
- `fnv` (function) [`src/dnr.c:335`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L335) `static uint64_t fnv(const char *s, size_t n)`
- `is_tok` (function) [`src/dnr.c:341`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L341) `static int is_tok(char c)`
- `hput` (function) [`src/dnr.c:343`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L343) `static int hput(hindex *x, uint64_t h, uint32_t rule_i)`
- `hkey_cmp` (function) [`src/dnr.c:351`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L351) `static int hkey_cmp(const void *a, const void *b)`
- `hlower` (function) [`src/dnr.c:357`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L357) `static size_t hlower(const hindex *x, uint64_t h)`
- `best_token` (function) [`src/dnr.c:367`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L367) `static int best_token(const rule *r, const char *body, size_t *ts, size_t *tl)` -- if (x->h != y->h) return x->h < y->h ? -1 : 1; return (x->rule > y->rule) - (x->rule < y->rule); } static size_t...
- `dnr_finish` (function) [`src/dnr.c:383`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L383) `int dnr_finish(dnr_engine *e)`
- `is_sep` (function) [`src/dnr.c:420`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L420) `static int is_sep(unsigned char c)`
- `fold` (function) [`src/dnr.c:425`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L425) `static unsigned char fold(unsigned char c, int cs)`
- `glob_at` (function) [`src/dnr.c:429`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L429) `static int glob_at(const char *body, size_t m, const char *u, size_t s0, size_t n, int lead, int ...` -- Wildcard match of body (`*`, `^`, literals) against u[s0..n): single-star backtracking, * O(n*m) at worst. lead: an...
- `host_range` (function) [`src/dnr.c:448`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L448) `static int host_range(const char *u, size_t n, size_t *hs, size_t *he)` -- if (trail || s == n) return 1; } else { unsigned char c = (unsigned char)body[p]; if (c == '*') { sp = ++p; ss = s...
- `filter_match` (function) [`src/dnr.c:468`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L468) `static int filter_match(const char *body, int left, int domain, int right, int cs, const char *u)`
- `dnr_url_filter_match` (function) [`src/dnr.c:482`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L482) `int dnr_url_filter_match(const char *filter, int case_sensitive, const char *url)`
- `list_has` (function) [`src/dnr.c:507`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L507) `static int list_has(const dnr_engine *e, const dlist *l, const char *host)`
- `rule_matches` (function) [`src/dnr.c:524`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L524) `static int rule_matches(const dnr_engine *e, const rule *r, const ctx *c)`
- `consider` (function) [`src/dnr.c:543`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L543) `static void consider(best *b, const rule *r)`
- `eval_rule` (function) [`src/dnr.c:554`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L554) `static void eval_rule(const dnr_engine *e, uint32_t i, const ctx *c, best *per_ext, int only_allo...` -- Ties go to the earliest rule: the indexed and the brute-force passes visit rules in * different orders and must give...
- `lookup` (function) [`src/dnr.c:560`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L560) `static void lookup(const dnr_engine *e, const hindex *x, uint64_t h, const ctx *c, best *pe, int ...`
- `host_suffixes` (function) [`src/dnr.c:564`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L564) `static void host_suffixes(const dnr_engine *e, const hindex *x, const char *host, const ctx *c, b...`
- `collect` (function) [`src/dnr.c:573`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L573) `static void collect(const dnr_engine *e, const ctx *c, best *pe, int oaa, int slow)`
- `host_of` (function) [`src/dnr.c:597`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L597) `static int host_of(const char *url, char *out)`
- `ctx_init` (function) [`src/dnr.c:605`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L605) `static int ctx_init(ctx *c, const char *url, const char *init, dnr_type type, const char *method)`
- `decide` (function) [`src/dnr.c:621`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L621) `static dnr_result decide(const dnr_engine *e, const dnr_request *req, int slow)`
- `dnr_decide` (function) [`src/dnr.c:663`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L663) `dnr_result dnr_decide(const dnr_engine *e, const dnr_request *req)`
- `dnr_decide_slow` (function) [`src/dnr.c:665`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L665) `dnr_result dnr_decide_slow(const dnr_engine *e, const dnr_request *req)`
- `dnr_redirect_paths` (function) [`src/dnr.c:667`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr.c#L667) `size_t dnr_redirect_paths(const dnr_engine *e, int ext, const char **out, size_t cap)`

## src/dnr_regex.c
Depends on: [`include/dnr_regex.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/dnr_regex.h)
- `lower` (function) [`src/dnr_regex.c:51`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L51) `static int lower(int c)`
- `is_word` (function) [`src/dnr_regex.c:52`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L52) `static int is_word(int c)`
- `new_node` (function) [`src/dnr_regex.c:56`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L56) `static int new_node(parser *ps, uint8_t type)`
- `new_class` (function) [`src/dnr_regex.c:66`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L66) `static int new_class(parser *ps)`
- `set_bit` (function) [`src/dnr_regex.c:73`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L73) `static void set_bit(cls *c, int b)`
- `has_bit` (function) [`src/dnr_regex.c:74`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L74) `static int has_bit(const cls *c, int b)`
- `perl_class` (function) [`src/dnr_regex.c:77`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L77) `static int perl_class(cls *c, char e)` -- return (int)r->nn++; } static int new_class(parser *ps) { drx *r = ps->r; if (r->nc == r->ccap) { ps->err =...
- `hexv` (function) [`src/dnr_regex.c:90`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L90) `static int hexv(char c)`
- `byte_escape` (function) [`src/dnr_regex.c:97`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L97) `static int byte_escape(parser *ps)` -- else if (k == 's') { set_bit(&t, '\t'); set_bit(&t, '\n'); set_bit(&t, '\f'); set_bit(&t, '\r'); set_bit(&t, ' '); }...
- `fold_class` (function) [`src/dnr_regex.c:121`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L121) `static void fold_class(cls *c)` -- Folds a set for case-insensitive matching: the text is lowered, so a letter in either case * must be present lowered.
- `parse_class` (function) [`src/dnr_regex.c:126`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L126) `static int parse_class(parser *ps)`
- `leaf_class` (function) [`src/dnr_regex.c:164`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L164) `static int leaf_class(parser *ps, char e)`
- `leaf_byte` (function) [`src/dnr_regex.c:174`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L174) `static int leaf_byte(parser *ps, int b)`
- `leaf_assert` (function) [`src/dnr_regex.c:180`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L180) `static int leaf_assert(parser *ps, int k)`
- `pair` (function) [`src/dnr_regex.c:186`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L186) `static int pair(parser *ps, uint8_t type, int a, int b)`
- `parse_atom` (function) [`src/dnr_regex.c:194`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L194) `static int parse_atom(parser *ps, unsigned depth)`
- `parse_count` (function) [`src/dnr_regex.c:239`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L239) `static int parse_count(parser *ps, unsigned *mn, unsigned *mx)` -- {n}, {n,}, {n,m} at ps->i: 1 and the bounds, 0 when it is not a repetition (a literal '{'), * -1 on a bad count.
- `parse_rep` (function) [`src/dnr_regex.c:261`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L261) `static int parse_rep(parser *ps, unsigned depth)`
- `parse_cat` (function) [`src/dnr_regex.c:292`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L292) `static int parse_cat(parser *ps, unsigned depth)`
- `parse_alt` (function) [`src/dnr_regex.c:303`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L303) `static int parse_alt(parser *ps, unsigned depth)`
- `top_items` (function) [`src/dnr_regex.c:316`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L316) `static void top_items(const drx *r, int ni, int *out, size_t *n, size_t cap)`
- `find_literal` (function) [`src/dnr_regex.c:322`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L322) `static void find_literal(drx *r)`
- `emit` (function) [`src/dnr_regex.c:344`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L344) `static int emit(drx *r, uint8_t op, uint8_t arg, int x, int y)`
- `gen` (function) [`src/dnr_regex.c:350`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L350) `static int gen(drx *r, int ni)`
- `drx_free` (function) [`src/dnr_regex.c:400`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L400) `void drx_free(drx *r)`
- `drx_compile` (function) [`src/dnr_regex.c:408`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L408) `drx_status drx_compile(const char *pat, size_t len, int case_sensitive, drx **out)`
- `assert_holds` (function) [`src/dnr_regex.c:437`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L437) `static int assert_holds(int k, const unsigned char *t, size_t len, size_t pos)`
- `add` (function) [`src/dnr_regex.c:458`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L458) `static int add(vm *v, int *l, size_t *ln, int pc, size_t pos, uint32_t g)` -- Follows the epsilon closure of pc at text position pos (visit generation g) into list l. * 1 when MATCH is reached.
- `has_run` (function) [`src/dnr_regex.c:478`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L478) `static int has_run(const drx *r, const char *lit, size_t ln, const unsigned char *t, size_t len)` -- v->mark[p] = g; const instr *in = &v->r->prog[p]; switch (in->op) { case I_MATCH: return 1; case I_JMP...
- `has_literal` (function) [`src/dnr_regex.c:487`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L487) `static int has_literal(const drx *r, const unsigned char *t, size_t len)`
- `drx_search` (function) [`src/dnr_regex.c:495`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L495) `int drx_search(const drx *r, const char *text, size_t len)`
- `bt_node` (function) [`src/dnr_regex.c:541`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L541) `static int bt_node(bt *b, int ni, size_t pos, const kont *k)`
- `bt_rep` (function) [`src/dnr_regex.c:565`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L565) `static int bt_rep(bt *b, const node *x, int ni, int count, size_t pos, const kont *next)` -- return ok ? bt_cont(b, pos + 1, k) : 0; } case N_ASSERT: return assert_holds(x->c, b->t, b->len, pos) ? bt_cont(b...
- `bt_cont` (function) [`src/dnr_regex.c:574`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L574) `static int bt_cont(bt *b, size_t pos, const kont *k)`
- `drx_search_slow` (function) [`src/dnr_regex.c:584`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dnr_regex.c#L584) `int drx_search_slow(const drx *r, const char *text, size_t len)`

## src/doc_title.c
Depends on: [`include/doc_title.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/doc_title.h)
- `is_ascii_space` (function) [`src/doc_title.c:19`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L19) `static int is_ascii_space(unsigned c)`
- `is_bidi_control` (function) [`src/doc_title.c:23`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L23) `static int is_bidi_control(uint32_t cp)`
- `lower` (function) [`src/doc_title.c:28`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L28) `static unsigned lower(unsigned c)`
- `utf8_next` (function) [`src/doc_title.c:62`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L62) `static size_t utf8_next(const unsigned char *s, size_t n, uint32_t *cp)` -- } else { b[0] = (unsigned char)(0xF0u | (cp >> 18)); b[1] = (unsigned char)(0x80u | ((cp >> 12) & 0x3Fu)); b[2] =...
- `char_ref` (function) [`src/doc_title.c:83`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L83) `static size_t char_ref(const unsigned char *s, size_t n, uint32_t *cp)` -- A character reference at s[0] == '&'.
- `at_end_tag` (function) [`src/doc_title.c:116`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L116) `static int at_end_tag(const unsigned char *s, size_t i, size_t n, const char *name)` -- } if (i == d0) return 0; if (i < n && s[i] == ';') ++i; cp = v; return i; } for (size_t k = 0; k < sizeof named /...
- `find_end_tag` (function) [`src/doc_title.c:125`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L125) `static size_t find_end_tag(const unsigned char *s, size_t i, size_t n, const char *name)`
- `dt_scan` (function) [`src/doc_title.c:131`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/doc_title.c#L131) `int dt_scan(const char *html, size_t len, char *out, size_t cap)`

## src/dom.c
Depends on: [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/css_chain.h), [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/css_select.h), [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/dom.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/html_parse.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/util.h)
- `to_lower_buf` (function) [`src/dom.c:33`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L33) `static int to_lower_buf(const char *s, size_t n, char *out, size_t outcap)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> #include <lexbor/dom/dom.h> #include...
- `ptr_hash` (function) [`src/dom.c:45`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L45) `static size_t ptr_hash(const void *p)`
- `sm_entry_append` (function) [`src/dom.c:70`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L70) `static int sm_entry_append(sm_entry *e, dom_node_id id)`
- `sm_grow` (function) [`src/dom.c:82`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L82) `static int sm_grow(strmap *m)`
- `sm_put` (function) [`src/dom.c:99`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L99) `static int sm_put(strmap *m, const char *key, size_t klen, dom_node_id id)`
- `sm_find` (function) [`src/dom.c:127`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L127) `static const sm_entry *sm_find(const strmap *m, const char *key, size_t klen)`
- `sm_free` (function) [`src/dom.c:139`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L139) `static void sm_free(strmap *m)`
- `pm_grow` (function) [`src/dom.c:166`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L166) `static int pm_grow(ptrmap *m)`
- `pm_put` (function) [`src/dom.c:183`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L183) `static int pm_put(ptrmap *m, const void *key, dom_node_id id)`
- `pm_get` (function) [`src/dom.c:200`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L200) `static int pm_get(const ptrmap *m, const void *key, dom_node_id *out)`
- `pm_free` (function) [`src/dom.c:211`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L211) `static void pm_free(ptrmap *m)`
- `node_next` (function) [`src/dom.c:236`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L236) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- size_t                count; size_t                cap;      /* capacity of nodes[] (grows when JS creates nodes)...
- `valid` (function) [`src/dom.c:246`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L246) `static int valid(const dom_index *idx, dom_node_id n)`
- `index_element` (function) [`src/dom.c:258`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L258) `static int index_element(dom_index *idx, lxb_dom_element_t *el, dom_node_id id)` -- A handle that is an ELEMENT: every element-only operation (tag, attributes, selectors, innerHTML, being a parent)...
- `dom_build` (function) [`src/dom.c:295`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L295) `dom_status dom_build(const hp_document *doc, dom_index **out)`
- `dom_free` (function) [`src/dom.c:337`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L337) `void dom_free(dom_index *idx)`
- `dom_mutation_count` (function) [`src/dom.c:349`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L349) `uint64_t dom_mutation_count(const dom_index *idx)`
- `dom_note_repaint` (function) [`src/dom.c:353`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L353) `void dom_note_repaint(dom_index *idx)`
- `dom_node_count` (function) [`src/dom.c:357`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L357) `size_t dom_node_count(const dom_index *idx)`
- `node_in_document` (function) [`src/dom.c:365`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L365) `static int node_in_document(const lxb_dom_node_t *node)` -- 1 when `node` is in the document tree (its topmost ancestor is the document node).
- `dom_get_element_by_id` (function) [`src/dom.c:371`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L371) `dom_node_id dom_get_element_by_id(const dom_index *idx, const char *id)`
- `dom_is_connected` (function) [`src/dom.c:377`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L377) `int dom_is_connected(const dom_index *idx, dom_node_id node)`
- `dom_get_connected_by_id` (function) [`src/dom.c:381`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L381) `dom_node_id dom_get_connected_by_id(const dom_index *idx, const char *id)`
- `copy_ids` (function) [`src/dom.c:404`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L404) `static size_t copy_ids(const sm_entry *e, dom_node_id *out, size_t cap)`
- `dom_live_by_tag` (function) [`src/dom.c:411`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L411) `size_t dom_live_by_tag(const dom_index *idx, const char *tag, dom_node_id *out, size_t cap)`
- `dom_get_by_tag` (function) [`src/dom.c:429`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L429) `size_t dom_get_by_tag(const dom_index *idx, const char *tag,
                      dom_node_id *o...`
- `dom_get_by_class` (function) [`src/dom.c:438`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L438) `size_t dom_get_by_class(const dom_index *idx, const char *cls,
                        dom_node_i...`
- `id_of` (function) [`src/dom.c:451`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L451) `static dom_node_id id_of(const dom_index *idx, const lxb_dom_node_t *node)` -- Max complex selectors in one comma-separated list.
- `parse_selector_list` (function) [`src/dom.c:461`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L461) `static size_t parse_selector_list(const char *sel, css_sel *out, size_t cap)` -- Parses a selector list "a, b, c" into up to cap css_sel.
- `node_matches_any` (function) [`src/dom.c:503`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L503) `static int node_matches_any(const lxb_dom_node_t *cn, const css_sel *sels, size_t nsel,
         ...` -- s.order = (int)n; s.rule = 0; out[n++] = s; } } start = i + 1; } break; default: break; } } return n; } /* Nonzero...
- `count` (function) [`src/dom.c:512`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L512) `* count (may exceed cap), and returns DOM_NODE_NONE. */
static dom_node_id qs_walk(const dom_inde...`
- `dom_query_selector` (function) [`src/dom.c:542`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L542) `dom_node_id dom_query_selector(const dom_index *idx, dom_node_id root,
                          ...`
- `dom_query_selector_all` (function) [`src/dom.c:551`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L551) `size_t dom_query_selector_all(const dom_index *idx, dom_node_id root,
                           ...`
- `dom_matches` (function) [`src/dom.c:562`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L562) `int dom_matches(const dom_index *idx, dom_node_id node, const char *selector)`
- `dom_closest` (function) [`src/dom.c:571`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L571) `dom_node_id dom_closest(const dom_index *idx, dom_node_id node,
                        const cha...`
- `dom_document_position` (function) [`src/dom.c:587`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L587) `size_t dom_document_position(const dom_index *idx, dom_node_id node)`
- `dom_precedes` (function) [`src/dom.c:592`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L592) `int dom_precedes(const dom_index *idx, dom_node_id a, dom_node_id b)`
- `dom_node_at` (function) [`src/dom.c:597`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L597) `dom_node_id dom_node_at(const dom_index *idx, size_t position)`
- `dom_parent` (function) [`src/dom.c:602`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L602) `dom_node_id dom_parent(const dom_index *idx, dom_node_id node)`
- `dom_first_child` (function) [`src/dom.c:612`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L612) `dom_node_id dom_first_child(const dom_index *idx, dom_node_id node)`
- `dom_next_sibling` (function) [`src/dom.c:620`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L620) `dom_node_id dom_next_sibling(const dom_index *idx, dom_node_id node)`
- `dom_tag_name` (function) [`src/dom.c:628`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L628) `const char *dom_tag_name(const dom_index *idx, dom_node_id node, size_t *len)`
- `dom_get_attribute` (function) [`src/dom.c:639`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L639) `const char *dom_get_attribute(const dom_index *idx, dom_node_id node,
                           ...`
- `dom_attribute_names` (function) [`src/dom.c:661`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L661) `size_t dom_attribute_names(const dom_index *idx, dom_node_id node,
                           con...`
- `dom_text_content` (function) [`src/dom.c:679`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L679) `const char *dom_text_content(dom_index *idx, dom_node_id node, size_t *len)`
- `dom_document_title` (function) [`src/dom.c:705`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L705) `const char *dom_document_title(const dom_index *idx, size_t *len)`
- `dom_set_text_content` (function) [`src/dom.c:718`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L718) `dom_status dom_set_text_content(dom_index *idx, dom_node_id node,
                               ...`
- `dom_set_document_title` (function) [`src/dom.c:753`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L753) `dom_status dom_set_document_title(dom_index *idx, const char *text, size_t len)`
- `idx_push` (function) [`src/dom.c:765`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L765) `static dom_status idx_push(dom_index *idx, lxb_dom_node_t *node, dom_node_id *out_id)` -- } dom_status dom_set_document_title(dom_index *idx, const char *text, size_t len) { if (idx != NULL)...
- `dom_create_element` (function) [`src/dom.c:783`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L783) `dom_status dom_create_element(dom_index *idx, const char *tag, dom_node_id *out_id)`
- `dom_append_child` (function) [`src/dom.c:803`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L803) `dom_status dom_append_child(dom_index *idx, dom_node_id parent, dom_node_id child)`
- `dom_remove_child` (function) [`src/dom.c:818`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L818) `dom_status dom_remove_child(dom_index *idx, dom_node_id parent, dom_node_id child)`
- `dom_set_attribute` (function) [`src/dom.c:827`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L827) `dom_status dom_set_attribute(dom_index *idx, dom_node_id node,
                             const...`
- `dom_remove_attribute` (function) [`src/dom.c:857`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L857) `dom_status dom_remove_attribute(dom_index *idx, dom_node_id node, const char *name)`
- `index_subtree` (function) [`src/dom.c:867`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L867) `static dom_status index_subtree(dom_index *idx, lxb_dom_node_t *sub)` -- } return DOM_OK; } dom_status dom_remove_attribute(dom_index *idx, dom_node_id node, const char *name) { if (idx !=...
- `dom_set_inner_html` (function) [`src/dom.c:877`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L877) `dom_status dom_set_inner_html(dom_index *idx, dom_node_id node,
                              con...`
- `ih_append` (function) [`src/dom.c:931`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L931) `static lxb_status_t ih_append(const lxb_char_t *data, size_t len, void *ctx)`
- `ih_free` (function) [`src/dom.c:958`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L958) `static void ih_free(ih_acc *a)`
- `dom_get_inner_html` (function) [`src/dom.c:985`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L985) `dom_status dom_get_inner_html(const dom_index *idx, dom_node_id node,
                           ...`
- `dom_insert_before` (function) [`src/dom.c:1015`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1015) `dom_status dom_insert_before(dom_index *idx, dom_node_id parent, dom_node_id child,
             ...`
- `dom_clone_node` (function) [`src/dom.c:1033`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1033) `dom_status dom_clone_node(dom_index *idx, dom_node_id node, int deep, dom_node_id *out_id)`
- `dom_move_children` (function) [`src/dom.c:1047`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1047) `dom_status dom_move_children(dom_index *idx, dom_node_id src, dom_node_id parent,
               ...`
- `char_kind` (function) [`src/dom.c:1081`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1081) `static int char_kind(const lxb_dom_node_t *n)`
- `handle_of` (function) [`src/dom.c:1092`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1092) `static dom_node_id handle_of(dom_index *idx, lxb_dom_node_t *n)` -- /* --- text and comment nodes (spec/dom.md 9) --- static int char_kind(const lxb_dom_node_t *n) { switch (n->type) {...
- `dom_node_kind` (function) [`src/dom.c:1100`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1100) `int dom_node_kind(const dom_index *idx, dom_node_id node)`
- `dom_child_node` (function) [`src/dom.c:1104`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1104) `dom_node_id dom_child_node(dom_index *idx, dom_node_id node, int last)`
- `dom_sibling_node` (function) [`src/dom.c:1111`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1111) `dom_node_id dom_sibling_node(dom_index *idx, dom_node_id node, int prev)`
- `dom_create_char_node` (function) [`src/dom.c:1118`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1118) `dom_status dom_create_char_node(dom_index *idx, int kind, const char *text, size_t len,
         ...`
- `dom_handle_of_native` (function) [`src/dom.c:1132`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1132) `dom_node_id dom_handle_of_native(dom_index *idx, const void *native)`
- `dom_native_node` (function) [`src/dom.c:1138`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1138) `const void *dom_native_node(const dom_index *idx, dom_node_id node)`
- `dom_take_template_content` (function) [`src/dom.c:1142`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1142) `dom_status dom_take_template_content(dom_index *idx, dom_node_id tmpl, dom_node_id holder)`
- `dom_set_custom_defined` (function) [`src/dom.c:1160`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom.c#L1160) `dom_status dom_set_custom_defined(dom_index *idx, dom_node_id node)`

## src/dom_debug.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/box_style.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/css.h), [`include/dom_debug.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/dom_debug.h), [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/flex_layout.h), [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/page_view.h)
- `dd_putc` (function) [`src/dom_debug.c:31`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L31) `static void dd_putc(dd_cursor *c, char ch)`
- `dd_emit` (function) [`src/dom_debug.c:36`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L36) `static void dd_emit(dd_cursor *c, const char *s, size_t len)`
- `dd_puts` (function) [`src/dom_debug.c:40`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L40) `static void dd_puts(dd_cursor *c, const char *s)`
- `dd_printf` (function) [`src/dom_debug.c:48`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L48) `static void dd_printf(dd_cursor *c, const char *fmt, ...)` -- Formats short fixed fields (ints, hex colours, fixed tokens) only; the variable hostile fields go through dd_field.
- `dd_w` (function) [`src/dom_debug.c:80`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L80) `static int dd_w(int v)` -- A border/outline width or radius that is unset (PV_LEN_UNSET) or negative reads as * 0 ("no border"); otherwise the...
- `dd_color` (function) [`src/dom_debug.c:83`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L83) `static void dd_color(dd_cursor *c, int rgb)` -- A border/outline width or radius that is unset (PV_LEN_UNSET) or negative reads as * 0 ("no border"); otherwise the...
- `dd_display_name` (function) [`src/dom_debug.c:88`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L88) `static const char *dd_display_name(int d)`
- `dd_justify_name` (function) [`src/dom_debug.c:96`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L96) `static const char *dd_justify_name(int j)`
- `dd_align_name` (function) [`src/dom_debug.c:108`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L108) `static const char *dd_align_name(int a)`
- `dd_position_name` (function) [`src/dom_debug.c:118`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L118) `static const char *dd_position_name(int p)`
- `dd_visibility_name` (function) [`src/dom_debug.c:129`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L129) `static const char *dd_visibility_name(int v)`
- `dd_mix_blend_name` (function) [`src/dom_debug.c:137`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L137) `static const char *dd_mix_blend_name(int m)`
- `dd_overflow_name` (function) [`src/dom_debug.c:157`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L157) `static const char *dd_overflow_name(int o)`
- `dd_cursor_name` (function) [`src/dom_debug.c:166`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L166) `static const char *dd_cursor_name(int c)`
- `dd_text_overflow_name` (function) [`src/dom_debug.c:199`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L199) `static const char *dd_text_overflow_name(int t)`
- `dd_inset` (function) [`src/dom_debug.c:204`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L204) `static int dd_inset(int v)` -- case CSS_CUR_PROGRESS:    return "progress"; case CSS_CUR_NO_DROP:     return "no-drop"; case CSS_CUR_VERTICAL_TEXT...
- `dd_object_fit_name` (function) [`src/dom_debug.c:208`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L208) `static const char *dd_object_fit_name(int o)`
- `dd_image_rendering_name` (function) [`src/dom_debug.c:219`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L219) `static const char *dd_image_rendering_name(int r)`
- `dd_border_style_name` (function) [`src/dom_debug.c:228`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L228) `static const char *dd_border_style_name(int s)`
- `dd_box_line` (function) [`src/dom_debug.c:261`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L261) `static void dd_box_line(dd_cursor *c, size_t id, const pv_box_def *b)`
- `dd_block_line` (function) [`src/dom_debug.c:323`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L323) `static void dd_block_line(dd_cursor *c, size_t i, const rd_block *b)`
- `dd_format` (function) [`src/dom_debug.c:400`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L400) `size_t dd_format(const rd_doc *doc, char *out, size_t cap)`
- `dd_format_css` (function) [`src/dom_debug.c:432`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/dom_debug.c#L432) `size_t dd_format_css(const rd_doc *doc, char *out, size_t cap)` -- } dd_puts(&c, "[blocks]\n"); for (size_t i = 0; i < nblocks; ++i) { const rd_block *b = rd_at(doc, i); if (b !=...

## src/download.c
Depends on: [`include/download.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/download.h), [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/pdf_export.h)
- `lc` (function) [`src/download.c:13`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L13) `static int lc(int c)` -- download — pure helpers for "save this resource to disk".
- `ci_find` (function) [`src/download.c:19`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L19) `static const char *ci_find(const char *hay, const char *needle)` -- #include "download.h" #include "pdf_export.h"   /* pe_safe_basename: the single audited sanitizer #include <ctype.h>...
- `media_type` (function) [`src/download.c:33`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L33) `static void media_type(const char *content_type, char *buf, size_t bufsz)` -- Writes the lowercased media type of content_type (the part before ';', with * surrounding spaces trimmed) into buf.
- `dl_should_download` (function) [`src/download.c:47`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L47) `int dl_should_download(const char *content_type, const char *content_disposition)`
- `dl_ext_for_type` (function) [`src/download.c:58`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L58) `const char *dl_ext_for_type(const char *content_type)`
- `copy_span` (function) [`src/download.c:85`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L85) `static void copy_span(const char *src, const char *end, char *buf, size_t bufsz)` -- { "application/xhtml+xml",  ".html" }, { "text/plain",            ".txt"  }, { "image/png",             ".png"  }, {...
- `extract_disposition_name` (function) [`src/download.c:96`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L96) `static int extract_disposition_name(const char *cd, char *buf, size_t bufsz)` -- Extracts a filename candidate from a Content-Disposition value into buf.
- `extract_url_name` (function) [`src/download.c:134`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L134) `static int extract_url_name(const char *url, char *buf, size_t bufsz)` -- Extracts the last path segment of url (without ?query or #fragment) into buf. * Returns 1 if a non-empty candidate...
- `has_extension` (function) [`src/download.c:148`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L148) `static int has_extension(const char *name)` -- Does name already carry an extension (a '.' past the first byte with at least * one character after it)?
- `dl_pick_name` (function) [`src/download.c:153`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L153) `dl_status dl_pick_name(const char *url, const char *content_disposition,
                       c...`
- `dl_build_path` (function) [`src/download.c:195`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L195) `dl_status dl_build_path(const char *dir, const char *name, char *out, size_t outsz)`
- `dl_check_size` (function) [`src/download.c:213`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/download.c#L213) `dl_status dl_check_size(size_t len)`

## src/exact_key.c
Depends on: [`include/exact_key.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/exact_key.h)
- `ek_init` (function) [`src/exact_key.c:6`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/exact_key.c#L6) `void ek_init(ek_key *k)`
- `ek_reset` (function) [`src/exact_key.c:13`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/exact_key.c#L13) `void ek_reset(ek_key *k)`
- `ek_put` (function) [`src/exact_key.c:19`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/exact_key.c#L19) `void ek_put(ek_key *k, const void *p, size_t len)`
- `ek_equal` (function) [`src/exact_key.c:36`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/exact_key.c#L36) `int ek_equal(const ek_key *a, const ek_key *b)`
- `ek_swap` (function) [`src/exact_key.c:41`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/exact_key.c#L41) `void ek_swap(ek_key *a, ek_key *b)`
- `ek_free` (function) [`src/exact_key.c:48`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/exact_key.c#L48) `void ek_free(ek_key *k)`

## src/ext_api.c
Depends on: [`include/dnr_regex.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/dnr_regex.h), [`include/ext_api.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/ext_api.h), [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/json_lite.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/webext.h)
- `put` (function) [`src/ext_api.c:18`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L18) `static void put(xb *b, const char *s, size_t l)`
- `puts_` (function) [`src/ext_api.c:34`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L34) `static void puts_(xb *b, const char *s)`
- `put_str` (function) [`src/ext_api.c:36`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L36) `static void put_str(xb *b, const char *s, size_t l)`
- `dupn` (function) [`src/ext_api.c:79`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L79) `static char *dupn(const char *s, size_t n)`
- `sl_free` (function) [`src/ext_api.c:88`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L88) `static void sl_free(xa_sl *l)`
- `sl_add` (function) [`src/ext_api.c:95`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L95) `static int sl_add(xa_sl *l, const char *s, size_t n)`
- `sl_has` (function) [`src/ext_api.c:104`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L104) `static int sl_has(const xa_sl *l, const char *s)`
- `sl_from` (function) [`src/ext_api.c:110`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L110) `static int sl_from(const jsl_doc *d, int node, xa_sl *l)` -- char **g = (char **)realloc(l->v, (l->n + 1) * sizeof *g); if (g == NULL) return -1; l->v = g; if ((l->v[l->n] =...
- `put_sl` (function) [`src/ext_api.c:121`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L121) `static void put_sl(xb *b, const xa_sl *l)`
- `area_free` (function) [`src/ext_api.c:127`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L127) `static void area_free(xa_area *a)`
- `cs_free` (function) [`src/ext_api.c:133`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L133) `static void cs_free(xa_cs *c)`
- `rules_free` (function) [`src/ext_api.c:142`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L142) `static void rules_free(xa_rules *r)`
- `ext_clear` (function) [`src/ext_api.c:149`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L149) `static void ext_clear(xa_ext *x)`
- `xa_new` (function) [`src/ext_api.c:162`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L162) `xa_state *xa_new(void)`
- `xa_free` (function) [`src/ext_api.c:164`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L164) `void xa_free(xa_state *s)`
- `is_origin` (function) [`src/ext_api.c:172`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L172) `static int is_origin(const char *p)` -- rules_free(&x->ses); memset(x, 0, sizeof *x); } xa_state *xa_new(void) { return (xa_state *)calloc(1...
- `xa_add_ext` (function) [`src/ext_api.c:176`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L176) `int xa_add_ext(xa_state *s, uint16_t ext, const char *manifest, size_t len)`
- `ok_json` (function) [`src/ext_api.c:214`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L214) `static void ok_json(xa_result *o, xb *b)`
- `fail` (function) [`src/ext_api.c:220`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L220) `static int fail(xa_result *o, const char *msg)`
- `answer` (function) [`src/ext_api.c:229`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L229) `static int answer(xa_result *o, const char *json)`
- `answer_b` (function) [`src/ext_api.c:237`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L237) `static int answer_b(xa_result *o, xb *b)`
- `area_find` (function) [`src/ext_api.c:245`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L245) `static long area_find(const xa_area *a, const char *k, size_t kl)`
- `put_kv` (function) [`src/ext_api.c:251`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L251) `static void put_kv(xb *b, int *first, const char *k, size_t kl, const char *v, size_t vl)`
- `st_get` (function) [`src/ext_api.c:259`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L259) `static int st_get(xa_area *a, const jsl_doc *d, int arg, xa_result *o)`
- `put_change` (function) [`src/ext_api.c:297`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L297) `static void put_change(xb *ch, const char *k, size_t kl, const char *ov, size_t ol, const char *n...` -- if (v == NULL) { free(b.p); return -1; } put_kv(&b, &first, k, kl, v, vl); free(v); } } } else { free(b.p); return...
- `st_set` (function) [`src/ext_api.c:307`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L307) `static int st_set(xa_area *a, const jsl_doc *d, int arg, xa_result *o, xb *ch)`
- `area_drop` (function) [`src/ext_api.c:356`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L356) `static void area_drop(xa_area *a, long i)`
- `st_remove` (function) [`src/ext_api.c:364`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L364) `static int st_remove(xa_area *a, const jsl_doc *d, int arg, xa_result *o, xb *ch)`
- `st_op` (function) [`src/ext_api.c:379`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L379) `static int st_op(xa_area *a, const char *what, const jsl_doc *d, int a0, xa_result *o, xb *ch)`
- `storage` (function) [`src/ext_api.c:387`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L387) `static int storage(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `covers` (function) [`src/ext_api.c:431`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L431) `static int covers(const xa_sl *origins, const char *want)`
- `permissions` (function) [`src/ext_api.c:449`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L449) `static int permissions(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `rules_has` (function) [`src/ext_api.c:468`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L468) `static int rules_has(const xa_rules *r, long id)`
- `rules_get` (function) [`src/ext_api.c:473`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L473) `static int rules_get(const xa_rules *r, const jsl_doc *d, int filter, xa_result *o)`
- `is_regex_rule` (function) [`src/ext_api.c:491`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L491) `static int is_regex_rule(const char *json)`
- `rules_update` (function) [`src/ext_api.c:494`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L494) `static int rules_update(xa_rules *r, const xa_rules *other, const jsl_doc *d, int opt, xa_result *o)` -- for (int c = jsl_first(d, ids); !want && c >= 0; c = jsl_next(d, c)) want = jsl_type_of(d, c) == JSL_NUMBER &&...
- `dnr` (function) [`src/ext_api.c:556`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L556) `static int dnr(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `cs_find` (function) [`src/ext_api.c:613`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L613) `static long cs_find(const xa_ext *x, const char *id)`
- `cs_take` (function) [`src/ext_api.c:619`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L619) `static int cs_take(const jsl_doc *d, int c, xa_cs *cs, const char **why)` -- if (strcmp(what, "getAvailableStaticRuleCount") == 0) return answer(o, "30000"); if (strcmp(what, "getMatchedRules")...
- `put_cs` (function) [`src/ext_api.c:646`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L646) `static void put_cs(xb *b, const xa_cs *c, int manifest)`
- `cs_register` (function) [`src/ext_api.c:669`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L669) `static int cs_register(xa_ext *x, const jsl_doc *d, int list, int update, xa_result *o)` -- if (c->run_at[0]) { puts_(b, ",\"run_at\":"); put_str(b, c->run_at, strlen(c->run_at)); } } else { int any = 0; if...
- `wanted` (function) [`src/ext_api.c:721`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L721) `static int wanted(const jsl_doc *d, int filter, const char *id)`
- `inject` (function) [`src/ext_api.c:733`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L733) `static int inject(const jsl_doc *d, int det, int css, xa_result *o)` -- executeScript / insertCSS: Chrome's InjectionDetails / CSSInjection. "code" is what the worker * built from...
- `scripting` (function) [`src/ext_api.c:779`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L779) `static int scripting(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `tab_visible` (function) [`src/ext_api.c:819`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L819) `static int tab_visible(const xa_ext *x, const char *url)` -- Chrome: a tab's url and title are the extension's to see with "tabs" or a host permission * covering that URL.
- `put_tab` (function) [`src/ext_api.c:826`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L826) `static void put_tab(xb *b, const xa_ext *x, const xa_tabrec *t)`
- `tab_passes` (function) [`src/ext_api.c:842`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L842) `static int tab_passes(const xa_ext *x, const xa_tabrec *t, const jsl_doc *d, int q)` -- snprintf(head, sizeof head, "{\"id\":%u,\"index\":%d,\"windowId\":1,", (unsigned)t->id, t->index); puts_(b, head)...
- `tabs` (function) [`src/ext_api.c:868`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L868) `static int tabs(const xa_state *s, const xa_ext *x, const char *what, const jsl_doc *d, int args,...`
- `xa_set_tabs` (function) [`src/ext_api.c:899`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L899) `int xa_set_tabs(xa_state *s, const xa_tab *t, size_t n)`
- `xa_call` (function) [`src/ext_api.c:919`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L919) `int xa_call(xa_state *s, uint16_t ext, const char *call, size_t len, xa_result *out)`
- `xa_wire` (function) [`src/ext_api.c:951`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L951) `int xa_wire(xa_state *s, uint16_t ext, const char *d, size_t len, char **reply, size_t *rlen,
   ...`
- `xa_inject_message` (function) [`src/ext_api.c:995`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L995) `char *xa_inject_message(int css, const char *text, size_t len, size_t *out_len)`
- `xa_result_free` (function) [`src/ext_api.c:1007`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1007) `void xa_result_free(xa_result *r)`
- `xa_scripts_manifest` (function) [`src/ext_api.c:1016`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1016) `char *xa_scripts_manifest(const xa_state *s, uint16_t ext, size_t *len)`
- `xa_net_state` (function) [`src/ext_api.c:1029`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1029) `int xa_net_state(const xa_state *s, uint16_t ext, char **ids, size_t *ids_len, char **rules, size...`
- `put_u32` (function) [`src/ext_api.c:1065`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1065) `static void put_u32(xb *b, size_t v)`
- `get_u32` (function) [`src/ext_api.c:1070`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1070) `static uint32_t get_u32(const uint8_t *p)`
- `xa_storage_dump` (function) [`src/ext_api.c:1074`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1074) `uint8_t *xa_storage_dump(const xa_state *s, uint16_t ext, size_t *len)`
- `xa_storage_restore` (function) [`src/ext_api.c:1097`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_api.c#L1097) `int xa_storage_restore(xa_state *s, uint16_t ext, const uint8_t *img, size_t len)`

## src/ext_host.c
Depends on: [`include/ext_host.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/ext_host.h), [`include/js_ext.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/js_ext.h), [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/tab.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/webext.h), [`include/webext_store.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/webext_store.h)
- `now_ms` (function) [`src/ext_host.c:59`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L59) `static uint64_t now_ms(void)`
- `emit_locked` (function) [`src/ext_host.c:66`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L66) `static void emit_locked(xh_group *g, uint16_t ext, const char *data, size_t len)` -- int             efd; xh_host        *h[WX_MAX_EXTS]; size_t          n; xh_out          out[XH_MAX_OUTBOX]; size_t...
- `host_main` (function) [`src/ext_host.c:138`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L138) `static void *host_main(void *arg)`
- `xh_group_start` (function) [`src/ext_host.c:221`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L221) `xh_group *xh_group_start(const wxs_store *s, int verbose)`
- `xh_group_fd` (function) [`src/ext_host.c:255`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L255) `int xh_group_fd(const xh_group *g)`
- `host_of` (function) [`src/ext_host.c:257`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L257) `static xh_host *host_of(const xh_group *g, uint16_t ext)`
- `xh_group_has` (function) [`src/ext_host.c:263`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L263) `int xh_group_has(const xh_group *g, uint16_t ext)`
- `xh_group_post` (function) [`src/ext_host.c:272`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L272) `int xh_group_post(xh_group *g, uint16_t ext, const char *data, size_t len)`
- `xh_group_take` (function) [`src/ext_host.c:287`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L287) `size_t xh_group_take(xh_group *g, xh_out *out, size_t cap)`
- `xh_group_free` (function) [`src/ext_host.c:302`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_host.c#L302) `void xh_group_free(xh_group *g)`

## src/ext_msg.c
Depends on: [`include/ext_msg.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/ext_msg.h)
- `kind_ok` (function) [`src/ext_msg.c:11`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L11) `static int kind_ok(char k)`
- `xm_parse` (function) [`src/ext_msg.c:13`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L13) `int xm_parse(const char *d, size_t len, xm_parsed *out)`
- `xm_format` (function) [`src/ext_msg.c:36`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L36) `size_t xm_format(char kind, uint64_t n, const char *json, size_t jl, char *out, size_t cap)`
- `xm_init` (function) [`src/ext_msg.c:47`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L47) `void xm_init(xm_router *x)`
- `xm_open` (function) [`src/ext_msg.c:51`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L51) `uint64_t xm_open(xm_router *x, xm_dir dir, uint32_t from_uid, uint32_t to_uid, uint64_t local,
  ...`
- `xm_close` (function) [`src/ext_msg.c:72`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L72) `int xm_close(xm_router *x, uint64_t id, uint32_t replier_uid, uint16_t ext, xm_req *out)`
- `drop_where` (function) [`src/ext_msg.c:85`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L85) `static size_t drop_where(xm_router *x, int bg, uint32_t uid, uint16_t ext, xm_req *out, size_t cap)`
- `xm_gone` (function) [`src/ext_msg.c:107`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L107) `size_t xm_gone(xm_router *x, uint32_t uid, xm_req *out, size_t cap)`
- `xm_bg_gone` (function) [`src/ext_msg.c:112`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L112) `size_t xm_bg_gone(xm_router *x, uint16_t ext, xm_req *out, size_t cap)`
- `xm_ports_live` (function) [`src/ext_msg.c:116`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L116) `size_t xm_ports_live(const xm_router *x)`
- `port_of_window` (function) [`src/ext_msg.c:123`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L123) `static xm_port *port_of_window(xm_router *x, uint32_t uid, uint16_t ext, uint64_t local)`
- `port_of_bg` (function) [`src/ext_msg.c:129`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L129) `static xm_port *port_of_bg(xm_router *x, uint16_t ext, uint64_t id)`
- `xm_live` (function) [`src/ext_msg.c:135`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L135) `size_t xm_live(const xm_router *x)`
- `deliver` (function) [`src/ext_msg.c:144`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L144) `static int deliver(xm_delivery *o, int to_bg, uint32_t uid, uint16_t ext, char kind, uint64_t n,
...`
- `json_str` (function) [`src/ext_msg.c:163`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L163) `static size_t json_str(const char *s, char *out, size_t cap)` -- char *p = (char *)malloc(need); if (p == NULL) return 0; int h = snprintf(p, 32, "%c\t%llu\t", kind, (unsigned long...
- `sender_json` (function) [`src/ext_msg.c:184`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L184) `static size_t sender_json(const xm_sender *s, char *out, size_t cap)` -- if (*u == '"' || *u == '\\') { out[k++] = '\\'; out[k++] = (char)*u; } else if (*u < 0x20 || *u == 0x7f) { out[k++]...
- `xm_from_window` (function) [`src/ext_msg.c:192`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L192) `int xm_from_window(xm_router *x, const xm_sender *s, uint16_t ext, const char *d, size_t len,
   ...`
- `xm_from_bg` (function) [`src/ext_msg.c:234`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L234) `int xm_from_bg(xm_router *x, uint16_t ext, const char *d, size_t len, xm_delivery *out)`
- `xm_notice` (function) [`src/ext_msg.c:269`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L269) `int xm_notice(const xm_req *q, xm_delivery *out)`
- `xm_delivery_free` (function) [`src/ext_msg.c:278`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_msg.c#L278) `void xm_delivery_free(xm_delivery *d)`

## src/ext_persist.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/disk_store.h), [`include/ext_persist.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/ext_persist.h)
- `xp_file_name` (function) [`src/ext_persist.c:16`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_persist.c#L16) `int xp_file_name(const uint8_t key[LS_KEY_LEN], const char *ext_id, char out[XP_NAME_LEN + 1])`
- `path_of` (function) [`src/ext_persist.c:33`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_persist.c#L33) `static int path_of(const char *dir, const uint8_t key[LS_KEY_LEN], const char *id, char *p, size_...`
- `xp_load` (function) [`src/ext_persist.c:43`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_persist.c#L43) `xp_status xp_load(const char *profile_dir, const uint8_t key[LS_KEY_LEN], const char *ext_id,
   ...`
- `xp_save` (function) [`src/ext_persist.c:59`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_persist.c#L59) `xp_status xp_save(const char *profile_dir, const uint8_t key[LS_KEY_LEN], const char *ext_id,
   ...`
- `xp_free` (function) [`src/ext_persist.c:66`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/ext_persist.c#L66) `void xp_free(uint8_t *buf, size_t len)`

## src/fb_cmdline.c
Depends on: [`include/fb_cmdline.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/fb_cmdline.h), [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/fb_panes.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/freebug.h)
- `dup_n` (function) [`src/fb_cmdline.c:10`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L10) `static char *dup_n(const char *s, size_t n)`
- `fbc_history_init` (function) [`src/fb_cmdline.c:19`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L19) `void fbc_history_init(fbc_history *h)`
- `fbc_history_free` (function) [`src/fb_cmdline.c:23`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L23) `void fbc_history_free(fbc_history *h)`
- `fbc_history_push` (function) [`src/fb_cmdline.c:32`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L32) `int fbc_history_push(fbc_history *h, const char *text, size_t len)`
- `fbc_history_prev` (function) [`src/fb_cmdline.c:53`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L53) `const char *fbc_history_prev(fbc_history *h, const char *cur, size_t curlen)`
- `fbc_history_next` (function) [`src/fb_cmdline.c:63`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L63) `const char *fbc_history_next(fbc_history *h)`
- `path_char` (function) [`src/fb_cmdline.c:70`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L70) `static int path_char(char c)`
- `fbc_complete_split` (function) [`src/fb_cmdline.c:74`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L74) `long fbc_complete_split(const char *text, size_t n, char *base, size_t cap, size_t *prefix_off)`
- `fbc_names_expr` (function) [`src/fb_cmdline.c:95`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L95) `size_t fbc_names_expr(const char *base, char *out, size_t cap)`
- `fbc_complete_pick` (function) [`src/fb_cmdline.c:118`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L118) `size_t fbc_complete_pick(const char *names, const char *prefix, size_t plen,
                    ...`
- `fbc_filter_passes` (function) [`src/fb_cmdline.c:159`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L159) `int fbc_filter_passes(int filter, int level)`
- `fbc_filter_next` (function) [`src/fb_cmdline.c:168`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L168) `int fbc_filter_next(int filter)`
- `fbc_filter_label` (function) [`src/fb_cmdline.c:173`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_cmdline.c#L173) `const char *fbc_filter_label(int filter)`

## src/fb_panes.c
Depends on: [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/fb_panes.h)
- `tab_ok` (function) [`src/fb_panes.c:110`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L110) `static int tab_ok(int tab)`
- `fbp_tab_label` (function) [`src/fb_panes.c:112`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L112) `const char *fbp_tab_label(int tab)`
- `ieq` (function) [`src/fb_panes.c:114`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L114) `static int ieq(const char *a, const char *b)`
- `fbp_tab_from_name` (function) [`src/fb_panes.c:123`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L123) `int fbp_tab_from_name(const char *name)`
- `fbp_tab_wrap` (function) [`src/fb_panes.c:130`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L130) `int fbp_tab_wrap(int tab, int dir)`
- `fbp_tab_span` (function) [`src/fb_panes.c:136`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L136) `void fbp_tab_span(int tab, double cell_w, double pad_cells, double *x, double *w)`
- `fbp_tab_at` (function) [`src/fb_panes.c:145`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L145) `int fbp_tab_at(double px, double cell_w, double pad_cells)`
- `fbp_is_pane` (function) [`src/fb_panes.c:155`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L155) `int fbp_is_pane(int tab)`
- `fbp_js_quote` (function) [`src/fb_panes.c:157`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L157) `size_t fbp_js_quote(const char *s, size_t n, char *out, size_t cap)`
- `fbp_expr` (function) [`src/fb_panes.c:186`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/fb_panes.c#L186) `size_t fbp_expr(int tab, const char *sel, size_t n, char *out, size_t cap)`

## src/find_text.c
Depends on: [`include/find_text.h`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/include/find_text.h)
- `ft_fold` (function) [`src/find_text.c:13`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L13) `uint32_t ft_fold(uint32_t cp)`
- `is_ws` (function) [`src/find_text.c:33`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L33) `static int is_ws(uint32_t cp)`
- `decode` (function) [`src/find_text.c:40`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L40) `static size_t decode(const unsigned char *s, size_t n, uint32_t *cp)` -- if (cp >= 0x391u && cp <= 0x3A9u && cp != 0x3A2u) return cp + 0x20u; if (cp == 0x3C2u) return 0x3C3u...
- `ft_compile` (function) [`src/find_text.c:59`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L59) `size_t ft_compile(const char *q, size_t qlen, uint32_t *out, size_t cap)`
- `piece_len` (function) [`src/find_text.c:78`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L78) `static size_t piece_len(const ft_piece *p)`
- `settle` (function) [`src/find_text.c:81`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L81) `static int settle(const ft_piece *p, size_t n, ft_pos *pos)` -- if (is_ws(cp)) { pending_space = (n > 0); continue; } if (pending_space) { if (n + 1 >= cap) break; out[n++] = ' '...
- `peek` (function) [`src/find_text.c:92`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L92) `static uint32_t peek(const ft_piece *p, ft_pos pos, size_t *adv)` -- static size_t piece_len(const ft_piece *p) { return p->text != NULL ? p->len : 0; } /* Moves pos onto a readable byte.
- `match_at` (function) [`src/find_text.c:100`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L100) `static int match_at(const ft_piece *p, size_t n, ft_pos s, const uint32_t *q, size_t qn,
        ...` -- if (pos->piece < n && p[pos->piece].gap_before) gap = 1; } return pos->piece < n ? gap : -1; } /* Reads the code...
- `ft_search` (function) [`src/find_text.c:127`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L127) `ft_status ft_search(const ft_piece *pieces, size_t n, const uint32_t *q, size_t qn,
             ...`
- `ft_spans` (function) [`src/find_text.c:158`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L158) `size_t ft_spans(const ft_piece *pieces, size_t n, const ft_match *m, size_t nm,
                f...`
- `ft_step` (function) [`src/find_text.c:180`](https://github.com/grisuno/FreeDom/blob/01dadfd5d51ba247efab9da957f2fd92ceae472e/src/find_text.c#L180) `long ft_step(long cur, size_t n, int dir)`


Next: [API_p13.md](Agent-API_p13)
