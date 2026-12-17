# include: sel_syntax

*Community 18 | 4 files | cohesion 0.75*

## Definition

This community groups 4 file(s) rooted at `include` with dominant language c (cohesion 0.75). Central symbols: `FAIL`, `FREEDOM_SEL_SYNTAX_H`, `LLVMFuzzerTestOneInput`, `SX_MAX_DEPTH`, `V`, `attribute`, `balanced`, `complex_sel`. Core file: [`src/sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c) (20 symbols). Documented purpose: sel_syntax (spec/sel_syntax.md) over hostile selector strings. Oracles: reads stay in s[0,n).

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/fuzz/fuzz_sel_syntax.c) | c | utility | 1 | yes |
| [`include/sel_syntax.h`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/include/sel_syntax.h) | h | utility | 3 | yes |
| [`src/sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c) | c | utility | 20 | yes |
| [`tests/test_sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c) | c | testing | 8 | yes |

## Key Symbols

- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_sel_syntax.c:10`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/fuzz/fuzz_sel_syntax.c#L10)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_SEL_SYNTAX_H` (macro, [`include/sel_syntax.h:5`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/include/sel_syntax.h#L5)) `#define FREEDOM_SEL_SYNTAX_H`
- `SX_MAX_DEPTH` (macro, [`include/sel_syntax.h:11`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/include/sel_syntax.h#L11)) `#define SX_MAX_DEPTH`
- `sx_valid` (function, [`include/sel_syntax.h:14`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/include/sel_syntax.h#L14)) `int sx_valid(const char *s, size_t n);` - sel_syntax (sx_) -- is a selectors string well formed? (spec/sel_syntax.md) Pure, no I/O, no allocat
- `FAIL` (macro, [`src/sel_syntax.c:9`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L9)) `#define FAIL`
- `sx_in` (struct, [`src/sel_syntax.c:11`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L11))
- `is_ws` (function, [`src/sel_syntax.c:13`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L13)) `static bool is_ws(unsigned char c)`
- `is_hex` (function, [`src/sel_syntax.c:14`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L14)) `static bool is_hex(unsigned char c)`
- `name_start` (function, [`src/sel_syntax.c:17`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L17)) `static bool name_start(unsigned char c)`
- `name_ch` (function, [`src/sel_syntax.c:20`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L20)) `static bool name_ch(unsigned char c)`
- `skip_ws` (function, [`src/sel_syntax.c:23`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L23)) `static size_t skip_ws(const sx_in *in, size_t p)` - #define FAIL ((size_t)-1) typedef struct { const unsigned char *s; size_t n; int depth; } sx_in; sta
- `escape` (function, [`src/sel_syntax.c:37`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L37)) `static size_t escape(const sx_in *in, size_t p)` - static size_t skip_ws(const sx_in *in, size_t p) { for (;;) { while (p < in->n && is_ws(in->s[p])) p
- `starts_escape` (function, [`src/sel_syntax.c:51`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L51)) `static bool starts_escape(const sx_in *in, size_t p)`
- `ident` (function, [`src/sel_syntax.c:56`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L56)) `static size_t ident(const sx_in *in, size_t p)`
- `string` (function, [`src/sel_syntax.c:73`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L73)) `static size_t string(const sx_in *in, size_t p)` - q++; if (!(q < in->n && (in->s[q] == '-' \|\| name_start(in->s[q]) \|\| starts_escape(in, q)))) return F
- `balanced` (function, [`src/sel_syntax.c:86`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L86)) `static size_t balanced(sx_in *in, size_t p, bool *nonempty)` - /* A quoted string; a raw newline is a bad string, EOF closes it. static size_t string(const sx_in *
- `name_is` (function, [`src/sel_syntax.c:106`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L106)) `static bool name_is(const sx_in *in, size_t a, size_t b, const char *w)`
- `pseudo` (function, [`src/sel_syntax.c:116`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L116)) `static size_t pseudo(sx_in *in, size_t p)`
- `attribute` (function, [`src/sel_syntax.c:139`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L139)) `static size_t attribute(const sx_in *in, size_t p)`
- `ends_compound` (function, [`src/sel_syntax.c:175`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L175)) `static bool ends_compound(const sx_in *in, size_t p)`
- `compound` (function, [`src/sel_syntax.c:182`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L182)) `static size_t compound(sx_in *in, size_t p)`
- `complex_sel` (function, [`src/sel_syntax.c:207`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L207)) `static size_t complex_sel(sx_in *in, size_t p, bool relative)` - } } while (!ends_compound(in, p)) { unsigned char c = in->s[p]; if (c == '#' \|\| c == '.') p = ident(
- `list` (function, [`src/sel_syntax.c:227`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L227)) `static size_t list(sx_in *in, size_t p, bool nested, bool relative)`
- `sx_valid` (function, [`src/sel_syntax.c:237`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c#L237)) `int sx_valid(const char *s, size_t n)`
- `V` (function, [`tests/test_sel_syntax.c:10`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c#L10)) `static int V(const char *s)`
- `test_empty_list_items` (function, [`tests/test_sel_syntax.c:12`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c#L12)) `static void test_empty_list_items(void **st)`
- `test_combinators` (function, [`tests/test_sel_syntax.c:20`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c#L20)) `static void test_combinators(void **st)`
- `test_simple_selectors` (function, [`tests/test_sel_syntax.c:28`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c#L28)) `static void test_simple_selectors(void **st)`
- `test_attributes` (function, [`tests/test_sel_syntax.c:37`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c#L37)) `static void test_attributes(void **st)`
- `test_pseudos` (function, [`tests/test_sel_syntax.c:46`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c#L46)) `static void test_pseudos(void **st)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 3
- Cross-boundary resolved imports (EXTRACTED): 1

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in include: sel_syntax changed?
- Should include: sel_syntax be split, given cohesion 0.75?

## Sources

- [`fuzz/fuzz_sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/fuzz/fuzz_sel_syntax.c)
- [`include/sel_syntax.h`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/include/sel_syntax.h)
- [`src/sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/src/sel_syntax.c)
- [`tests/test_sel_syntax.c`](https://github.com/grisuno/FreeDom/blob/fb094812e162a97aef330e61b4b9416cb00726d3/tests/test_sel_syntax.c)
