# API (page 8 of 13)
Previous: [API_p7.md](Agent-API_p7)

## src/dom.c
Depends on: [`include/css_chain.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/css_chain.h), [`include/css_select.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/css_select.h), [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/dom.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/html_parse.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/util.h)
- `to_lower_buf` (function) [`src/dom.c:33`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L33) `static int to_lower_buf(const char *s, size_t n, char *out, size_t outcap)` -- #include <stdint.h> #include <stdlib.h> #include <string.h> #include <lexbor/dom/dom.h> #include...
- `ptr_hash` (function) [`src/dom.c:45`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L45) `static size_t ptr_hash(const void *p)`
- `sm_entry_append` (function) [`src/dom.c:70`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L70) `static int sm_entry_append(sm_entry *e, dom_node_id id)`
- `sm_grow` (function) [`src/dom.c:82`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L82) `static int sm_grow(strmap *m)`
- `sm_put` (function) [`src/dom.c:99`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L99) `static int sm_put(strmap *m, const char *key, size_t klen, dom_node_id id)`
- `sm_find` (function) [`src/dom.c:127`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L127) `static const sm_entry *sm_find(const strmap *m, const char *key, size_t klen)`
- `sm_free` (function) [`src/dom.c:139`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L139) `static void sm_free(strmap *m)`
- `pm_grow` (function) [`src/dom.c:166`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L166) `static int pm_grow(ptrmap *m)`
- `pm_put` (function) [`src/dom.c:183`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L183) `static int pm_put(ptrmap *m, const void *key, dom_node_id id)`
- `pm_get` (function) [`src/dom.c:200`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L200) `static int pm_get(const ptrmap *m, const void *key, dom_node_id *out)`
- `pm_free` (function) [`src/dom.c:211`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L211) `static void pm_free(ptrmap *m)`
- `node_next` (function) [`src/dom.c:233`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L233) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- struct dom_index { lxb_dom_node_t      **nodes;    /* arena: id -> element node, in document order size_t...
- `valid` (function) [`src/dom.c:243`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L243) `static int valid(const dom_index *idx, dom_node_id n)`
- `index_element` (function) [`src/dom.c:255`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L255) `static int index_element(dom_index *idx, lxb_dom_element_t *el, dom_node_id id)` -- A handle that is an ELEMENT: every element-only operation (tag, attributes, selectors, innerHTML, being a parent)...
- `dom_build` (function) [`src/dom.c:292`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L292) `dom_status dom_build(const hp_document *doc, dom_index **out)`
- `dom_free` (function) [`src/dom.c:333`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L333) `void dom_free(dom_index *idx)`
- `dom_mutation_count` (function) [`src/dom.c:345`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L345) `uint64_t dom_mutation_count(const dom_index *idx)`
- `dom_node_count` (function) [`src/dom.c:349`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L349) `size_t dom_node_count(const dom_index *idx)`
- `node_in_document` (function) [`src/dom.c:357`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L357) `static int node_in_document(const lxb_dom_node_t *node)` -- 1 when `node` is in the document tree (its topmost ancestor is the document node).
- `dom_get_element_by_id` (function) [`src/dom.c:363`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L363) `dom_node_id dom_get_element_by_id(const dom_index *idx, const char *id)`
- `dom_get_connected_by_id` (function) [`src/dom.c:369`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L369) `dom_node_id dom_get_connected_by_id(const dom_index *idx, const char *id)`
- `copy_ids` (function) [`src/dom.c:392`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L392) `static size_t copy_ids(const sm_entry *e, dom_node_id *out, size_t cap)`
- `dom_get_by_tag` (function) [`src/dom.c:399`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L399) `size_t dom_get_by_tag(const dom_index *idx, const char *tag,
                      dom_node_id *o...`
- `dom_get_by_class` (function) [`src/dom.c:408`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L408) `size_t dom_get_by_class(const dom_index *idx, const char *cls,
                        dom_node_i...`
- `id_of` (function) [`src/dom.c:421`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L421) `static dom_node_id id_of(const dom_index *idx, const lxb_dom_node_t *node)` -- Max complex selectors in one comma-separated list.
- `parse_selector_list` (function) [`src/dom.c:431`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L431) `static size_t parse_selector_list(const char *sel, css_sel *out, size_t cap)` -- Parses a selector list "a, b, c" into up to cap css_sel.
- `node_matches_any` (function) [`src/dom.c:464`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L464) `static int node_matches_any(const lxb_dom_node_t *cn,
                            const css_sel *...` -- s.order = (int)n; s.rule = 0; out[n++] = s; } } start = i + 1; } break; default: break; } } return n; } /* Nonzero...
- `count` (function) [`src/dom.c:472`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L472) `* count (may exceed cap), and returns DOM_NODE_NONE. */
static dom_node_id qs_walk(const dom_inde...`
- `dom_query_selector` (function) [`src/dom.c:502`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L502) `dom_node_id dom_query_selector(const dom_index *idx, dom_node_id root,
                          ...`
- `dom_query_selector_all` (function) [`src/dom.c:511`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L511) `size_t dom_query_selector_all(const dom_index *idx, dom_node_id root,
                           ...`
- `dom_matches` (function) [`src/dom.c:522`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L522) `int dom_matches(const dom_index *idx, dom_node_id node, const char *selector)`
- `dom_closest` (function) [`src/dom.c:531`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L531) `dom_node_id dom_closest(const dom_index *idx, dom_node_id node,
                        const cha...`
- `dom_document_position` (function) [`src/dom.c:547`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L547) `size_t dom_document_position(const dom_index *idx, dom_node_id node)`
- `dom_precedes` (function) [`src/dom.c:552`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L552) `int dom_precedes(const dom_index *idx, dom_node_id a, dom_node_id b)`
- `dom_node_at` (function) [`src/dom.c:557`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L557) `dom_node_id dom_node_at(const dom_index *idx, size_t position)`
- `dom_parent` (function) [`src/dom.c:562`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L562) `dom_node_id dom_parent(const dom_index *idx, dom_node_id node)`
- `dom_first_child` (function) [`src/dom.c:572`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L572) `dom_node_id dom_first_child(const dom_index *idx, dom_node_id node)`
- `dom_next_sibling` (function) [`src/dom.c:580`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L580) `dom_node_id dom_next_sibling(const dom_index *idx, dom_node_id node)`
- `dom_tag_name` (function) [`src/dom.c:588`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L588) `const char *dom_tag_name(const dom_index *idx, dom_node_id node, size_t *len)`
- `dom_get_attribute` (function) [`src/dom.c:599`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L599) `const char *dom_get_attribute(const dom_index *idx, dom_node_id node,
                           ...`
- `dom_attribute_names` (function) [`src/dom.c:621`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L621) `size_t dom_attribute_names(const dom_index *idx, dom_node_id node,
                           con...`
- `dom_text_content` (function) [`src/dom.c:639`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L639) `const char *dom_text_content(const dom_index *idx, dom_node_id node, size_t *len)`
- `dom_document_title` (function) [`src/dom.c:649`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L649) `const char *dom_document_title(const dom_index *idx, size_t *len)`
- `dom_set_text_content` (function) [`src/dom.c:662`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L662) `dom_status dom_set_text_content(dom_index *idx, dom_node_id node,
                               ...`
- `dom_set_document_title` (function) [`src/dom.c:697`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L697) `dom_status dom_set_document_title(dom_index *idx, const char *text, size_t len)`
- `idx_push` (function) [`src/dom.c:709`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L709) `static dom_status idx_push(dom_index *idx, lxb_dom_node_t *node, dom_node_id *out_id)` -- } dom_status dom_set_document_title(dom_index *idx, const char *text, size_t len) { if (idx != NULL)...
- `dom_create_element` (function) [`src/dom.c:727`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L727) `dom_status dom_create_element(dom_index *idx, const char *tag, dom_node_id *out_id)`
- `dom_append_child` (function) [`src/dom.c:747`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L747) `dom_status dom_append_child(dom_index *idx, dom_node_id parent, dom_node_id child)`
- `dom_remove_child` (function) [`src/dom.c:762`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L762) `dom_status dom_remove_child(dom_index *idx, dom_node_id parent, dom_node_id child)`
- `dom_set_attribute` (function) [`src/dom.c:771`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L771) `dom_status dom_set_attribute(dom_index *idx, dom_node_id node,
                             const...`
- `dom_remove_attribute` (function) [`src/dom.c:801`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L801) `dom_status dom_remove_attribute(dom_index *idx, dom_node_id node, const char *name)`
- `index_subtree` (function) [`src/dom.c:811`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L811) `static dom_status index_subtree(dom_index *idx, lxb_dom_node_t *sub)` -- } return DOM_OK; } dom_status dom_remove_attribute(dom_index *idx, dom_node_id node, const char *name) { if (idx !=...
- `dom_set_inner_html` (function) [`src/dom.c:821`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L821) `dom_status dom_set_inner_html(dom_index *idx, dom_node_id node,
                              con...`
- `ih_append` (function) [`src/dom.c:875`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L875) `static lxb_status_t ih_append(const lxb_char_t *data, size_t len, void *ctx)`
- `ih_free` (function) [`src/dom.c:902`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L902) `static void ih_free(ih_acc *a)`
- `dom_get_inner_html` (function) [`src/dom.c:929`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L929) `dom_status dom_get_inner_html(const dom_index *idx, dom_node_id node,
                           ...`
- `dom_insert_before` (function) [`src/dom.c:959`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L959) `dom_status dom_insert_before(dom_index *idx, dom_node_id parent, dom_node_id child,
             ...`
- `dom_clone_node` (function) [`src/dom.c:977`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L977) `dom_status dom_clone_node(dom_index *idx, dom_node_id node, int deep, dom_node_id *out_id)`
- `dom_move_children` (function) [`src/dom.c:991`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L991) `dom_status dom_move_children(dom_index *idx, dom_node_id src, dom_node_id parent,
               ...`
- `char_kind` (function) [`src/dom.c:1025`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1025) `static int char_kind(const lxb_dom_node_t *n)`
- `handle_of` (function) [`src/dom.c:1036`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1036) `static dom_node_id handle_of(dom_index *idx, lxb_dom_node_t *n)` -- /* --- text and comment nodes (spec/dom.md 9) --- static int char_kind(const lxb_dom_node_t *n) { switch (n->type) {...
- `dom_node_kind` (function) [`src/dom.c:1044`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1044) `int dom_node_kind(const dom_index *idx, dom_node_id node)`
- `dom_child_node` (function) [`src/dom.c:1048`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1048) `dom_node_id dom_child_node(dom_index *idx, dom_node_id node, int last)`
- `dom_sibling_node` (function) [`src/dom.c:1055`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1055) `dom_node_id dom_sibling_node(dom_index *idx, dom_node_id node, int prev)`
- `dom_create_char_node` (function) [`src/dom.c:1062`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1062) `dom_status dom_create_char_node(dom_index *idx, int kind, const char *text, size_t len,
         ...`
- `dom_handle_of_native` (function) [`src/dom.c:1076`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1076) `dom_node_id dom_handle_of_native(dom_index *idx, const void *native)`
- `dom_native_node` (function) [`src/dom.c:1082`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom.c#L1082) `const void *dom_native_node(const dom_index *idx, dom_node_id node)`

## src/dom_debug.c
Depends on: [`include/box_style.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/box_style.h), [`include/css.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/css.h), [`include/dom_debug.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/dom_debug.h), [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/flex_layout.h), [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/page_view.h)
- `dd_putc` (function) [`src/dom_debug.c:31`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L31) `static void dd_putc(dd_cursor *c, char ch)`
- `dd_emit` (function) [`src/dom_debug.c:36`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L36) `static void dd_emit(dd_cursor *c, const char *s, size_t len)`
- `dd_puts` (function) [`src/dom_debug.c:40`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L40) `static void dd_puts(dd_cursor *c, const char *s)`
- `dd_printf` (function) [`src/dom_debug.c:48`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L48) `static void dd_printf(dd_cursor *c, const char *fmt, ...)` -- Formats short fixed fields (ints, hex colours, fixed tokens) only; the variable hostile fields go through dd_field.
- `dd_w` (function) [`src/dom_debug.c:80`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L80) `static int dd_w(int v)` -- A border/outline width or radius that is unset (PV_LEN_UNSET) or negative reads as * 0 ("no border"); otherwise the...
- `dd_color` (function) [`src/dom_debug.c:83`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L83) `static void dd_color(dd_cursor *c, int rgb)` -- A border/outline width or radius that is unset (PV_LEN_UNSET) or negative reads as * 0 ("no border"); otherwise the...
- `dd_display_name` (function) [`src/dom_debug.c:88`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L88) `static const char *dd_display_name(int d)`
- `dd_justify_name` (function) [`src/dom_debug.c:96`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L96) `static const char *dd_justify_name(int j)`
- `dd_align_name` (function) [`src/dom_debug.c:108`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L108) `static const char *dd_align_name(int a)`
- `dd_position_name` (function) [`src/dom_debug.c:118`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L118) `static const char *dd_position_name(int p)`
- `dd_visibility_name` (function) [`src/dom_debug.c:129`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L129) `static const char *dd_visibility_name(int v)`
- `dd_mix_blend_name` (function) [`src/dom_debug.c:137`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L137) `static const char *dd_mix_blend_name(int m)`
- `dd_overflow_name` (function) [`src/dom_debug.c:157`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L157) `static const char *dd_overflow_name(int o)`
- `dd_cursor_name` (function) [`src/dom_debug.c:166`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L166) `static const char *dd_cursor_name(int c)`
- `dd_text_overflow_name` (function) [`src/dom_debug.c:199`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L199) `static const char *dd_text_overflow_name(int t)`
- `dd_inset` (function) [`src/dom_debug.c:204`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L204) `static int dd_inset(int v)` -- case CSS_CUR_PROGRESS:    return "progress"; case CSS_CUR_NO_DROP:     return "no-drop"; case CSS_CUR_VERTICAL_TEXT...
- `dd_object_fit_name` (function) [`src/dom_debug.c:208`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L208) `static const char *dd_object_fit_name(int o)`
- `dd_image_rendering_name` (function) [`src/dom_debug.c:219`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L219) `static const char *dd_image_rendering_name(int r)`
- `dd_border_style_name` (function) [`src/dom_debug.c:228`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L228) `static const char *dd_border_style_name(int s)`
- `dd_box_line` (function) [`src/dom_debug.c:261`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L261) `static void dd_box_line(dd_cursor *c, size_t id, const pv_box_def *b)`
- `dd_block_line` (function) [`src/dom_debug.c:323`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L323) `static void dd_block_line(dd_cursor *c, size_t i, const rd_block *b)`
- `dd_format` (function) [`src/dom_debug.c:400`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L400) `size_t dd_format(const rd_doc *doc, char *out, size_t cap)`
- `dd_format_css` (function) [`src/dom_debug.c:432`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/dom_debug.c#L432) `size_t dd_format_css(const rd_doc *doc, char *out, size_t cap)` -- } dd_puts(&c, "[blocks]\n"); for (size_t i = 0; i < nblocks; ++i) { const rd_block *b = rd_at(doc, i); if (b !=...

## src/download.c
Depends on: [`include/download.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/download.h), [`include/pdf_export.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/pdf_export.h)
- `lc` (function) [`src/download.c:13`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L13) `static int lc(int c)` -- download — pure helpers for "save this resource to disk".
- `ci_find` (function) [`src/download.c:19`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L19) `static const char *ci_find(const char *hay, const char *needle)` -- #include "download.h" #include "pdf_export.h"   /* pe_safe_basename: the single audited sanitizer #include <ctype.h>...
- `media_type` (function) [`src/download.c:33`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L33) `static void media_type(const char *content_type, char *buf, size_t bufsz)` -- Writes the lowercased media type of content_type (the part before ';', with * surrounding spaces trimmed) into buf.
- `dl_should_download` (function) [`src/download.c:47`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L47) `int dl_should_download(const char *content_type, const char *content_disposition)`
- `dl_ext_for_type` (function) [`src/download.c:58`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L58) `const char *dl_ext_for_type(const char *content_type)`
- `copy_span` (function) [`src/download.c:85`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L85) `static void copy_span(const char *src, const char *end, char *buf, size_t bufsz)` -- { "application/xhtml+xml",  ".html" }, { "text/plain",            ".txt"  }, { "image/png",             ".png"  }, {...
- `extract_disposition_name` (function) [`src/download.c:96`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L96) `static int extract_disposition_name(const char *cd, char *buf, size_t bufsz)` -- Extracts a filename candidate from a Content-Disposition value into buf.
- `extract_url_name` (function) [`src/download.c:134`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L134) `static int extract_url_name(const char *url, char *buf, size_t bufsz)` -- Extracts the last path segment of url (without ?query or #fragment) into buf. * Returns 1 if a non-empty candidate...
- `has_extension` (function) [`src/download.c:148`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L148) `static int has_extension(const char *name)` -- Does name already carry an extension (a '.' past the first byte with at least * one character after it)?
- `dl_pick_name` (function) [`src/download.c:153`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L153) `dl_status dl_pick_name(const char *url, const char *content_disposition,
                       c...`
- `dl_build_path` (function) [`src/download.c:195`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L195) `dl_status dl_build_path(const char *dir, const char *name, char *out, size_t outsz)`
- `dl_check_size` (function) [`src/download.c:213`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/download.c#L213) `dl_status dl_check_size(size_t len)`

## src/fb_cmdline.c
Depends on: [`include/fb_cmdline.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/fb_cmdline.h), [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/fb_panes.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/freebug.h)
- `dup_n` (function) [`src/fb_cmdline.c:10`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L10) `static char *dup_n(const char *s, size_t n)`
- `fbc_history_init` (function) [`src/fb_cmdline.c:19`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L19) `void fbc_history_init(fbc_history *h)`
- `fbc_history_free` (function) [`src/fb_cmdline.c:23`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L23) `void fbc_history_free(fbc_history *h)`
- `fbc_history_push` (function) [`src/fb_cmdline.c:32`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L32) `int fbc_history_push(fbc_history *h, const char *text, size_t len)`
- `fbc_history_prev` (function) [`src/fb_cmdline.c:53`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L53) `const char *fbc_history_prev(fbc_history *h, const char *cur, size_t curlen)`
- `fbc_history_next` (function) [`src/fb_cmdline.c:63`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L63) `const char *fbc_history_next(fbc_history *h)`
- `path_char` (function) [`src/fb_cmdline.c:70`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L70) `static int path_char(char c)`
- `fbc_complete_split` (function) [`src/fb_cmdline.c:74`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L74) `long fbc_complete_split(const char *text, size_t n, char *base, size_t cap, size_t *prefix_off)`
- `fbc_names_expr` (function) [`src/fb_cmdline.c:95`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L95) `size_t fbc_names_expr(const char *base, char *out, size_t cap)`
- `fbc_complete_pick` (function) [`src/fb_cmdline.c:118`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L118) `size_t fbc_complete_pick(const char *names, const char *prefix, size_t plen,
                    ...`
- `fbc_filter_passes` (function) [`src/fb_cmdline.c:159`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L159) `int fbc_filter_passes(int filter, int level)`
- `fbc_filter_next` (function) [`src/fb_cmdline.c:168`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L168) `int fbc_filter_next(int filter)`
- `fbc_filter_label` (function) [`src/fb_cmdline.c:173`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_cmdline.c#L173) `const char *fbc_filter_label(int filter)`

## src/fb_panes.c
Depends on: [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/fb_panes.h)
- `tab_ok` (function) [`src/fb_panes.c:110`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L110) `static int tab_ok(int tab)`
- `fbp_tab_label` (function) [`src/fb_panes.c:112`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L112) `const char *fbp_tab_label(int tab)`
- `ieq` (function) [`src/fb_panes.c:114`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L114) `static int ieq(const char *a, const char *b)`
- `fbp_tab_from_name` (function) [`src/fb_panes.c:123`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L123) `int fbp_tab_from_name(const char *name)`
- `fbp_tab_wrap` (function) [`src/fb_panes.c:130`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L130) `int fbp_tab_wrap(int tab, int dir)`
- `fbp_tab_span` (function) [`src/fb_panes.c:136`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L136) `void fbp_tab_span(int tab, double cell_w, double pad_cells, double *x, double *w)`
- `fbp_tab_at` (function) [`src/fb_panes.c:145`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L145) `int fbp_tab_at(double px, double cell_w, double pad_cells)`
- `fbp_is_pane` (function) [`src/fb_panes.c:155`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L155) `int fbp_is_pane(int tab)`
- `fbp_js_quote` (function) [`src/fb_panes.c:157`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L157) `size_t fbp_js_quote(const char *s, size_t n, char *out, size_t cap)`
- `fbp_expr` (function) [`src/fb_panes.c:186`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/fb_panes.c#L186) `size_t fbp_expr(int tab, const char *sel, size_t n, char *out, size_t cap)`

## src/flex_layout.c
Depends on: [`include/flex_layout.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/flex_layout.h)
- `nn` (function) [`src/flex_layout.c:19`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L19) `static double nn(double v)` -- bounded by FX_MAX_ITEMS (no VLAs).
- `fx_flex_line` (function) [`src/flex_layout.c:23`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L23) `fx_status fx_flex_line(const fx_item *items, size_t n, double avail, double gap,
                ...`
- `fx_grid_columns` (function) [`src/flex_layout.c:128`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L128) `fx_status fx_grid_columns(double avail, size_t ncols, double gap,
                          doubl...`
- `fx_grid_column_count` (function) [`src/flex_layout.c:133`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L133) `int fx_grid_column_count(int flow, int cols, int rows, size_t items)`
- `fx_autofill_count` (function) [`src/flex_layout.c:141`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L141) `size_t fx_autofill_count(double avail, double gap, double minw)`
- `fx_grid_columns_weighted` (function) [`src/flex_layout.c:151`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L151) `fx_status fx_grid_columns_weighted(double avail, size_t ncols, double gap,
                      ...`
- `fx_grid_place_span` (function) [`src/flex_layout.c:185`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L185) `fx_status fx_grid_place_span(size_t nitems, size_t ncols, const int *span,
                      ...`
- `fx_grid_area_hash` (function) [`src/flex_layout.c:327`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L327) `unsigned fx_grid_area_hash(const char *name)`
- `area_token_is_null_cell` (function) [`src/flex_layout.c:351`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L351) `static int area_token_is_null_cell(const char *tok, size_t len)` -- 0 is reserved for "no name" (the null cell token), so a name that hashes to * it is nudged; the alternative is a...
- `fx_grid_areas_parse` (function) [`src/flex_layout.c:357`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L357) `fx_status fx_grid_areas_parse(const char *tmpl, fx_area_map *out)`
- `fx_grid_area_rect` (function) [`src/flex_layout.c:432`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L432) `fx_status fx_grid_area_rect(const fx_area_map *m, unsigned name,
                            int ...`
- `float_pack_impl` (function) [`src/flex_layout.c:474`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L474) `static fx_status float_pack_impl(const double *width, const int *side, size_t n,
                ...` -- Shared packer: wrap == 0 is the single-row v1 contract (overflow clamps in place); wrap != 0 starts a new row...
- `fx_float_insets` (function) [`src/flex_layout.c:514`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L514) `fx_status fx_float_insets(const fx_float_rect *r, size_t n, double y, double h,
                 ...`
- `fx_float_pack` (function) [`src/flex_layout.c:554`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L554) `fx_status fx_float_pack(const double *width, const int *side, size_t n,
                        d...`
- `fx_float_pack_wrap` (function) [`src/flex_layout.c:559`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L559) `fx_status fx_float_pack_wrap(const double *width, const int *side, size_t n,
                    ...`
- `fx_grid_cell` (function) [`src/flex_layout.c:601`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L601) `void fx_grid_cell(size_t index, size_t ncols, size_t *row, size_t *col)`
- `fx_auto_margins` (function) [`src/flex_layout.c:613`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L613) `fx_status fx_auto_margins(fx_result *res, size_t n, const unsigned char *auto_l,
                ...` -- } void fx_grid_cell(size_t index, size_t ncols, size_t *row, size_t *col) { if (row == NULL || col == NULL) return...
- `fx_auto_min_size` (function) [`src/flex_layout.c:636`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L636) `double fx_auto_min_size(double min_content, double basis, double author_min,
                    ...`
- `fx_multicol_used` (function) [`src/flex_layout.c:653`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L653) `fx_status fx_multicol_used(double avail_w, int column_count, double column_width,
               ...`
- `fx_multicol_balance` (function) [`src/flex_layout.c:690`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L690) `fx_status fx_multicol_balance(const double *heights, size_t n, int ncol,
                        ...`
- `fx_justify_name` (function) [`src/flex_layout.c:721`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L721) `const char *fx_justify_name(fx_justify j)`
- `fx_column_place` (function) [`src/flex_layout.c:733`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L733) `fx_status fx_column_place(const double *h, const double *grow, size_t n, double gap,
            ...`
- `fx_column_place_m` (function) [`src/flex_layout.c:740`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L740) `fx_status fx_column_place_m(const double *h, const double *grow, const int *mauto,
              ...`
- `fx_cross_offset` (function) [`src/flex_layout.c:801`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L801) `double fx_cross_offset(double avail, double w, int align, int mauto_l, int mauto_r)`
- `gl_ws` (function) [`src/flex_layout.c:813`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L813) `static int gl_ws(char c)` -- } double fx_cross_offset(double avail, double w, int align, int mauto_l, int mauto_r) { double room = avail - w; if...
- `gl_lower` (function) [`src/flex_layout.c:817`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L817) `static int gl_lower(char c)`
- `gl_kw` (function) [`src/flex_layout.c:820`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L820) `static int gl_kw(const char *p, const char *end, const char *kw)` -- if (mauto_r) return 0.0; if (align == 1) return room / 2.0; if (align == 2) return room; return 0.0; } /* ASCII...
- `gl_int` (function) [`src/flex_layout.c:830`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L830) `static int gl_int(const char *p, const char *end, long cap, long *out)` -- A CSS <integer> (optional sign, digits only) filling exactly [p, end).
- `gl_side_range` (function) [`src/flex_layout.c:845`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L845) `static int gl_side_range(const char *p, const char *end, int *out)` -- int neg = 0; if (p < end && (*p == '+' || *p == '-')) { neg = (*p == '-'); ++p; } if (p >= end) return 0; long v =...
- `fx_grid_line_side` (function) [`src/flex_layout.c:868`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L868) `int fx_grid_line_side(const char *s, int *out)`
- `fx_grid_line_parse` (function) [`src/flex_layout.c:876`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L876) `int fx_grid_line_parse(const char *v, int *start, int *end)`
- `gl_is_span` (function) [`src/flex_layout.c:893`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L893) `static int gl_is_span(int v)`
- `gl_is_line` (function) [`src/flex_layout.c:894`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L894) `static int gl_is_line(int v)`
- `fx_grid_line_resolve` (function) [`src/flex_layout.c:896`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L896) `void fx_grid_line_resolve(int start, int end, int ntracks, int *pos0, int *span)`
- `fx_col_free_split` (function) [`src/flex_layout.c:938`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/flex_layout.c#L938) `fx_status fx_col_free_split(double free_px, const int *grow, const int *mauto, size_t n,
        ...`

## src/form.c
Depends on: [`include/form.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/form.h)
- `put_char` (function) [`src/form.c:17`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L17) `static int put_char(char *out, size_t outsz, size_t *pos, char c)` -- No I/O, no global state.
- `enc_component` (function) [`src/form.c:25`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L25) `static int enc_component(const char *s, char *out, size_t outsz, size_t *pos)` -- Encodes one component per the WHATWG application/x-www-form-urlencoded byte * serialiser.
- `fm_encode` (function) [`src/form.c:43`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L43) `fm_status fm_encode(const fm_field *fields, size_t n,
                    char *out, size_t outsz...`
- `copy_fit` (function) [`src/form.c:66`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L66) `static int copy_fit(char *dst, size_t dstsz, const char *src)` -- if (fields[i].name == NULL) continue; /* a nameless control is not submitted if (!first && put_char(out, outsz...
- `clean_action` (function) [`src/form.c:75`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L75) `static int clean_action(const char *action, char *out, size_t outsz)` -- Removes TAB/LF/CR and trims leading/trailing ASCII spaces (WHATWG cleaning of a * URL-bearing attribute).
- `strip_query` (function) [`src/form.c:93`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L93) `static void strip_query(char *url)` -- if (c == '\t' || c == '\n' || c == '\r') continue; if (o + 1 >= outsz) return -1; out[o++] = c; } out[o] = '\0'...
- `resolve_target` (function) [`src/form.c:101`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L101) `static fm_block_reason resolve_target(const char *base, const char *act,
                        ...` -- Resolves the cleaned action into a validated absolute https URL R, or returns a * block reason.
- `fm_build` (function) [`src/form.c:120`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/form.c#L120) `fm_status fm_build(const char *base, const char *action, fm_method method,
                   con...`

## src/frame_broker.c
Depends on: [`include/frame_broker.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/frame_broker.h)
- `lc` (function) [`src/frame_broker.c:9`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L9) `static char lc(char c)`
- `host_char_ok` (function) [`src/frame_broker.c:11`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L11) `static int host_char_ok(char c)`
- `fbk_origin_of` (function) [`src/frame_broker.c:15`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L15) `int fbk_origin_of(const char *url, char *out, size_t cap)`
- `fbk_init` (function) [`src/frame_broker.c:53`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L53) `int fbk_init(fbk_table *t, const char *top_url)`
- `live` (function) [`src/frame_broker.c:62`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L62) `static int live(const fbk_table *t, int id)`
- `fbk_add` (function) [`src/frame_broker.c:66`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L66) `int fbk_add(fbk_table *t, int parent, const char *url, int *out_id)`
- `fbk_remove` (function) [`src/frame_broker.c:84`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L84) `void fbk_remove(fbk_table *t, int id)`
- `fbk_origin` (function) [`src/frame_broker.c:96`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L96) `const char *fbk_origin(const fbk_table *t, int id)`
- `target_admits` (function) [`src/frame_broker.c:101`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L101) `static int target_admits(const char *target, const char *snd, const char *recv)` -- int changed = 1;                                  /* fixpoint: slots are reused, order is not a tree order while...
- `fbk_route` (function) [`src/frame_broker.c:118`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_broker.c#L118) `fbk_verdict fbk_route(const fbk_table *t, int from, fbk_rel rel, int child,
                     ...`

## src/frame_clock.c
Depends on: [`include/frame_clock.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/frame_clock.h)
- `fc_set_active` (function) [`src/frame_clock.c:16`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_clock.c#L16) `void fc_set_active(fc_clock *c, int active)`
- `fc_needs_tick` (function) [`src/frame_clock.c:21`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_clock.c#L21) `int fc_needs_tick(const fc_clock *c)`
- `fc_interval_ms` (function) [`src/frame_clock.c:26`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_clock.c#L26) `int fc_interval_ms(const fc_clock *c)`

## src/frame_host.c
Depends on: [`include/frame_broker.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/frame_broker.h), [`include/frame_host.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/frame_host.h)
- `fh_new` (function) [`src/frame_host.c:35`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L35) `fh_host *fh_new(const char *top_url, tab_fetch_fn fetch, void *fetch_ctx,
                fh_top_...`
- `slot_release_view` (function) [`src/frame_host.c:47`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L47) `static void slot_release_view(fh_slot *sl)`
- `reap` (function) [`src/frame_host.c:55`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L55) `static void reap(fh_host *h)` -- h->fetch = fetch; h->fetch_ctx = fetch_ctx; h->top_msg = top_msg; h->top_ctx = top_ctx; for (int i = 0; i <...
- `fh_free` (function) [`src/frame_host.c:67`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L67) `void fh_free(fh_host *h)`
- `fh_count` (function) [`src/frame_host.c:76`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L76) `int fh_count(const fh_host *h)`
- `load_frame` (function) [`src/frame_host.c:85`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L85) `static void load_frame(fh_host *h, int id, const char *url)` -- Loads the document of frame `id` (already registered in the table).
- `find_child` (function) [`src/frame_host.c:130`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L130) `static int find_child(const fh_host *h, int parent, int token)`
- `token_seen_by` (function) [`src/frame_host.c:138`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L138) `static int token_seen_by(const fh_host *h, int dest, int from)` -- Token a receiving frame knows `from` by: from's own token when it is a direct child, otherwise * that of the...
- `post_op` (function) [`src/frame_host.c:144`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L144) `static void post_op(fh_host *h, int from, const tab_ws_op *op)`
- `apply_ops` (function) [`src/frame_host.c:199`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L199) `static void apply_ops(fh_host *h, int from, const tab_ws_op *ops, size_t n)`
- `fh_apply_top` (function) [`src/frame_host.c:222`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L222) `void fh_apply_top(fh_host *h, const tab_page *page)`
- `fh_tick` (function) [`src/frame_host.c:227`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L227) `int fh_tick(fh_host *h, int elapsed_ms)`
- `fh_generation` (function) [`src/frame_host.c:251`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L251) `unsigned fh_generation(const fh_host *h)`
- `fh_frame_view` (function) [`src/frame_host.c:253`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/frame_host.c#L253) `const pv_view *fh_frame_view(const fh_host *h, const char *url, tab **t_out)`

## src/freebug.c
Depends on: [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/freebug.h)
- `whole` (function) [`src/freebug.c:5`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L5) `* FB_MAX_TOTAL_BYTES is dropped whole (overflow flag raised, prior entries kept);`
- `fb_buffer_init` (function) [`src/freebug.c:15`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L15) `void fb_buffer_init(fb_buffer *b)`
- `fb_buffer_push` (function) [`src/freebug.c:19`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L19) `int fb_buffer_push(fb_buffer *b, int level, const char *text, size_t len)`
- `fb_buffer_push_loc` (function) [`src/freebug.c:23`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L23) `int fb_buffer_push_loc(fb_buffer *b, int level, const char *text, size_t len,
                   ...`
- `fb_buffer_reset` (function) [`src/freebug.c:78`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L78) `void fb_buffer_reset(fb_buffer *b)`
- `fb_buffer_free` (function) [`src/freebug.c:91`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L91) `void fb_buffer_free(fb_buffer *b)`
- `fb_buffer_count` (function) [`src/freebug.c:101`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L101) `size_t fb_buffer_count(const fb_buffer *b)`
- `fb_buffer_at` (function) [`src/freebug.c:105`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L105) `const fb_entry *fb_buffer_at(const fb_buffer *b, size_t i)`
- `fb_level_name` (function) [`src/freebug.c:110`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freebug.c#L110) `const char *fb_level_name(int level)`

## src/freedom.c
Depends on: [`include/dom_debug.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/dom_debug.h), [`include/fb_panes.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/fb_panes.h), [`include/frame_host.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/frame_host.h), [`include/freebug.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/freebug.h), [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/hls.h), [`include/host_conf.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/host_conf.h), [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/hostblock.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/html_parse.h), [`include/identity.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/identity.h), [`include/js_policy.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/js_policy.h), [`include/link_nav.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/link_nav.h), [`include/media_decoder.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/media_decoder.h), [`include/net_realm.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/net_realm.h), [`include/page_view.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/page_view.h), [`include/perf_trace.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/perf_trace.h), [`include/prefetch.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/prefetch.h), [`include/render_doc.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/render_doc.h), [`include/render_policy.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/render_policy.h), [`include/request_policy.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/request_policy.h), [`include/secure_fetch.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/secure_fetch.h), [`include/tab.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/tab.h), [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/text_shape.h), [`include/tls_impersonate.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/tls_impersonate.h), [`include/ui.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/ui.h), [`include/url.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/url.h), [`include/webcaps.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/webcaps.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/webfont.h), [`include/webfont_load.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/webfont_load.h), [`include/wl_display.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/wl_display.h)
- `print_usage` (function) [`src/freedom.c:55`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L55) `static void print_usage(FILE *fp, const char *prog)`
- `is_https_url` (function) [`src/freedom.c:84`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L84) `static int is_https_url(const char *s)`
- `is_http_url` (function) [`src/freedom.c:88`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L88) `static int is_http_url(const char *s)`
- `is_overlay_http` (function) [`src/freedom.c:93`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L93) `static int is_overlay_http(const char *s)` -- fprintf(fp, "  --dump-video-url: headless, print the first detected video source URL to stdout (no truncation)\n")...
- `now_us` (function) [`src/freedom.c:149`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L149) `static uint64_t now_us(void)`
- `timings_ensure_init` (function) [`src/freedom.c:155`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L155) `static void timings_ensure_init(void)`
- `timings_enabled` (function) [`src/freedom.c:159`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L159) `static int timings_enabled(void)`
- `timings_dump` (function) [`src/freedom.c:163`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L163) `static void timings_dump(void)`
- `hl_frame_top_msg` (function) [`src/freedom.c:215`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L215) `static void hl_frame_top_msg(void *ctx, const char *data, size_t len)`
- `user_impersonate_enabled` (function) [`src/freedom.c:236`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L236) `static int user_impersonate_enabled(void)`
- `read_file` (function) [`src/freedom.c:243`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L243) `static char *read_file(const char *path, size_t *out_len)` -- User opt-in for TLS-impersonation blend: --impersonate or FREEDOM_IMPERSONATE=1.
- `headless_load_hosts` (function) [`src/freedom.c:261`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L261) `static void headless_load_hosts(void)`
- `apply_identity` (function) [`src/freedom.c:281`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L281) `static void apply_identity(sf_config *cfg)`
- `apply_as_gui` (function) [`src/freedom.c:286`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L286) `static void apply_as_gui(const char *top_url, int flag_js, int flag_css, int flag_images)`
- `is_blank_text` (function) [`src/freedom.c:324`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L324) `static int is_blank_text(const char *s)` -- .js_mode       = mode, .host_in_js    = host[0] != '\0' && g_js_hosts != NULL && hb_is_allowlisted(g_js_hosts...
- `print_doc` (function) [`src/freedom.c:337`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L337) `static void print_doc(const rd_doc *doc)` -- Writes the render document as deterministic, flowing plain text for a terminal and for an AI agent (content as data...
- `print_console` (function) [`src/freedom.c:430`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L430) `static void print_console(const fb_buffer *log)` -- Prints the captured Freebug console (the developer-visible JS transcript) to stdout, one entry per line, prefixed...
- `print_dom` (function) [`src/freedom.c:447`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L447) `static void print_dom(const rd_doc *doc)` -- Prints the paint-ready render tree (dom_debug) to stdout.
- `print_dom_css` (function) [`src/freedom.c:462`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L462) `static void print_dom_css(const rd_doc *doc)` -- Prints the CSS property inspector (dd_format_css) to stdout.
- `gets` (function) [`src/freedom.c:482`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L482) `* gate a click gets (https-only, no downgrade, no foreign scheme), so relative * subresources work. Realm-routed...`
- `headless_fetch` (function) [`src/freedom.c:486`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L486) `static int headless_fetch(void *ctx, const char *method, const char *url,
                       ...` -- tab_fetch_fn for the headless renderer: a policy-checked subresource fetch for page XHR/fetch and external <script...
- `foldback_cookies` (function) [`src/freedom.c:573`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L573) `static void foldback_cookies(const char *url, const char *jar)` -- Folds a page's document.cookie jar ("a=1; b=2") back into the ephemeral network * jar, one pair at a time, so JS-set...
- `print_css_drops` (function) [`src/freedom.c:597`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L597) `static void print_css_drops(const char *html, size_t len)` -- Prints the author-CSS drop report for `html`, sorted by occurrence count.
- `hl_font_stash_free` (function) [`src/freedom.c:642`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L642) `static void hl_font_stash_free(hl_font_stash *s)`
- `hl_css_sink` (function) [`src/freedom.c:655`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L655) `static void hl_css_sink(void *vctx, const char *url,
                        const char *body, si...` -- tab_css_sink_fn for headless: retains served 2xx CSS bodies (serial and pool paths alike) with an absolute https...
- `hl_font_fetch` (function) [`src/freedom.c:692`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L692) `static int hl_font_fetch(void *vctx, const char *url,
                         int *out_status, c...` -- wf_fetch_fn around the headless policy gate (font bytes download like any * other subresource of this page). data...
- `render_page` (function) [`src/freedom.c:720`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L720) `static int render_page(const char *html, size_t len, const char *top_url,
                       ...`
- `pool` (function) [`src/freedom.c:787`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L787) `* the pool (unconsumed results freed, in-flight fetches joined). */ tab_set_fetcher(t, headless_fetch, (void...`
- `first` (function) [`src/freedom.c:801`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L801) `* always cleared first (fetch_and_render may paint several pages per
     * process). A NULL top_...`
- `only` (function) [`src/freedom.c:873`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L873) `* styling for the local render only (no network). --images enables image loading * AND rendering, including remote...`
- `sf_reason` (function) [`src/freedom.c:999`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L999) `static const char *sf_reason(sf_status ss)`
- `fetch_and_render_one` (function) [`src/freedom.c:1019`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1019) `static int fetch_and_render_one(const char *url, char **out_nav)` -- Fetches one url with secure_fetch and renders the result.
- `BLOCKED` (function) [`src/freedom.c:1047`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1047) `* is BLOCKED (fail closed), never leaked over the clearnet. */ nr_route route = nr_route_for(url, global_net);`
- `elsewhere` (function) [`src/freedom.c:1082`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1082) `* page whose script immediately forwards elsewhere (e.g. a search engine's
 * JS-capability inter...`
- `parent` (function) [`src/freedom.c:1108`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1108) `* gated by the parent (ln_resolve: a local target stays under the document's
 * directory, a remo...`
- `run_headless` (function) [`src/freedom.c:1145`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1145) `static int run_headless(const char *target)`
- `video_fetch_with_fallback` (function) [`src/freedom.c:1182`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1182) `static sf_status video_fetch_with_fallback(const char *url, sf_config *cfg,
                     ...` -- Fetches a URL with TLS fallbacks (PQ-hybrid -> classical KE -> allowlisted insecure), same chain as...
- `run_dump_video` (function) [`src/freedom.c:1293`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1293) `static int run_dump_video(const char *url)` -- -dump-video handler: fetches a video URL and writes the stream to a file * or stdout.
- `main` (function) [`src/freedom.c:1312`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/freedom.c#L1312) `int main(int argc, char **argv)`

## src/hls.c
Depends on: [`include/hls.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/hls.h)
- `last_char` (function) [`src/hls.c:38`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L38) `static const char *last_char(const char *s, size_t n, int c)` -- Finds the last occurrence of character `c` in `s` (length `n`). * Returns NULL if not found.
- `name` (function) [`src/hls.c:46`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L46) `* attr is the attribute name (e.g. "BANDWIDTH=");`
- `parse_attr_long` (function) [`src/hls.c:48`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L48) `static int parse_attr_long(const char *attrs, const char *end,
                           const c...` -- Extracts a named attribute value from an #EXT-X-STREAM-INF attribute string. attr is the attribute name (e.g....
- `parse_attr_resolution` (function) [`src/hls.c:62`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L62) `static void parse_attr_resolution(const char *attrs, const char *end,
                           ...` -- static int parse_attr_long(const char *attrs, const char *end, const char *attr, long *val) { size_t alen =...
- `hls_parse` (function) [`src/hls.c:80`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L80) `hls_status hls_parse(const char *text, size_t len, hls_playlist **out)`
- `hls_select_variant` (function) [`src/hls.c:202`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L202) `size_t hls_select_variant(const hls_playlist *pl, int max_w, int max_h)`
- `hls_resolve_url` (function) [`src/hls.c:223`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L223) `size_t hls_resolve_url(const char *base_url, const char *segment_url,
                       char...`
- `hls_playlist_free` (function) [`src/hls.c:253`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hls.c#L253) `void hls_playlist_free(hls_playlist *pl)`

## src/host_conf.c
Depends on: [`include/host_conf.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/host_conf.h)
- `add_dir` (function) [`src/host_conf.c:10`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L10) `static void add_dir(hcf_dirs *out, const char *path)`
- `hcf_search_dirs` (function) [`src/host_conf.c:20`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L20) `void hcf_search_dirs(const char *env, const char *home, hcf_dirs *out)`
- `hcf_search_dirs_from_env` (function) [`src/host_conf.c:32`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L32) `void hcf_search_dirs_from_env(hcf_dirs *out)`
- `read_conf` (function) [`src/host_conf.c:37`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L37) `static char *read_conf(const char *dir, const char *name)` -- add_dir(out, env); if (home != NULL && home[0] != '\0') { char user[HCF_PATH_MAX]; int n = snprintf(user, sizeof...
- `load_into` (function) [`src/host_conf.c:58`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L58) `static void load_into(hb_set *s, const char *dir, const char *name, hb_list list)`
- `hcf_load_filter` (function) [`src/host_conf.c:65`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L65) `hb_set *hcf_load_filter(const hcf_dirs *dirs)`
- `hcf_load_allowlist` (function) [`src/host_conf.c:76`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/host_conf.c#L76) `hb_set *hcf_load_allowlist(const hcf_dirs *dirs, const char *fname)`

## src/hostblock.c
Depends on: [`include/hostblock.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/hostblock.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/util.h)
- `table_probe` (function) [`src/hostblock.c:38`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L38) `static size_t table_probe(const hb_table *t, const char *key, size_t klen)` -- Finds the slot for key (length klen) in t, which must have a free slot.
- `table_grow` (function) [`src/hostblock.c:49`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L49) `static int table_grow(hb_table *t, size_t newcap)` -- Finds the slot for key (length klen) in t, which must have a free slot.
- `table_insert` (function) [`src/hostblock.c:71`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L71) `static int table_insert(hb_table *t, const char *key, size_t klen)` -- Inserts key (length klen) into t, deduping.
- `table_contains` (function) [`src/hostblock.c:92`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L92) `static int table_contains(const hb_table *t, const char *key)`
- `table_free` (function) [`src/hostblock.c:98`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L98) `static void table_free(hb_table *t)`
- `lower` (function) [`src/hostblock.c:107`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L107) `static char lower(char c)`
- `is_ip_token` (function) [`src/hostblock.c:113`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L113) `static int is_ip_token(const char *s, size_t n)` -- A token made only of digits, '.' and ':' is an IP literal (v4 or v6), not a * domain.
- `is_domain_char` (function) [`src/hostblock.c:122`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L122) `static int is_domain_char(char c)` -- A token made only of digits, '.' and ':' is an IP literal (v4 or v6), not a * domain.
- `hb_new` (function) [`src/hostblock.c:144`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L144) `hb_set *hb_new(void)`
- `hb_free` (function) [`src/hostblock.c:149`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L149) `void hb_free(hb_set *s)`
- `hb_load` (function) [`src/hostblock.c:156`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L156) `hb_status hb_load(hb_set *s, const char *text, hb_list list)`
- `hb_check` (function) [`src/hostblock.c:193`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L193) `hb_decision hb_check(const hb_set *s, const char *host)`
- `hb_check_subresource` (function) [`src/hostblock.c:218`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L218) `hb_decision hb_check_subresource(const hb_set *s, const char *host, int page_trusted)`
- `hb_is_allowlisted` (function) [`src/hostblock.c:223`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L223) `int hb_is_allowlisted(const hb_set *s, const char *host)`
- `hb_count` (function) [`src/hostblock.c:243`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostblock.c#L243) `size_t hb_count(const hb_set *s, hb_list list)`

## src/hostedit.c
Depends on: [`include/hostedit.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/hostedit.h)
- `he_lower` (function) [`src/hostedit.c:12`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L12) `static char he_lower(char c)`
- `is_label_char` (function) [`src/hostedit.c:16`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L16) `static int is_label_char(char c)`
- `valid_host` (function) [`src/hostedit.c:22`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L22) `static int valid_host(const char *host, size_t n)` -- #include "hostedit.h" #include <string.h> static char he_lower(char c) { return (c >= 'A' && c <= 'Z') ?
- `he_make_line` (function) [`src/hostedit.c:41`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L41) `he_status he_make_line(const char *host, char *out, size_t cap)`
- `is_ip_token` (function) [`src/hostedit.c:67`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L67) `static int is_ip_token(const char *ts, const char *te)` -- True if the token looks like an IPv4 dotted-quad / contains only digits and dots * (matches hostblock's is_ip_token...
- `he_scan` (function) [`src/hostedit.c:80`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L80) `static int he_scan(const char *text, int (*fn)(const char *, size_t, void *), void *ctx)` -- Visits each domain token (non-comment, non-IP) of a hosts-format text in document order, calling fn(ts, tl, ctx).
- `has_host_cb` (function) [`src/hostedit.c:105`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L105) `static int has_host_cb(const char *ts, size_t tl, void *ctx)`
- `he_text_has_host` (function) [`src/hostedit.c:109`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L109) `int he_text_has_host(const char *text, const char *host)`
- `contains_ci` (function) [`src/hostedit.c:115`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L115) `static int contains_ci(const char *hs, size_t hl, const char *needle)` -- } return 0; } static int has_host_cb(const char *ts, size_t tl, void *ctx) { return token_eq_host(ts, ts + tl...
- `starts_with_ci` (function) [`src/hostedit.c:128`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L128) `static int starts_with_ci(const char *hs, size_t hl, const char *pfx)`
- `suggest_cb` (function) [`src/hostedit.c:144`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L144) `static int suggest_cb(const char *ts, size_t tl, void *vctx)`
- `he_suggest` (function) [`src/hostedit.c:164`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L164) `int he_suggest(const char *text, const char *query,
               char results[][HE_MAX_HOST + 1...`
- `he_cdn_kind` (function) [`src/hostedit.c:173`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/hostedit.c#L173) `he_cdn_kind_t he_cdn_kind(const char *url)`

## src/html_parse.c
Depends on: [`include/dom.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/dom.h), [`include/html_parse.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/html_parse.h), [`include/util.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/util.h)
- `dup_bytes` (function) [`src/html_parse.c:27`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L27) `static char *dup_bytes(const lxb_char_t *src, size_t len)`
- `node_next` (function) [`src/html_parse.c:37`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L37) `static lxb_dom_node_t *node_next(lxb_dom_node_t *node, const lxb_dom_node_t *root)` -- }; /* --- helpers --- static char *dup_bytes(const lxb_char_t *src, size_t len) { if (len == (size_t)-1) return...
- `attr_is_event_handler` (function) [`src/html_parse.c:47`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L47) `static int attr_is_event_handler(const lxb_dom_attr_t *attr)`
- `node_is_script` (function) [`src/html_parse.c:54`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L54) `static int node_is_script(const lxb_dom_node_t *node)`
- `strip_scripts` (function) [`src/html_parse.c:60`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L60) `static void strip_scripts(lxb_html_document_t *document)`
- `type_is` (function) [`src/html_parse.c:100`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L100) `static int type_is(const lxb_char_t *t, size_t len, const char *word)` -- HTML "the script element": type="module" (ASCII case-insensitive, whitespace * stripped) is an ES module; nothing...
- `type_is_module` (function) [`src/html_parse.c:117`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L117) `static int type_is_module(const lxb_char_t *t, size_t len)`
- `script_classify` (function) [`src/html_parse.c:121`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L121) `static int script_classify(const lxb_dom_node_t *n,
                           const lxb_char_t *...`
- `hp_extract_script_list` (function) [`src/html_parse.c:164`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L164) `hp_script *hp_extract_script_list(const hp_document *doc, size_t *out_count)` -- Collects each executable <script> as its own entry, in document order: inline source for classic inline scripts, the...
- `lxb_dom_element_has_attribute` (function) [`src/html_parse.c:230`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L230) `&& lxb_dom_element_has_attribute(sel, (const lxb_char_t *)"nomodule", 8);`
- `hp_free_scripts` (function) [`src/html_parse.c:238`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L238) `void hp_free_scripts(hp_script *scripts, size_t count)`
- `attr_has_token_ci` (function) [`src/html_parse.c:251`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L251) `static int attr_has_token_ci(const lxb_char_t *val, size_t vlen, const char *needle)` -- Whitespace-separated token test over a length-delimited attribute value, ASCII case-insensitive: rel="preload...
- `link_is_active_stylesheet` (function) [`src/html_parse.c:272`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L272) `static int link_is_active_stylesheet(lxb_dom_element_t *el,
                                     ...` -- An applicable stylesheet <link>: rel token "stylesheet" and not "alternate"; a non-empty href; media absent/empty or...
- `hp_extract_stylesheet_hrefs` (function) [`src/html_parse.c:294`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L294) `char **hp_extract_stylesheet_hrefs(const hp_document *doc, size_t *out_count)`
- `hp_free_stylesheet_hrefs` (function) [`src/html_parse.c:328`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L328) `void hp_free_stylesheet_hrefs(char **hrefs, size_t count)`
- `strip_event_handlers` (function) [`src/html_parse.c:334`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L334) `static void strip_event_handlers(lxb_html_document_t *document)`
- `hp_config_default` (function) [`src/html_parse.c:357`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L357) `hp_config hp_config_default(void)`
- `hp_validate_input` (function) [`src/html_parse.c:365`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L365) `hp_status hp_validate_input(const char *html, size_t len, const hp_config *cfg)`
- `hp_parse` (function) [`src/html_parse.c:375`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L375) `hp_status hp_parse(const char *html, size_t len, const hp_config *cfg, hp_document **out)`
- `hp_element_count` (function) [`src/html_parse.c:409`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L409) `size_t hp_element_count(const hp_document *doc)`
- `hp_script_count` (function) [`src/html_parse.c:419`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L419) `size_t hp_script_count(const hp_document *doc)`
- `hp_event_handler_count` (function) [`src/html_parse.c:429`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L429) `size_t hp_event_handler_count(const hp_document *doc)`
- `hp_extract_text` (function) [`src/html_parse.c:445`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L445) `char *hp_extract_text(const hp_document *doc, size_t *out_len)`
- `hp_get_title` (function) [`src/html_parse.c:464`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L464) `char *hp_get_title(const hp_document *doc, size_t *out_len)`
- `hp_free` (function) [`src/html_parse.c:479`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L479) `void hp_free(char *buf)`
- `hp_document_free` (function) [`src/html_parse.c:483`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L483) `void hp_document_free(hp_document *doc)`
- `hp_document_root` (function) [`src/html_parse.c:489`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/html_parse.c#L489) `const void *hp_document_root(const hp_document *doc)`

## src/http_cache.c
Depends on: [`include/disk_store.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/disk_store.h), [`include/http_cache.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/http_cache.h), [`include/pq_seal.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/pq_seal.h)
- `days_in_month` (function) [`src/http_cache.c:39`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L39) `static int days_in_month(int y, int m)`
- `days_from_civil` (function) [`src/http_cache.c:46`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L46) `static long days_from_civil(int y, int m, int d)` -- #define HC_MAGIC      "FHC1\n" #define HC_NAME_HEX   64u #define HC_EVICT_EVERY 16u #define HC_MAX_AGE_CAP 31536000L...
- `hc_parse_http_date` (function) [`src/http_cache.c:55`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L55) `time_t hc_parse_http_date(const char *s)`
- `cc_find` (function) [`src/http_cache.c:74`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L74) `static int cc_find(const char *cc, const char *name, const char **val)` -- char mon[4] = ""; if (sscanf(c + 1, " %d %3s %d %d:%d:%d GMT", &d, mon, &y, &hh, &mm, &ss) != 6) return (time_t)-1...
- `cc_max_age` (function) [`src/http_cache.c:92`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L92) `static int cc_max_age(const char *cc, long *out)` -- while (*p == ',' || *p == ' ' || *p == '\t') ++p; const char *e = p; while (*e != '\0' && *e != ',' && *e != '=' &&...
- `hc_storable` (function) [`src/http_cache.c:107`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L107) `int hc_storable(long http_code, const hc_meta *m, size_t body_len)`
- `hc_lifetime` (function) [`src/http_cache.c:115`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L115) `long hc_lifetime(const hc_meta *m)`
- `hc_classify` (function) [`src/http_cache.c:136`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L136) `hc_class hc_classify(const hc_meta *m, time_t now)`
- `hex_of` (function) [`src/http_cache.c:155`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L155) `static void hex_of(const uint8_t *b, size_t n, char *out)`
- `entry_path` (function) [`src/http_cache.c:162`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L162) `static int entry_path(const hc_store *s, char kind, const char *partition, const char *url,
     ...` -- uint8_t    wrap[LS_KEY_LEN]; uint8_t    name_key[LS_KEY_LEN]; pqs_keys  *keys; unsigned   puts; pthread_mutex_t...
- `remove_entries` (function) [`src/http_cache.c:180`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L180) `static void remove_entries(const char *dir)`
- `write_atomic` (function) [`src/http_cache.c:192`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L192) `static int write_atomic(const char *path, const uint8_t *data, size_t len)`
- `read_file` (function) [`src/http_cache.c:208`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L208) `static uint8_t *read_file(const char *path, size_t max, size_t *len)`
- `hc_open` (function) [`src/http_cache.c:230`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L230) `hc_status hc_open(hc_store **out, const char *dir, const uint8_t wrap[LS_KEY_LEN])`
- `hc_close` (function) [`src/http_cache.c:279`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L279) `void hc_close(hc_store *s)`
- `hc_body_free` (function) [`src/http_cache.c:287`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L287) `void hc_body_free(uint8_t *body, size_t len)`
- `has_nl` (function) [`src/http_cache.c:293`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L293) `static int has_nl(const char *s)`
- `meta_ok` (function) [`src/http_cache.c:295`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L295) `static int meta_ok(const hc_meta *m)`
- `store_entry` (function) [`src/http_cache.c:302`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L302) `static hc_status store_entry(hc_store *s, const char *path, const hc_meta *m,
                   ...` -- if (body == NULL) return; OPENSSL_cleanse(body, len); free(body); } static int has_nl(const char *s) { return...
- `load_entry` (function) [`src/http_cache.c:327`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L327) `static hc_status load_entry(hc_store *s, const char *path, hc_meta *m, uint8_t **body,
          ...` -- memcpy(pt, head, (size_t)hn); if (body_len != 0) memcpy(pt + hn, body, body_len); uint8_t *blob = NULL; size_t bl =...
- `get_locked` (function) [`src/http_cache.c:385`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L385) `static hc_status get_locked(hc_store *s, const char *partition, const char *url, hc_meta *meta,
 ...`
- `evict` (function) [`src/http_cache.c:396`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L396) `static void evict(hc_store *s)` -- return rc; } static hc_status get_locked(hc_store *s, const char *partition, const char *url, hc_meta *meta, uint8_t...
- `put_locked` (function) [`src/http_cache.c:434`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L434) `static hc_status put_locked(hc_store *s, const char *partition, const char *url, const hc_meta *m...`
- `redirect_put_locked` (function) [`src/http_cache.c:446`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L446) `static hc_status redirect_put_locked(hc_store *s, const char *from, const char *to, time_t now)`
- `redirect_get_locked` (function) [`src/http_cache.c:459`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L459) `static hc_status redirect_get_locked(hc_store *s, const char *from, time_t now, char *out, size_t...`
- `hc_clear` (function) [`src/http_cache.c:473`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L473) `void hc_clear(hc_store *s)`
- `hc_get` (function) [`src/http_cache.c:480`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L480) `hc_status hc_get(hc_store *s, const char *partition, const char *url, hc_meta *meta,
            ...`
- `hc_put` (function) [`src/http_cache.c:489`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L489) `hc_status hc_put(hc_store *s, const char *partition, const char *url, const hc_meta *meta,
      ...`
- `hc_redirect_put` (function) [`src/http_cache.c:498`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L498) `hc_status hc_redirect_put(hc_store *s, const char *from, const char *to, time_t now)`
- `hc_redirect_get` (function) [`src/http_cache.c:506`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/http_cache.c#L506) `hc_status hc_redirect_get(hc_store *s, const char *from, time_t now, char *out, size_t cap)`

## src/identity.c
Depends on: [`include/anti_fp.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/anti_fp.h), [`include/identity.h`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/include/identity.h)
- `is_alpha` (function) [`src/identity.c:20`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L20) `static int is_alpha(char c)`
- `is_alnum` (function) [`src/identity.c:21`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L21) `static int is_alnum(char c)`
- `idn_defaults` (function) [`src/identity.c:23`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L23) `void idn_defaults(idn_config *c)`
- `idn_is_default` (function) [`src/identity.c:29`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L29) `int idn_is_default(const idn_config *c)`
- `idn_set_user_agent` (function) [`src/identity.c:35`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L35) `int idn_set_user_agent(idn_config *c, const char *ua)`
- `tag_valid` (function) [`src/identity.c:51`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L51) `static int tag_valid(const char *s, size_t n)` -- size_t n = strlen(ua); if (n >= IDN_UA_MAX) return -1; int printable = 0; for (size_t i = 0; i < n; ++i) { unsigned...
- `idn_set_languages` (function) [`src/identity.c:64`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L64) `int idn_set_languages(idn_config *c, const char *list)`
- `idn_set_geo` (function) [`src/identity.c:92`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L92) `int idn_set_geo(idn_config *c, double lat, double lon, double accuracy_m)`
- `idn_clear_geo` (function) [`src/identity.c:104`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L104) `void idn_clear_geo(idn_config *c)`
- `idn_user_agent` (function) [`src/identity.c:110`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L110) `const char *idn_user_agent(const idn_config *c)`
- `idn_accept_language` (function) [`src/identity.c:114`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L114) `size_t idn_accept_language(const idn_config *c, char *out, size_t cap)`
- `idn_primary_language` (function) [`src/identity.c:144`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L144) `size_t idn_primary_language(const idn_config *c, char *out, size_t cap)`
- `hexval` (function) [`src/identity.c:158`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L158) `static int hexval(int ch)`
- `pct_decode` (function) [`src/identity.c:167`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L167) `static long pct_decode(const char *s, size_t n, char *out, size_t cap, int plus)` -- Decodes %XX (and '+' when plus) from [s, s+n) into out.
- `append` (function) [`src/identity.c:187`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L187) `static int append(char *buf, size_t *n, size_t cap, const char *fmt, ...)`
- `append_pct` (function) [`src/identity.c:198`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L198) `static int append_pct(char *buf, size_t *n, size_t cap, const char *s)`
- `idn_serialize` (function) [`src/identity.c:207`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L207) `size_t idn_serialize(const idn_config *c, char *out, size_t cap)`
- `parse_geo` (function) [`src/identity.c:228`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L228) `static int parse_geo(const char *s, double *lat, double *lon, double *acc)` -- || append(out, &n, cap, "|geo=") != 0) { out[0] = '\0'; return 0; } if (c->geo_mode == IDN_GEO_FIXED && append(out...
- `idn_parse` (function) [`src/identity.c:241`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L241) `void idn_parse(idn_config *c, const char *text)`
- `parse_number` (function) [`src/identity.c:275`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L275) `static int parse_number(const char *s, double *out)`
- `idn_apply_query` (function) [`src/identity.c:282`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L282) `unsigned idn_apply_query(idn_config *c, const char *query)`
- `esc_append` (function) [`src/identity.c:361`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L361) `static int esc_append(char *buf, size_t *n, size_t cap, const char *s)`
- `idn_render_page` (function) [`src/identity.c:377`](https://github.com/grisuno/FreeDom/blob/bba54a0396c629d6439b76d98490367d12a4be1e/src/identity.c#L377) `size_t idn_render_page(const idn_config *c, char *out, size_t cap)`


Next: [API_p9.md](Agent-API_p9)
