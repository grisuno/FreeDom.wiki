# API (page 12 of 20)
Previous: [API_p11.md](Agent-API_p11)

## src/css_vars.c
Depends on: [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/css_select.h), [`include/css_vars.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/css_vars.h)
- `name_hash` (function) [`src/css_vars.c:12`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L12) `static size_t name_hash(const char *s, size_t n)`
- `dup_n` (function) [`src/css_vars.c:21`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L21) `static char *dup_n(const char *s, size_t n)`
- `find_slot` (function) [`src/css_vars.c:32`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L32) `static size_t find_slot(const cvr_table *t, const char *name, size_t nlen)` -- Index into t->slot where name lives, or the empty slot where it would go. * Requires t->nslot > t->n (the index is...
- `grow` (function) [`src/css_vars.c:45`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L45) `static int grow(cvr_table *t)` -- Requires t->nslot > t->n (the index is never full). static size_t find_slot(const cvr_table *t, const char *name...
- `cvr_set` (function) [`src/css_vars.c:67`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L67) `int cvr_set(cvr_table *t, const char *name, size_t nlen, const char *value, size_t vlen)`
- `cvr_get` (function) [`src/css_vars.c:94`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L94) `const char *cvr_get(const cvr_table *t, const char *name, size_t nlen)`
- `cvr_count` (function) [`src/css_vars.c:100`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L100) `size_t cvr_count(const cvr_table *t)`
- `cvr_reset` (function) [`src/css_vars.c:102`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L102) `void cvr_reset(cvr_table *t)`
- `cvr_free` (function) [`src/css_vars.c:112`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L112) `void cvr_free(cvr_table *t)`
- `is_ws` (function) [`src/css_vars.c:120`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L120) `static int is_ws(char c)`
- `without_important` (function) [`src/css_vars.c:124`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L124) `static size_t without_important(const char *val, size_t n)` -- Length of val[0,n) once a trailing !important (optional blanks around the '!') * is removed, trailing blanks included.
- `cvr_collect_decls` (function) [`src/css_vars.c:139`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L139) `void cvr_collect_decls(cvr_table *t, const char *s, size_t a, size_t b)`
- `wide_keyword` (function) [`src/css_vars.c:168`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L168) `static int wide_keyword(const char *v)` -- A stored value that is a CSS-wide keyword (Cascade 5 §7.3), compared whole and case-insensitively: 1 = initial /...
- `scope_get` (function) [`src/css_vars.c:179`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L179) `static const char *scope_get(const cvr_scope *sc, const char *name, size_t nlen)`
- `env_value` (function) [`src/css_vars.c:204`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L204) `static const char *env_value(const char *name, size_t n)` -- The value an env() name resolves to on this device class (CSS Environment Variables 1): a desktop window has no...
- `resolve_rec` (function) [`src/css_vars.c:214`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L214) `static int resolve_rec(const char *val, size_t vlen, char *out, size_t outcap,
                  ...`
- `cvr_resolve` (function) [`src/css_vars.c:303`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L303) `int cvr_resolve(const char *val, char *out, size_t outcap, const cvr_scope *sc)`
- `cvr_lookup` (function) [`src/css_vars.c:312`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/css_vars.c#L312) `const char *cvr_lookup(const cvr_scope *sc, const char *name, size_t nlen)`

## src/data_url.c
Depends on: [`include/data_url.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/data_url.h)
- `lower` (function) [`src/data_url.c:16`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L16) `static int lower(char c)`
- `ci_starts_with` (function) [`src/data_url.c:20`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L20) `static int ci_starts_with(const char *s, const char *prefix)`
- `du_is_data_url` (function) [`src/data_url.c:28`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L28) `int du_is_data_url(const char *url)`
- `du_base64_payload` (function) [`src/data_url.c:32`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L32) `du_status du_base64_payload(const char *url, const char **payload, size_t *payload_len)`
- `du_shape_ok` (function) [`src/data_url.c:59`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L59) `du_status du_shape_ok(const char *url)`
- `b64_val` (function) [`src/data_url.c:70`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L70) `static int b64_val(unsigned char c)` -- 0-63 for a base64 alphabet character, -1 otherwise.
- `du_base64_decode` (function) [`src/data_url.c:79`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L79) `du_status du_base64_decode(const char *b64, size_t b64_len, uint8_t **out, size_t *out_len)`
- `hexval` (function) [`src/data_url.c:117`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L117) `static int hexval(char c)`
- `ascii_ws` (function) [`src/data_url.c:124`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L124) `static int ascii_ws(char c)`
- `ends_ci` (function) [`src/data_url.c:129`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L129) `static int ends_ci(const char *s, size_t n, const char *suf)` -- } static int hexval(char c) { if (c >= '0' && c <= '9') return c - '0'; if (c >= 'a' && c <= 'f') return c - 'a' +...
- `du_decode` (function) [`src/data_url.c:140`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/data_url.c#L140) `du_status du_decode(const char *url, char *mime, size_t mime_cap, uint8_t **out, size_t *out_len)`

## src/disk_store.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/disk_store.h), [`include/local_store.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/local_store.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/util.h)
- `fsync_dir` (function) [`src/disk_store.c:32`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/disk_store.c#L32) `static void fsync_dir(const char *path)` -- Best-effort fsync of the directory holding path, for crash durability of the * rename.
- `map_ls` (function) [`src/disk_store.c:50`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/disk_store.c#L50) `static ds_status map_ls(ls_status s)`
- `ds_write` (function) [`src/disk_store.c:66`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/disk_store.c#L66) `ds_status ds_write(const char *path, const uint8_t key[LS_KEY_LEN], ls_aead aead,
               ...`
- `ds_read` (function) [`src/disk_store.c:103`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/disk_store.c#L103) `ds_status ds_read(const char *path, const uint8_t key[LS_KEY_LEN],
                  uint8_t **ou...`
- `ds_free` (function) [`src/disk_store.c:136`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/disk_store.c#L136) `void ds_free(uint8_t *buf, size_t len)`

## src/dnr.c
Depends on: [`include/dnr.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/dnr.h), [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/json_lite.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/request_policy.h)
- `act_rank` (function) [`src/dnr.c:17`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L17) `static int act_rank(int a)`
- `dnr_type_from_name` (function) [`src/dnr.c:58`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L58) `int dnr_type_from_name(const char *name)`
- `method_bit` (function) [`src/dnr.c:64`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L64) `static unsigned method_bit(const char *m)`
- `grow` (function) [`src/dnr.c:75`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L75) `static int grow(void **p, size_t *cap, size_t need, size_t elem, size_t max)`
- `arena_put` (function) [`src/dnr.c:88`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L88) `static size_t arena_put(dnr_engine *e, const char *s, size_t len, int lower)`
- `dnr_new` (function) [`src/dnr.c:101`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L101) `dnr_engine *dnr_new(void)`
- `dnr_rule_count` (function) [`src/dnr.c:103`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L103) `size_t dnr_rule_count(const dnr_engine *e)`
- `hindex_free` (function) [`src/dnr.c:105`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L105) `static void hindex_free(hindex *x)`
- `dnr_free` (function) [`src/dnr.c:107`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L107) `void dnr_free(dnr_engine *e)`
- `ascii_printable` (function) [`src/dnr.c:121`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L121) `static int ascii_printable(const char *s, size_t n)`
- `str_cmp` (function) [`src/dnr.c:126`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L126) `static int str_cmp(const void *a, const void *b)`
- `parse_domains` (function) [`src/dnr.c:129`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L129) `static int parse_domains(dnr_engine *e, const jsl_doc *d, int obj, const char *key, dlist *out, i...` -- free(e->generic); free(e); } /* --- parsing --- static int ascii_printable(const char *s, size_t n) { for (size_t i...
- `parse_types` (function) [`src/dnr.c:168`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L168) `static int parse_types(const jsl_doc *d, int obj, const char *key, uint32_t *mask, int *present)`
- `parse_methods` (function) [`src/dnr.c:188`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L188) `static int parse_methods(const jsl_doc *d, int obj, const char *key, uint32_t *mask)`
- `int_field` (function) [`src/dnr.c:207`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L207) `static int int_field(const jsl_doc *d, int obj, const char *key, int dflt, int *out)`
- `parse_rule` (function) [`src/dnr.c:218`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L218) `static int parse_rule(dnr_engine *e, int ext, const jsl_doc *d, int obj, rule *r)` -- return 0; } static int int_field(const jsl_doc *d, int obj, const char *key, int dflt, int *out) { int node =...
- `dnr_add_rules` (function) [`src/dnr.c:289`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L289) `long dnr_add_rules(dnr_engine *e, int ext, const char *json, size_t len)`
- `fnv` (function) [`src/dnr.c:312`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L312) `static uint64_t fnv(const char *s, size_t n)`
- `is_tok` (function) [`src/dnr.c:318`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L318) `static int is_tok(char c)`
- `hput` (function) [`src/dnr.c:320`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L320) `static int hput(hindex *x, uint64_t h, uint32_t rule_i)`
- `hkey_cmp` (function) [`src/dnr.c:328`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L328) `static int hkey_cmp(const void *a, const void *b)`
- `hlower` (function) [`src/dnr.c:334`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L334) `static size_t hlower(const hindex *x, uint64_t h)`
- `best_token` (function) [`src/dnr.c:344`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L344) `static int best_token(const rule *r, const char *body, size_t *ts, size_t *tl)` -- if (x->h != y->h) return x->h < y->h ? -1 : 1; return (x->rule > y->rule) - (x->rule < y->rule); } static size_t...
- `dnr_finish` (function) [`src/dnr.c:360`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L360) `int dnr_finish(dnr_engine *e)`
- `is_sep` (function) [`src/dnr.c:397`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L397) `static int is_sep(unsigned char c)`
- `fold` (function) [`src/dnr.c:402`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L402) `static unsigned char fold(unsigned char c, int cs)`
- `glob_at` (function) [`src/dnr.c:406`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L406) `static int glob_at(const char *body, size_t m, const char *u, size_t s0, size_t n, int lead, int ...` -- Wildcard match of body (`*`, `^`, literals) against u[s0..n): single-star backtracking, * O(n*m) at worst. lead: an...
- `host_range` (function) [`src/dnr.c:425`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L425) `static int host_range(const char *u, size_t n, size_t *hs, size_t *he)` -- if (trail || s == n) return 1; } else { unsigned char c = (unsigned char)body[p]; if (c == '*') { sp = ++p; ss = s...
- `filter_match` (function) [`src/dnr.c:445`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L445) `static int filter_match(const char *body, int left, int domain, int right, int cs, const char *u)`
- `dnr_url_filter_match` (function) [`src/dnr.c:459`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L459) `int dnr_url_filter_match(const char *filter, int case_sensitive, const char *url)`
- `list_has` (function) [`src/dnr.c:484`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L484) `static int list_has(const dnr_engine *e, const dlist *l, const char *host)`
- `rule_matches` (function) [`src/dnr.c:501`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L501) `static int rule_matches(const dnr_engine *e, const rule *r, const ctx *c)`
- `consider` (function) [`src/dnr.c:519`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L519) `static void consider(best *b, const rule *r)`
- `eval_rule` (function) [`src/dnr.c:530`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L530) `static void eval_rule(const dnr_engine *e, uint32_t i, const ctx *c, best *per_ext, int only_allo...` -- Ties go to the earliest rule: the indexed and the brute-force passes visit rules in * different orders and must give...
- `lookup` (function) [`src/dnr.c:536`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L536) `static void lookup(const dnr_engine *e, const hindex *x, uint64_t h, const ctx *c, best *pe, int ...`
- `host_suffixes` (function) [`src/dnr.c:540`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L540) `static void host_suffixes(const dnr_engine *e, const hindex *x, const char *host, const ctx *c, b...`
- `collect` (function) [`src/dnr.c:549`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L549) `static void collect(const dnr_engine *e, const ctx *c, best *pe, int oaa, int slow)`
- `host_of` (function) [`src/dnr.c:573`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L573) `static int host_of(const char *url, char *out)`
- `ctx_init` (function) [`src/dnr.c:581`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L581) `static int ctx_init(ctx *c, const char *url, const char *init, dnr_type type, const char *method)`
- `decide` (function) [`src/dnr.c:597`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L597) `static dnr_result decide(const dnr_engine *e, const dnr_request *req, int slow)`
- `dnr_decide` (function) [`src/dnr.c:639`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L639) `dnr_result dnr_decide(const dnr_engine *e, const dnr_request *req)`
- `dnr_decide_slow` (function) [`src/dnr.c:641`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L641) `dnr_result dnr_decide_slow(const dnr_engine *e, const dnr_request *req)`
- `dnr_redirect_paths` (function) [`src/dnr.c:643`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dnr.c#L643) `size_t dnr_redirect_paths(const dnr_engine *e, int ext, const char **out, size_t cap)`

## src/doc_title.c
Depends on: [`include/doc_title.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/doc_title.h)
- `is_ascii_space` (function) [`src/doc_title.c:19`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L19) `static int is_ascii_space(unsigned c)`
- `is_bidi_control` (function) [`src/doc_title.c:23`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L23) `static int is_bidi_control(uint32_t cp)`
- `lower` (function) [`src/doc_title.c:28`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L28) `static unsigned lower(unsigned c)`
- `utf8_next` (function) [`src/doc_title.c:62`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L62) `static size_t utf8_next(const unsigned char *s, size_t n, uint32_t *cp)` -- } else { b[0] = (unsigned char)(0xF0u | (cp >> 18)); b[1] = (unsigned char)(0x80u | ((cp >> 12) & 0x3Fu)); b[2] =...
- `char_ref` (function) [`src/doc_title.c:83`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L83) `static size_t char_ref(const unsigned char *s, size_t n, uint32_t *cp)` -- A character reference at s[0] == '&'.
- `at_end_tag` (function) [`src/doc_title.c:116`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L116) `static int at_end_tag(const unsigned char *s, size_t i, size_t n, const char *name)` -- } if (i == d0) return 0; if (i < n && s[i] == ';') ++i; cp = v; return i; } for (size_t k = 0; k < sizeof named /...
- `find_end_tag` (function) [`src/doc_title.c:125`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L125) `static size_t find_end_tag(const unsigned char *s, size_t i, size_t n, const char *name)`
- `dt_scan` (function) [`src/doc_title.c:131`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/doc_title.c#L131) `int dt_scan(const char *html, size_t len, char *out, size_t cap)`

## src/dom.c
Depends on: [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/css_chain.h), [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/css_select.h), [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/dom.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/html_parse.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/util.h)
- `to_lower_buf` (function) [`src/dom.c:33`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L33) `static int to_lower_buf(const char *s, size_t n, char *out, size_t outcap)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> #include <lexbor/dom/dom.h> #include...
- `ptr_hash` (function) [`src/dom.c:45`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L45) `static size_t ptr_hash(const void *p)`
- `sm_entry_append` (function) [`src/dom.c:70`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L70) `static int sm_entry_append(sm_entry *e, dom_node_id id)`
- `sm_grow` (function) [`src/dom.c:82`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L82) `static int sm_grow(strmap *m)`
- `sm_put` (function) [`src/dom.c:99`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L99) `static int sm_put(strmap *m, const char *key, size_t klen, dom_node_id id)`
- `sm_find` (function) [`src/dom.c:127`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L127) `static const sm_entry *sm_find(const strmap *m, const char *key, size_t klen)`
- `sm_free` (function) [`src/dom.c:139`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L139) `static void sm_free(strmap *m)`
- `pm_grow` (function) [`src/dom.c:166`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L166) `static int pm_grow(ptrmap *m)`
- `pm_put` (function) [`src/dom.c:183`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L183) `static int pm_put(ptrmap *m, const void *key, dom_node_id id)`
- `pm_get` (function) [`src/dom.c:200`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L200) `static int pm_get(const ptrmap *m, const void *key, dom_node_id *out)`
- `pm_free` (function) [`src/dom.c:211`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L211) `static void pm_free(ptrmap *m)`
- `node_next` (function) [`src/dom.c:236`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L236) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- size_t                count; size_t                cap;      /* capacity of nodes[] (grows when JS creates nodes)...
- `valid` (function) [`src/dom.c:246`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L246) `static int valid(const dom_index *idx, dom_node_id n)`
- `index_element` (function) [`src/dom.c:258`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L258) `static int index_element(dom_index *idx, lxb_dom_element_t *el, dom_node_id id)` -- A handle that is an ELEMENT: every element-only operation (tag, attributes, selectors, innerHTML, being a parent)...
- `dom_build` (function) [`src/dom.c:295`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L295) `dom_status dom_build(const hp_document *doc, dom_index **out)`
- `dom_free` (function) [`src/dom.c:337`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L337) `void dom_free(dom_index *idx)`
- `dom_mutation_count` (function) [`src/dom.c:349`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L349) `uint64_t dom_mutation_count(const dom_index *idx)`
- `dom_note_repaint` (function) [`src/dom.c:353`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L353) `void dom_note_repaint(dom_index *idx)`
- `dom_node_count` (function) [`src/dom.c:357`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L357) `size_t dom_node_count(const dom_index *idx)`
- `node_in_document` (function) [`src/dom.c:365`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L365) `static int node_in_document(const lxb_dom_node_t *node)` -- 1 when `node` is in the document tree (its topmost ancestor is the document node).
- `dom_get_element_by_id` (function) [`src/dom.c:371`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L371) `dom_node_id dom_get_element_by_id(const dom_index *idx, const char *id)`
- `dom_is_connected` (function) [`src/dom.c:377`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L377) `int dom_is_connected(const dom_index *idx, dom_node_id node)`
- `dom_get_connected_by_id` (function) [`src/dom.c:381`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L381) `dom_node_id dom_get_connected_by_id(const dom_index *idx, const char *id)`
- `copy_ids` (function) [`src/dom.c:404`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L404) `static size_t copy_ids(const sm_entry *e, dom_node_id *out, size_t cap)`
- `dom_live_by_tag` (function) [`src/dom.c:411`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L411) `size_t dom_live_by_tag(const dom_index *idx, const char *tag, dom_node_id *out, size_t cap)`
- `dom_get_by_tag` (function) [`src/dom.c:429`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L429) `size_t dom_get_by_tag(const dom_index *idx, const char *tag,
                      dom_node_id *o...`
- `dom_get_by_class` (function) [`src/dom.c:438`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L438) `size_t dom_get_by_class(const dom_index *idx, const char *cls,
                        dom_node_i...`
- `id_of` (function) [`src/dom.c:451`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L451) `static dom_node_id id_of(const dom_index *idx, const lxb_dom_node_t *node)` -- Max complex selectors in one comma-separated list.
- `parse_selector_list` (function) [`src/dom.c:461`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L461) `static size_t parse_selector_list(const char *sel, css_sel *out, size_t cap)` -- Parses a selector list "a, b, c" into up to cap css_sel.
- `node_matches_any` (function) [`src/dom.c:503`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L503) `static int node_matches_any(const lxb_dom_node_t *cn, const css_sel *sels, size_t nsel,
         ...` -- s.order = (int)n; s.rule = 0; out[n++] = s; } } start = i + 1; } break; default: break; } } return n; } /* Nonzero...
- `count` (function) [`src/dom.c:512`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L512) `* count (may exceed cap), and returns DOM_NODE_NONE. */
static dom_node_id qs_walk(const dom_inde...`
- `dom_query_selector` (function) [`src/dom.c:542`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L542) `dom_node_id dom_query_selector(const dom_index *idx, dom_node_id root,
                          ...`
- `dom_query_selector_all` (function) [`src/dom.c:551`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L551) `size_t dom_query_selector_all(const dom_index *idx, dom_node_id root,
                           ...`
- `dom_matches` (function) [`src/dom.c:562`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L562) `int dom_matches(const dom_index *idx, dom_node_id node, const char *selector)`
- `dom_closest` (function) [`src/dom.c:571`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L571) `dom_node_id dom_closest(const dom_index *idx, dom_node_id node,
                        const cha...`
- `dom_document_position` (function) [`src/dom.c:587`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L587) `size_t dom_document_position(const dom_index *idx, dom_node_id node)`
- `dom_precedes` (function) [`src/dom.c:592`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L592) `int dom_precedes(const dom_index *idx, dom_node_id a, dom_node_id b)`
- `dom_node_at` (function) [`src/dom.c:597`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L597) `dom_node_id dom_node_at(const dom_index *idx, size_t position)`
- `dom_parent` (function) [`src/dom.c:602`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L602) `dom_node_id dom_parent(const dom_index *idx, dom_node_id node)`
- `dom_first_child` (function) [`src/dom.c:612`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L612) `dom_node_id dom_first_child(const dom_index *idx, dom_node_id node)`
- `dom_next_sibling` (function) [`src/dom.c:620`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L620) `dom_node_id dom_next_sibling(const dom_index *idx, dom_node_id node)`
- `dom_tag_name` (function) [`src/dom.c:628`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L628) `const char *dom_tag_name(const dom_index *idx, dom_node_id node, size_t *len)`
- `dom_get_attribute` (function) [`src/dom.c:639`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L639) `const char *dom_get_attribute(const dom_index *idx, dom_node_id node,
                           ...`
- `dom_attribute_names` (function) [`src/dom.c:661`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L661) `size_t dom_attribute_names(const dom_index *idx, dom_node_id node,
                           con...`
- `dom_text_content` (function) [`src/dom.c:679`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L679) `const char *dom_text_content(dom_index *idx, dom_node_id node, size_t *len)`
- `dom_document_title` (function) [`src/dom.c:705`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L705) `const char *dom_document_title(const dom_index *idx, size_t *len)`
- `dom_set_text_content` (function) [`src/dom.c:718`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L718) `dom_status dom_set_text_content(dom_index *idx, dom_node_id node,
                               ...`
- `dom_set_document_title` (function) [`src/dom.c:753`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L753) `dom_status dom_set_document_title(dom_index *idx, const char *text, size_t len)`
- `idx_push` (function) [`src/dom.c:765`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L765) `static dom_status idx_push(dom_index *idx, lxb_dom_node_t *node, dom_node_id *out_id)` -- } dom_status dom_set_document_title(dom_index *idx, const char *text, size_t len) { if (idx != NULL)...
- `dom_create_element` (function) [`src/dom.c:783`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L783) `dom_status dom_create_element(dom_index *idx, const char *tag, dom_node_id *out_id)`
- `dom_append_child` (function) [`src/dom.c:803`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L803) `dom_status dom_append_child(dom_index *idx, dom_node_id parent, dom_node_id child)`
- `dom_remove_child` (function) [`src/dom.c:818`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L818) `dom_status dom_remove_child(dom_index *idx, dom_node_id parent, dom_node_id child)`
- `dom_set_attribute` (function) [`src/dom.c:827`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L827) `dom_status dom_set_attribute(dom_index *idx, dom_node_id node,
                             const...`
- `dom_remove_attribute` (function) [`src/dom.c:857`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L857) `dom_status dom_remove_attribute(dom_index *idx, dom_node_id node, const char *name)`
- `index_subtree` (function) [`src/dom.c:867`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L867) `static dom_status index_subtree(dom_index *idx, lxb_dom_node_t *sub)` -- } return DOM_OK; } dom_status dom_remove_attribute(dom_index *idx, dom_node_id node, const char *name) { if (idx !=...
- `dom_set_inner_html` (function) [`src/dom.c:877`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L877) `dom_status dom_set_inner_html(dom_index *idx, dom_node_id node,
                              con...`
- `ih_append` (function) [`src/dom.c:931`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L931) `static lxb_status_t ih_append(const lxb_char_t *data, size_t len, void *ctx)`
- `ih_free` (function) [`src/dom.c:958`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L958) `static void ih_free(ih_acc *a)`
- `dom_get_inner_html` (function) [`src/dom.c:985`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L985) `dom_status dom_get_inner_html(const dom_index *idx, dom_node_id node,
                           ...`
- `dom_insert_before` (function) [`src/dom.c:1015`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1015) `dom_status dom_insert_before(dom_index *idx, dom_node_id parent, dom_node_id child,
             ...`
- `dom_clone_node` (function) [`src/dom.c:1033`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1033) `dom_status dom_clone_node(dom_index *idx, dom_node_id node, int deep, dom_node_id *out_id)`
- `dom_move_children` (function) [`src/dom.c:1047`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1047) `dom_status dom_move_children(dom_index *idx, dom_node_id src, dom_node_id parent,
               ...`
- `char_kind` (function) [`src/dom.c:1081`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1081) `static int char_kind(const lxb_dom_node_t *n)`
- `handle_of` (function) [`src/dom.c:1092`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1092) `static dom_node_id handle_of(dom_index *idx, lxb_dom_node_t *n)` -- /* --- text and comment nodes (spec/dom.md 9) --- static int char_kind(const lxb_dom_node_t *n) { switch (n->type) {...
- `dom_node_kind` (function) [`src/dom.c:1100`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1100) `int dom_node_kind(const dom_index *idx, dom_node_id node)`
- `dom_child_node` (function) [`src/dom.c:1104`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1104) `dom_node_id dom_child_node(dom_index *idx, dom_node_id node, int last)`
- `dom_sibling_node` (function) [`src/dom.c:1111`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1111) `dom_node_id dom_sibling_node(dom_index *idx, dom_node_id node, int prev)`
- `dom_create_char_node` (function) [`src/dom.c:1118`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1118) `dom_status dom_create_char_node(dom_index *idx, int kind, const char *text, size_t len,
         ...`
- `dom_handle_of_native` (function) [`src/dom.c:1132`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1132) `dom_node_id dom_handle_of_native(dom_index *idx, const void *native)`
- `dom_native_node` (function) [`src/dom.c:1138`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1138) `const void *dom_native_node(const dom_index *idx, dom_node_id node)`
- `dom_take_template_content` (function) [`src/dom.c:1142`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1142) `dom_status dom_take_template_content(dom_index *idx, dom_node_id tmpl, dom_node_id holder)`
- `dom_set_custom_defined` (function) [`src/dom.c:1160`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom.c#L1160) `dom_status dom_set_custom_defined(dom_index *idx, dom_node_id node)`

## src/dom_debug.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/box_style.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/css.h), [`include/dom_debug.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/dom_debug.h), [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/flex_layout.h), [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/page_view.h)
- `dd_putc` (function) [`src/dom_debug.c:31`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L31) `static void dd_putc(dd_cursor *c, char ch)`
- `dd_emit` (function) [`src/dom_debug.c:36`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L36) `static void dd_emit(dd_cursor *c, const char *s, size_t len)`
- `dd_puts` (function) [`src/dom_debug.c:40`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L40) `static void dd_puts(dd_cursor *c, const char *s)`
- `dd_printf` (function) [`src/dom_debug.c:48`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L48) `static void dd_printf(dd_cursor *c, const char *fmt, ...)` -- Formats short fixed fields (ints, hex colours, fixed tokens) only; the variable hostile fields go through dd_field.
- `dd_w` (function) [`src/dom_debug.c:80`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L80) `static int dd_w(int v)` -- A border/outline width or radius that is unset (PV_LEN_UNSET) or negative reads as * 0 ("no border"); otherwise the...
- `dd_color` (function) [`src/dom_debug.c:83`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L83) `static void dd_color(dd_cursor *c, int rgb)` -- A border/outline width or radius that is unset (PV_LEN_UNSET) or negative reads as * 0 ("no border"); otherwise the...
- `dd_display_name` (function) [`src/dom_debug.c:88`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L88) `static const char *dd_display_name(int d)`
- `dd_justify_name` (function) [`src/dom_debug.c:96`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L96) `static const char *dd_justify_name(int j)`
- `dd_align_name` (function) [`src/dom_debug.c:108`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L108) `static const char *dd_align_name(int a)`
- `dd_position_name` (function) [`src/dom_debug.c:118`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L118) `static const char *dd_position_name(int p)`
- `dd_visibility_name` (function) [`src/dom_debug.c:129`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L129) `static const char *dd_visibility_name(int v)`
- `dd_mix_blend_name` (function) [`src/dom_debug.c:137`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L137) `static const char *dd_mix_blend_name(int m)`
- `dd_overflow_name` (function) [`src/dom_debug.c:157`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L157) `static const char *dd_overflow_name(int o)`
- `dd_cursor_name` (function) [`src/dom_debug.c:166`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L166) `static const char *dd_cursor_name(int c)`
- `dd_text_overflow_name` (function) [`src/dom_debug.c:199`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L199) `static const char *dd_text_overflow_name(int t)`
- `dd_inset` (function) [`src/dom_debug.c:204`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L204) `static int dd_inset(int v)` -- case CSS_CUR_PROGRESS:    return "progress"; case CSS_CUR_NO_DROP:     return "no-drop"; case CSS_CUR_VERTICAL_TEXT...
- `dd_object_fit_name` (function) [`src/dom_debug.c:208`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L208) `static const char *dd_object_fit_name(int o)`
- `dd_image_rendering_name` (function) [`src/dom_debug.c:219`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L219) `static const char *dd_image_rendering_name(int r)`
- `dd_border_style_name` (function) [`src/dom_debug.c:228`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L228) `static const char *dd_border_style_name(int s)`
- `dd_box_line` (function) [`src/dom_debug.c:261`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L261) `static void dd_box_line(dd_cursor *c, size_t id, const pv_box_def *b)`
- `dd_block_line` (function) [`src/dom_debug.c:323`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L323) `static void dd_block_line(dd_cursor *c, size_t i, const rd_block *b)`
- `dd_format` (function) [`src/dom_debug.c:400`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L400) `size_t dd_format(const rd_doc *doc, char *out, size_t cap)`
- `dd_format_css` (function) [`src/dom_debug.c:432`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/dom_debug.c#L432) `size_t dd_format_css(const rd_doc *doc, char *out, size_t cap)` -- } dd_puts(&c, "[blocks]\n"); for (size_t i = 0; i < nblocks; ++i) { const rd_block *b = rd_at(doc, i); if (b !=...

## src/download.c
Depends on: [`include/download.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/download.h), [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/pdf_export.h)
- `lc` (function) [`src/download.c:13`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L13) `static int lc(int c)` -- download — pure helpers for "save this resource to disk".
- `ci_find` (function) [`src/download.c:19`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L19) `static const char *ci_find(const char *hay, const char *needle)` -- #include "download.h" #include "pdf_export.h"   /* pe_safe_basename: the single audited sanitizer #include <ctype.h>...
- `media_type` (function) [`src/download.c:33`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L33) `static void media_type(const char *content_type, char *buf, size_t bufsz)` -- Writes the lowercased media type of content_type (the part before ';', with * surrounding spaces trimmed) into buf.
- `dl_should_download` (function) [`src/download.c:47`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L47) `int dl_should_download(const char *content_type, const char *content_disposition)`
- `dl_ext_for_type` (function) [`src/download.c:58`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L58) `const char *dl_ext_for_type(const char *content_type)`
- `copy_span` (function) [`src/download.c:85`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L85) `static void copy_span(const char *src, const char *end, char *buf, size_t bufsz)` -- { "application/xhtml+xml",  ".html" }, { "text/plain",            ".txt"  }, { "image/png",             ".png"  }, {...
- `extract_disposition_name` (function) [`src/download.c:96`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L96) `static int extract_disposition_name(const char *cd, char *buf, size_t bufsz)` -- Extracts a filename candidate from a Content-Disposition value into buf.
- `extract_url_name` (function) [`src/download.c:134`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L134) `static int extract_url_name(const char *url, char *buf, size_t bufsz)` -- Extracts the last path segment of url (without ?query or #fragment) into buf. * Returns 1 if a non-empty candidate...
- `has_extension` (function) [`src/download.c:148`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L148) `static int has_extension(const char *name)` -- Does name already carry an extension (a '.' past the first byte with at least * one character after it)?
- `dl_pick_name` (function) [`src/download.c:153`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L153) `dl_status dl_pick_name(const char *url, const char *content_disposition,
                       c...`
- `dl_build_path` (function) [`src/download.c:195`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L195) `dl_status dl_build_path(const char *dir, const char *name, char *out, size_t outsz)`
- `dl_check_size` (function) [`src/download.c:213`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/download.c#L213) `dl_status dl_check_size(size_t len)`

## src/exact_key.c
Depends on: [`include/exact_key.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/exact_key.h)
- `ek_init` (function) [`src/exact_key.c:6`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/exact_key.c#L6) `void ek_init(ek_key *k)`
- `ek_reset` (function) [`src/exact_key.c:13`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/exact_key.c#L13) `void ek_reset(ek_key *k)`
- `ek_put` (function) [`src/exact_key.c:19`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/exact_key.c#L19) `void ek_put(ek_key *k, const void *p, size_t len)`
- `ek_equal` (function) [`src/exact_key.c:36`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/exact_key.c#L36) `int ek_equal(const ek_key *a, const ek_key *b)`
- `ek_swap` (function) [`src/exact_key.c:41`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/exact_key.c#L41) `void ek_swap(ek_key *a, ek_key *b)`
- `ek_free` (function) [`src/exact_key.c:48`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/exact_key.c#L48) `void ek_free(ek_key *k)`

## src/ext_api.c
Depends on: [`include/ext_api.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/ext_api.h), [`include/json_lite.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/json_lite.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/webext.h)
- `put` (function) [`src/ext_api.c:17`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L17) `static void put(xb *b, const char *s, size_t l)`
- `puts_` (function) [`src/ext_api.c:33`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L33) `static void puts_(xb *b, const char *s)`
- `put_str` (function) [`src/ext_api.c:35`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L35) `static void put_str(xb *b, const char *s, size_t l)`
- `dupn` (function) [`src/ext_api.c:78`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L78) `static char *dupn(const char *s, size_t n)`
- `sl_free` (function) [`src/ext_api.c:87`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L87) `static void sl_free(xa_sl *l)`
- `sl_add` (function) [`src/ext_api.c:94`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L94) `static int sl_add(xa_sl *l, const char *s, size_t n)`
- `sl_has` (function) [`src/ext_api.c:103`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L103) `static int sl_has(const xa_sl *l, const char *s)`
- `sl_from` (function) [`src/ext_api.c:109`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L109) `static int sl_from(const jsl_doc *d, int node, xa_sl *l)` -- char **g = (char **)realloc(l->v, (l->n + 1) * sizeof *g); if (g == NULL) return -1; l->v = g; if ((l->v[l->n] =...
- `put_sl` (function) [`src/ext_api.c:120`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L120) `static void put_sl(xb *b, const xa_sl *l)`
- `area_free` (function) [`src/ext_api.c:126`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L126) `static void area_free(xa_area *a)`
- `cs_free` (function) [`src/ext_api.c:132`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L132) `static void cs_free(xa_cs *c)`
- `rules_free` (function) [`src/ext_api.c:141`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L141) `static void rules_free(xa_rules *r)`
- `ext_clear` (function) [`src/ext_api.c:148`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L148) `static void ext_clear(xa_ext *x)`
- `xa_new` (function) [`src/ext_api.c:161`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L161) `xa_state *xa_new(void)`
- `xa_free` (function) [`src/ext_api.c:163`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L163) `void xa_free(xa_state *s)`
- `is_origin` (function) [`src/ext_api.c:171`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L171) `static int is_origin(const char *p)` -- rules_free(&x->ses); memset(x, 0, sizeof *x); } xa_state *xa_new(void) { return (xa_state *)calloc(1...
- `xa_add_ext` (function) [`src/ext_api.c:175`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L175) `int xa_add_ext(xa_state *s, uint16_t ext, const char *manifest, size_t len)`
- `ok_json` (function) [`src/ext_api.c:213`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L213) `static void ok_json(xa_result *o, xb *b)`
- `fail` (function) [`src/ext_api.c:219`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L219) `static int fail(xa_result *o, const char *msg)`
- `answer` (function) [`src/ext_api.c:228`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L228) `static int answer(xa_result *o, const char *json)`
- `answer_b` (function) [`src/ext_api.c:236`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L236) `static int answer_b(xa_result *o, xb *b)`
- `area_find` (function) [`src/ext_api.c:244`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L244) `static long area_find(const xa_area *a, const char *k, size_t kl)`
- `put_kv` (function) [`src/ext_api.c:250`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L250) `static void put_kv(xb *b, int *first, const char *k, size_t kl, const char *v, size_t vl)`
- `st_get` (function) [`src/ext_api.c:258`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L258) `static int st_get(xa_area *a, const jsl_doc *d, int arg, xa_result *o)`
- `put_change` (function) [`src/ext_api.c:296`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L296) `static void put_change(xb *ch, const char *k, size_t kl, const char *ov, size_t ol, const char *n...` -- if (v == NULL) { free(b.p); return -1; } put_kv(&b, &first, k, kl, v, vl); free(v); } } } else { free(b.p); return...
- `st_set` (function) [`src/ext_api.c:306`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L306) `static int st_set(xa_area *a, const jsl_doc *d, int arg, xa_result *o, xb *ch)`
- `area_drop` (function) [`src/ext_api.c:355`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L355) `static void area_drop(xa_area *a, long i)`
- `st_remove` (function) [`src/ext_api.c:363`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L363) `static int st_remove(xa_area *a, const jsl_doc *d, int arg, xa_result *o, xb *ch)`
- `st_op` (function) [`src/ext_api.c:378`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L378) `static int st_op(xa_area *a, const char *what, const jsl_doc *d, int a0, xa_result *o, xb *ch)`
- `storage` (function) [`src/ext_api.c:386`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L386) `static int storage(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `covers` (function) [`src/ext_api.c:430`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L430) `static int covers(const xa_sl *origins, const char *want)`
- `permissions` (function) [`src/ext_api.c:448`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L448) `static int permissions(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `rules_has` (function) [`src/ext_api.c:467`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L467) `static int rules_has(const xa_rules *r, long id)`
- `rules_get` (function) [`src/ext_api.c:472`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L472) `static int rules_get(const xa_rules *r, const jsl_doc *d, int filter, xa_result *o)`
- `rules_update` (function) [`src/ext_api.c:490`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L490) `static int rules_update(xa_rules *r, const jsl_doc *d, int opt, xa_result *o)`
- `dnr` (function) [`src/ext_api.c:541`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L541) `static int dnr(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `cs_find` (function) [`src/ext_api.c:588`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L588) `static long cs_find(const xa_ext *x, const char *id)`
- `cs_take` (function) [`src/ext_api.c:594`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L594) `static int cs_take(const jsl_doc *d, int c, xa_cs *cs, const char **why)` -- if (strcmp(what, "getAvailableStaticRuleCount") == 0) return answer(o, "30000"); if (strcmp(what, "getMatchedRules")...
- `put_cs` (function) [`src/ext_api.c:621`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L621) `static void put_cs(xb *b, const xa_cs *c, int manifest)`
- `cs_register` (function) [`src/ext_api.c:644`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L644) `static int cs_register(xa_ext *x, const jsl_doc *d, int list, int update, xa_result *o)` -- if (c->run_at[0]) { puts_(b, ",\"run_at\":"); put_str(b, c->run_at, strlen(c->run_at)); } } else { int any = 0; if...
- `wanted` (function) [`src/ext_api.c:696`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L696) `static int wanted(const jsl_doc *d, int filter, const char *id)`
- `inject` (function) [`src/ext_api.c:708`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L708) `static int inject(const jsl_doc *d, int det, int css, xa_result *o)` -- executeScript / insertCSS: Chrome's InjectionDetails / CSSInjection. "code" is what the worker * built from...
- `scripting` (function) [`src/ext_api.c:754`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L754) `static int scripting(xa_ext *x, const char *what, const jsl_doc *d, int args, xa_result *o)`
- `tab_visible` (function) [`src/ext_api.c:794`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L794) `static int tab_visible(const xa_ext *x, const char *url)` -- Chrome: a tab's url and title are the extension's to see with "tabs" or a host permission * covering that URL.
- `put_tab` (function) [`src/ext_api.c:801`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L801) `static void put_tab(xb *b, const xa_ext *x, const xa_tabrec *t)`
- `tab_passes` (function) [`src/ext_api.c:817`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L817) `static int tab_passes(const xa_ext *x, const xa_tabrec *t, const jsl_doc *d, int q)` -- snprintf(head, sizeof head, "{\"id\":%u,\"index\":%d,\"windowId\":1,", (unsigned)t->id, t->index); puts_(b, head)...
- `tabs` (function) [`src/ext_api.c:843`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L843) `static int tabs(const xa_state *s, const xa_ext *x, const char *what, const jsl_doc *d, int args,...`
- `xa_set_tabs` (function) [`src/ext_api.c:874`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L874) `int xa_set_tabs(xa_state *s, const xa_tab *t, size_t n)`
- `xa_call` (function) [`src/ext_api.c:894`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L894) `int xa_call(xa_state *s, uint16_t ext, const char *call, size_t len, xa_result *out)`
- `xa_wire` (function) [`src/ext_api.c:926`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L926) `int xa_wire(xa_state *s, uint16_t ext, const char *d, size_t len, char **reply, size_t *rlen,
   ...`
- `xa_inject_message` (function) [`src/ext_api.c:970`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L970) `char *xa_inject_message(int css, const char *text, size_t len, size_t *out_len)`
- `xa_result_free` (function) [`src/ext_api.c:982`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L982) `void xa_result_free(xa_result *r)`
- `xa_scripts_manifest` (function) [`src/ext_api.c:991`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L991) `char *xa_scripts_manifest(const xa_state *s, uint16_t ext, size_t *len)`
- `xa_net_state` (function) [`src/ext_api.c:1004`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L1004) `int xa_net_state(const xa_state *s, uint16_t ext, char **ids, size_t *ids_len, char **rules, size...`
- `put_u32` (function) [`src/ext_api.c:1040`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L1040) `static void put_u32(xb *b, size_t v)`
- `get_u32` (function) [`src/ext_api.c:1045`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L1045) `static uint32_t get_u32(const uint8_t *p)`
- `xa_storage_dump` (function) [`src/ext_api.c:1049`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L1049) `uint8_t *xa_storage_dump(const xa_state *s, uint16_t ext, size_t *len)`
- `xa_storage_restore` (function) [`src/ext_api.c:1072`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_api.c#L1072) `int xa_storage_restore(xa_state *s, uint16_t ext, const uint8_t *img, size_t len)`

## src/ext_host.c
Depends on: [`include/ext_host.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/ext_host.h), [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/tab.h), [`include/webext.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/webext.h), [`include/webext_store.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/webext_store.h)
- `now_ms` (function) [`src/ext_host.c:54`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L54) `static uint64_t now_ms(void)`
- `emit_locked` (function) [`src/ext_host.c:61`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L61) `static void emit_locked(xh_group *g, uint16_t ext, const char *data, size_t len)` -- int             efd; xh_host        *h[WX_MAX_EXTS]; size_t          n; xh_out          out[XH_MAX_OUTBOX]; size_t...
- `collect` (function) [`src/ext_host.c:79`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L79) `static int collect(xh_host *h, tab_page *p)` -- if (len == (size_t)-1 || (c = (char *)malloc(len + 1)) == NULL) return; memcpy(c, data, len); c[len] = '\0'; }...
- `host_main` (function) [`src/ext_host.c:126`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L126) `static void *host_main(void *arg)`
- `xh_group_start` (function) [`src/ext_host.c:201`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L201) `xh_group *xh_group_start(const wxs_store *s, int verbose)`
- `xh_group_fd` (function) [`src/ext_host.c:235`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L235) `int xh_group_fd(const xh_group *g)`
- `host_of` (function) [`src/ext_host.c:237`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L237) `static xh_host *host_of(const xh_group *g, uint16_t ext)`
- `xh_group_has` (function) [`src/ext_host.c:243`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L243) `int xh_group_has(const xh_group *g, uint16_t ext)`
- `xh_group_post` (function) [`src/ext_host.c:252`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L252) `int xh_group_post(xh_group *g, uint16_t ext, const char *data, size_t len)`
- `xh_group_take` (function) [`src/ext_host.c:267`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L267) `size_t xh_group_take(xh_group *g, xh_out *out, size_t cap)`
- `xh_group_free` (function) [`src/ext_host.c:282`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_host.c#L282) `void xh_group_free(xh_group *g)`

## src/ext_msg.c
Depends on: [`include/ext_msg.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/ext_msg.h)
- `kind_ok` (function) [`src/ext_msg.c:11`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L11) `static int kind_ok(char k)`
- `xm_parse` (function) [`src/ext_msg.c:13`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L13) `int xm_parse(const char *d, size_t len, xm_parsed *out)`
- `xm_format` (function) [`src/ext_msg.c:36`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L36) `size_t xm_format(char kind, uint64_t n, const char *json, size_t jl, char *out, size_t cap)`
- `xm_init` (function) [`src/ext_msg.c:47`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L47) `void xm_init(xm_router *x)`
- `xm_open` (function) [`src/ext_msg.c:51`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L51) `uint64_t xm_open(xm_router *x, xm_dir dir, uint32_t from_uid, uint32_t to_uid, uint64_t local,
  ...`
- `xm_close` (function) [`src/ext_msg.c:72`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L72) `int xm_close(xm_router *x, uint64_t id, uint32_t replier_uid, uint16_t ext, xm_req *out)`
- `drop_where` (function) [`src/ext_msg.c:85`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L85) `static size_t drop_where(xm_router *x, int bg, uint32_t uid, uint16_t ext, xm_req *out, size_t cap)`
- `xm_gone` (function) [`src/ext_msg.c:107`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L107) `size_t xm_gone(xm_router *x, uint32_t uid, xm_req *out, size_t cap)`
- `xm_bg_gone` (function) [`src/ext_msg.c:112`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L112) `size_t xm_bg_gone(xm_router *x, uint16_t ext, xm_req *out, size_t cap)`
- `xm_ports_live` (function) [`src/ext_msg.c:116`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L116) `size_t xm_ports_live(const xm_router *x)`
- `port_of_window` (function) [`src/ext_msg.c:123`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L123) `static xm_port *port_of_window(xm_router *x, uint32_t uid, uint16_t ext, uint64_t local)`
- `port_of_bg` (function) [`src/ext_msg.c:129`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L129) `static xm_port *port_of_bg(xm_router *x, uint16_t ext, uint64_t id)`
- `xm_live` (function) [`src/ext_msg.c:135`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L135) `size_t xm_live(const xm_router *x)`
- `deliver` (function) [`src/ext_msg.c:144`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L144) `static int deliver(xm_delivery *o, int to_bg, uint32_t uid, uint16_t ext, char kind, uint64_t n,
...`
- `json_str` (function) [`src/ext_msg.c:163`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L163) `static size_t json_str(const char *s, char *out, size_t cap)` -- char *p = (char *)malloc(need); if (p == NULL) return 0; int h = snprintf(p, 32, "%c\t%llu\t", kind, (unsigned long...
- `sender_json` (function) [`src/ext_msg.c:184`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L184) `static size_t sender_json(const xm_sender *s, char *out, size_t cap)` -- if (*u == '"' || *u == '\\') { out[k++] = '\\'; out[k++] = (char)*u; } else if (*u < 0x20 || *u == 0x7f) { out[k++]...
- `xm_from_window` (function) [`src/ext_msg.c:192`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L192) `int xm_from_window(xm_router *x, const xm_sender *s, uint16_t ext, const char *d, size_t len,
   ...`
- `xm_from_bg` (function) [`src/ext_msg.c:234`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L234) `int xm_from_bg(xm_router *x, uint16_t ext, const char *d, size_t len, xm_delivery *out)`
- `xm_notice` (function) [`src/ext_msg.c:269`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L269) `int xm_notice(const xm_req *q, xm_delivery *out)`
- `xm_delivery_free` (function) [`src/ext_msg.c:278`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_msg.c#L278) `void xm_delivery_free(xm_delivery *d)`

## src/ext_persist.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/disk_store.h), [`include/ext_persist.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/ext_persist.h)
- `xp_file_name` (function) [`src/ext_persist.c:16`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_persist.c#L16) `int xp_file_name(const uint8_t key[LS_KEY_LEN], const char *ext_id, char out[XP_NAME_LEN + 1])`
- `path_of` (function) [`src/ext_persist.c:33`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_persist.c#L33) `static int path_of(const char *dir, const uint8_t key[LS_KEY_LEN], const char *id, char *p, size_...`
- `xp_load` (function) [`src/ext_persist.c:43`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_persist.c#L43) `xp_status xp_load(const char *profile_dir, const uint8_t key[LS_KEY_LEN], const char *ext_id,
   ...`
- `xp_save` (function) [`src/ext_persist.c:59`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_persist.c#L59) `xp_status xp_save(const char *profile_dir, const uint8_t key[LS_KEY_LEN], const char *ext_id,
   ...`
- `xp_free` (function) [`src/ext_persist.c:66`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/ext_persist.c#L66) `void xp_free(uint8_t *buf, size_t len)`

## src/fb_cmdline.c
Depends on: [`include/fb_cmdline.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/fb_cmdline.h), [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/fb_panes.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/freebug.h)
- `dup_n` (function) [`src/fb_cmdline.c:10`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L10) `static char *dup_n(const char *s, size_t n)`
- `fbc_history_init` (function) [`src/fb_cmdline.c:19`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L19) `void fbc_history_init(fbc_history *h)`
- `fbc_history_free` (function) [`src/fb_cmdline.c:23`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L23) `void fbc_history_free(fbc_history *h)`
- `fbc_history_push` (function) [`src/fb_cmdline.c:32`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L32) `int fbc_history_push(fbc_history *h, const char *text, size_t len)`
- `fbc_history_prev` (function) [`src/fb_cmdline.c:53`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L53) `const char *fbc_history_prev(fbc_history *h, const char *cur, size_t curlen)`
- `fbc_history_next` (function) [`src/fb_cmdline.c:63`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L63) `const char *fbc_history_next(fbc_history *h)`
- `path_char` (function) [`src/fb_cmdline.c:70`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L70) `static int path_char(char c)`
- `fbc_complete_split` (function) [`src/fb_cmdline.c:74`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L74) `long fbc_complete_split(const char *text, size_t n, char *base, size_t cap, size_t *prefix_off)`
- `fbc_names_expr` (function) [`src/fb_cmdline.c:95`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L95) `size_t fbc_names_expr(const char *base, char *out, size_t cap)`
- `fbc_complete_pick` (function) [`src/fb_cmdline.c:118`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L118) `size_t fbc_complete_pick(const char *names, const char *prefix, size_t plen,
                    ...`
- `fbc_filter_passes` (function) [`src/fb_cmdline.c:159`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L159) `int fbc_filter_passes(int filter, int level)`
- `fbc_filter_next` (function) [`src/fb_cmdline.c:168`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L168) `int fbc_filter_next(int filter)`
- `fbc_filter_label` (function) [`src/fb_cmdline.c:173`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_cmdline.c#L173) `const char *fbc_filter_label(int filter)`

## src/fb_panes.c
Depends on: [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/fb_panes.h)
- `tab_ok` (function) [`src/fb_panes.c:110`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L110) `static int tab_ok(int tab)`
- `fbp_tab_label` (function) [`src/fb_panes.c:112`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L112) `const char *fbp_tab_label(int tab)`
- `ieq` (function) [`src/fb_panes.c:114`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L114) `static int ieq(const char *a, const char *b)`
- `fbp_tab_from_name` (function) [`src/fb_panes.c:123`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L123) `int fbp_tab_from_name(const char *name)`
- `fbp_tab_wrap` (function) [`src/fb_panes.c:130`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L130) `int fbp_tab_wrap(int tab, int dir)`
- `fbp_tab_span` (function) [`src/fb_panes.c:136`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L136) `void fbp_tab_span(int tab, double cell_w, double pad_cells, double *x, double *w)`
- `fbp_tab_at` (function) [`src/fb_panes.c:145`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L145) `int fbp_tab_at(double px, double cell_w, double pad_cells)`
- `fbp_is_pane` (function) [`src/fb_panes.c:155`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L155) `int fbp_is_pane(int tab)`
- `fbp_js_quote` (function) [`src/fb_panes.c:157`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L157) `size_t fbp_js_quote(const char *s, size_t n, char *out, size_t cap)`
- `fbp_expr` (function) [`src/fb_panes.c:186`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fb_panes.c#L186) `size_t fbp_expr(int tab, const char *sel, size_t n, char *out, size_t cap)`

## src/find_text.c
Depends on: [`include/find_text.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/find_text.h)
- `ft_fold` (function) [`src/find_text.c:13`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L13) `uint32_t ft_fold(uint32_t cp)`
- `is_ws` (function) [`src/find_text.c:33`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L33) `static int is_ws(uint32_t cp)`
- `decode` (function) [`src/find_text.c:40`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L40) `static size_t decode(const unsigned char *s, size_t n, uint32_t *cp)` -- if (cp >= 0x391u && cp <= 0x3A9u && cp != 0x3A2u) return cp + 0x20u; if (cp == 0x3C2u) return 0x3C3u...
- `ft_compile` (function) [`src/find_text.c:59`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L59) `size_t ft_compile(const char *q, size_t qlen, uint32_t *out, size_t cap)`
- `piece_len` (function) [`src/find_text.c:78`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L78) `static size_t piece_len(const ft_piece *p)`
- `settle` (function) [`src/find_text.c:81`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L81) `static int settle(const ft_piece *p, size_t n, ft_pos *pos)` -- if (is_ws(cp)) { pending_space = (n > 0); continue; } if (pending_space) { if (n + 1 >= cap) break; out[n++] = ' '...
- `peek` (function) [`src/find_text.c:92`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L92) `static uint32_t peek(const ft_piece *p, ft_pos pos, size_t *adv)` -- static size_t piece_len(const ft_piece *p) { return p->text != NULL ? p->len : 0; } /* Moves pos onto a readable byte.
- `match_at` (function) [`src/find_text.c:100`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L100) `static int match_at(const ft_piece *p, size_t n, ft_pos s, const uint32_t *q, size_t qn,
        ...` -- if (pos->piece < n && p[pos->piece].gap_before) gap = 1; } return pos->piece < n ? gap : -1; } /* Reads the code...
- `ft_search` (function) [`src/find_text.c:127`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L127) `ft_status ft_search(const ft_piece *pieces, size_t n, const uint32_t *q, size_t qn,
             ...`
- `ft_spans` (function) [`src/find_text.c:158`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L158) `size_t ft_spans(const ft_piece *pieces, size_t n, const ft_match *m, size_t nm,
                f...`
- `ft_step` (function) [`src/find_text.c:180`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/find_text.c#L180) `long ft_step(long cur, size_t n, int dir)`

## src/flex_layout.c
Depends on: [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/flex_layout.h)
- `FX_MAX_ITEMS` (function) [`src/flex_layout.c:5`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L5) `* bounded by FX_MAX_ITEMS (no VLAs). The flex algorithm follows the CSS single-line * model (9.7): grow distributes...`
- `nn` (function) [`src/flex_layout.c:20`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L20) `static double nn(double v)` -- model (9.7): grow distributes positive free space by grow factor and shrink distributes negative free space by...
- `fx_hypothetical` (function) [`src/flex_layout.c:24`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L24) `double fx_hypothetical(double basis, double min, double max)`
- `resolve_flexible` (function) [`src/flex_layout.c:32`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L32) `static void resolve_flexible(const fx_item *items, size_t n, double inner, fx_result *out)` -- Resolving flexible lengths, CSS Flexbox 9.7 steps 1-5: sizes go to out[i].size.
- `fx_flex_line` (function) [`src/flex_layout.c:88`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L88) `fx_status fx_flex_line(const fx_item *items, size_t n, double avail, double gap,
                ...`
- `fx_grid_columns` (function) [`src/flex_layout.c:137`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L137) `fx_status fx_grid_columns(double avail, size_t ncols, double gap,
                          doubl...`
- `fx_grid_column_count` (function) [`src/flex_layout.c:142`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L142) `int fx_grid_column_count(int flow, int cols, int rows, size_t items)`
- `fx_autofill_count` (function) [`src/flex_layout.c:150`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L150) `size_t fx_autofill_count(double avail, double gap, double minw)`
- `fx_grid_columns_weighted` (function) [`src/flex_layout.c:160`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L160) `fx_status fx_grid_columns_weighted(double avail, size_t ncols, double gap,
                      ...`
- `fx_grid_columns_minmax` (function) [`src/flex_layout.c:194`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L194) `fx_status fx_grid_columns_minmax(double avail, size_t ncols, double gap,
                        ...`
- `fx_grid_place_span` (function) [`src/flex_layout.c:264`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L264) `fx_status fx_grid_place_span(size_t nitems, size_t ncols, const int *span,
                      ...`
- `fx_grid_area_hash` (function) [`src/flex_layout.c:406`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L406) `unsigned fx_grid_area_hash(const char *name)`
- `area_token_is_null_cell` (function) [`src/flex_layout.c:430`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L430) `static int area_token_is_null_cell(const char *tok, size_t len)` -- 0 is reserved for "no name" (the null cell token), so a name that hashes to * it is nudged; the alternative is a...
- `fx_grid_areas_parse` (function) [`src/flex_layout.c:436`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L436) `fx_status fx_grid_areas_parse(const char *tmpl, fx_area_map *out)`
- `fx_grid_area_rect` (function) [`src/flex_layout.c:511`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L511) `fx_status fx_grid_area_rect(const fx_area_map *m, unsigned name,
                            int ...`
- `float_pack_impl` (function) [`src/flex_layout.c:553`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L553) `static fx_status float_pack_impl(const double *width, const int *side, size_t n,
                ...` -- Shared packer: wrap == 0 is the single-row v1 contract (overflow clamps in place); wrap != 0 starts a new row...
- `fx_float_insets` (function) [`src/flex_layout.c:598`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L598) `fx_status fx_float_insets(const fx_float_rect *r, size_t n, double y, double h,
                 ...`
- `fx_float_pack` (function) [`src/flex_layout.c:638`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L638) `fx_status fx_float_pack(const double *width, const int *side, size_t n,
                        d...`
- `fx_float_pack_wrap` (function) [`src/flex_layout.c:643`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L643) `fx_status fx_float_pack_wrap(const double *width, const int *side, size_t n,
                    ...`
- `fx_float_pack_mq` (function) [`src/flex_layout.c:660`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L660) `fx_status fx_float_pack_mq(const double *width, const int *side,
                           const...`
- `fx_grid_cell` (function) [`src/flex_layout.c:692`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L692) `void fx_grid_cell(size_t index, size_t ncols, size_t *row, size_t *col)`
- `fx_auto_margins` (function) [`src/flex_layout.c:704`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L704) `fx_status fx_auto_margins(fx_result *res, size_t n, const unsigned char *auto_l,
                ...` -- } void fx_grid_cell(size_t index, size_t ncols, size_t *row, size_t *col) { if (row == NULL || col == NULL) return...
- `fx_auto_min_size` (function) [`src/flex_layout.c:727`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L727) `double fx_auto_min_size(double min_content, double basis, double author_min,
                    ...`
- `fx_multicol_used` (function) [`src/flex_layout.c:744`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L744) `fx_status fx_multicol_used(double avail_w, int column_count, double column_width,
               ...`
- `fx_multicol_balance` (function) [`src/flex_layout.c:781`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L781) `fx_status fx_multicol_balance(const double *heights, size_t n, int ncol,
                        ...`
- `fx_justify_name` (function) [`src/flex_layout.c:812`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L812) `const char *fx_justify_name(fx_justify j)`
- `fx_column_place` (function) [`src/flex_layout.c:824`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L824) `fx_status fx_column_place(const double *h, const double *grow, size_t n, double gap,
            ...`
- `fx_column_place_m` (function) [`src/flex_layout.c:831`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L831) `fx_status fx_column_place_m(const double *h, const double *grow, const int *mauto,
              ...`
- `fx_cross_offset` (function) [`src/flex_layout.c:892`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L892) `double fx_cross_offset(double avail, double w, int align, int mauto_l, int mauto_r)`
- `gl_ws` (function) [`src/flex_layout.c:904`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L904) `static int gl_ws(char c)` -- } double fx_cross_offset(double avail, double w, int align, int mauto_l, int mauto_r) { double room = avail - w; if...
- `gl_lower` (function) [`src/flex_layout.c:908`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L908) `static int gl_lower(char c)`
- `gl_kw` (function) [`src/flex_layout.c:911`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L911) `static int gl_kw(const char *p, const char *end, const char *kw)` -- if (mauto_r) return 0.0; if (align == 1) return room / 2.0; if (align == 2) return room; return 0.0; } /* ASCII...
- `gl_int` (function) [`src/flex_layout.c:921`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L921) `static int gl_int(const char *p, const char *end, long cap, long *out)` -- A CSS <integer> (optional sign, digits only) filling exactly [p, end).
- `gl_side_range` (function) [`src/flex_layout.c:936`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L936) `static int gl_side_range(const char *p, const char *end, int *out)` -- int neg = 0; if (p < end && (*p == '+' || *p == '-')) { neg = (*p == '-'); ++p; } if (p >= end) return 0; long v =...
- `fx_grid_line_side` (function) [`src/flex_layout.c:959`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L959) `int fx_grid_line_side(const char *s, int *out)`
- `fx_grid_line_parse` (function) [`src/flex_layout.c:967`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L967) `int fx_grid_line_parse(const char *v, int *start, int *end)`
- `gl_is_span` (function) [`src/flex_layout.c:984`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L984) `static int gl_is_span(int v)`
- `gl_is_line` (function) [`src/flex_layout.c:985`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L985) `static int gl_is_line(int v)`
- `fx_grid_line_resolve` (function) [`src/flex_layout.c:987`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L987) `void fx_grid_line_resolve(int start, int end, int ntracks, int *pos0, int *span)`
- `fx_col_free_split` (function) [`src/flex_layout.c:1029`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/flex_layout.c#L1029) `fx_status fx_col_free_split(double free_px, const int *grow, const int *mauto, size_t n,
        ...`

## src/fmp4.c
Depends on: [`include/fmp4.h`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/include/fmp4.h)
- `be32` (function) [`src/fmp4.c:19`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L19) `static uint32_t be32(const uint8_t *p)`
- `be64` (function) [`src/fmp4.c:22`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L22) `static uint64_t be64(const uint8_t *p)`
- `flags24` (function) [`src/fmp4.c:23`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L23) `static uint32_t flags24(const uint8_t *p)`
- `box_at` (function) [`src/fmp4.c:29`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L29) `static int box_at(const uint8_t *p, size_t n, box *b)` -- The box at the front of p[0..n): 1 complete, 0 needs more bytes, -1 impossible.
- `is` (function) [`src/fmp4.c:46`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L46) `static int is(const box *b, const char *t)`
- `to_us` (function) [`src/fmp4.c:49`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L49) `static int to_us(int64_t v, uint32_t timescale, int64_t *out)` -- if (n < 16) return 0; size = be64(p + 8); hdr = 16; } if (size < hdr || size > F4_MAX_SEGMENT) return -1;   /* size...
- `mvhd` (function) [`src/fmp4.c:59`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L59) `static void mvhd(walk *wk, const box *b)`
- `mehd` (function) [`src/fmp4.c:69`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L69) `static void mehd(walk *wk, const box *b)`
- `tkhd` (function) [`src/fmp4.c:77`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L77) `static void tkhd(f4_track *t, const box *b, uint32_t *w, uint32_t *h)`
- `mdhd` (function) [`src/fmp4.c:85`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L85) `static void mdhd(f4_track *t, const box *b)`
- `elst` (function) [`src/fmp4.c:92`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L92) `static void elst(f4_track *t, const box *b)` -- const uint8_t *p = b->body; if (b->body_len < 4) return; size_t id_at = p[0] == 1 ?
- `track_by_id` (function) [`src/fmp4.c:102`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L102) `static f4_track *track_by_id(f4_init *in, uint32_t id)`
- `moov_walk` (function) [`src/fmp4.c:108`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L108) `static void moov_walk(walk *wk, const uint8_t *p, size_t n, int depth, f4_track *t, uint32_t *w, ...` -- if (b->body_len < 8) return; size_t entry = p[0] == 1 ?
- `add_ok` (function) [`src/fmp4.c:151`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L151) `static int add_ok(int64_t a, int64_t b, int64_t *out)`
- `trun` (function) [`src/fmp4.c:157`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L157) `static int trun(span *s, const box *b, uint32_t dflt)`
- `traf` (function) [`src/fmp4.c:194`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L194) `static int traf(const uint8_t *p, size_t n, f4_init *in, f4_seg *seg, int *any)`
- `media` (function) [`src/fmp4.c:231`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L231) `static f4_kind media(const box *moof, f4_init *in, f4_seg *seg)`
- `f4_next` (function) [`src/fmp4.c:244`](https://github.com/grisuno/FreeDom/blob/b5d479a142d768b8e033836fe24c680c42568cac/src/fmp4.c#L244) `f4_kind f4_next(const uint8_t *d, size_t n, f4_init *init, f4_seg *seg)`


Next: [API_p13.md](Agent-API_p13)
