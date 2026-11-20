# API (page 13 of 13)
Previous: [API_p12.md](Agent-API_p12)

## tools/gen_psl.c
- `vec_push` (function) [`tools/gen_psl.c:27`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/gen_psl.c#L27) `static void vec_push(vec *v, const char *s)`
- `cmp_str` (function) [`tools/gen_psl.c:38`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/gen_psl.c#L38) `static int cmp_str(const void *a, const void *b)`
- `sort_unique` (function) [`tools/gen_psl.c:43`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/gen_psl.c#L43) `static void sort_unique(vec *v)` -- v->cap = v->cap ? v->cap * 2 : 1024; v->items = (char **)realloc(v->items, v->cap * sizeof *v->items); if (v->items...
- `ascii_lower` (function) [`tools/gen_psl.c:55`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/gen_psl.c#L55) `static void ascii_lower(char *s)` -- /* Sorts then drops adjacent duplicates in place. static void sort_unique(vec *v) { qsort(v->items, v->len, sizeof...
- `emit` (function) [`tools/gen_psl.c:61`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/gen_psl.c#L61) `static void emit(const char *name, vec *v)`
- `main` (function) [`tools/gen_psl.c:67`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/gen_psl.c#L67) `int main(int argc, char **argv)`

## tools/guitime.py
- `start_display` (function) [`tools/guitime.py:34`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/guitime.py#L34) `def start_display(workdir)` -- Starts Xvfb and a nested weston; returns (env, processes) or None when unavailable.
- `one_run` (function) [`tools/guitime.py:65`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/guitime.py#L65) `def one_run(binary, page, env, hosts_dir, tmp)`
- `main` (function) [`tools/guitime.py:94`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/guitime.py#L94) `def main()`

## tools/mutate.py
- `line_sites` (function) [`tools/mutate.py:41`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/mutate.py#L41) `def line_sites(text)`
- `mutate_line` (function) [`tools/mutate.py:75`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/mutate.py#L75) `def mutate_line(line, op)`
- `find_modules` (function) [`tools/mutate.py:107`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/mutate.py#L107) `def find_modules(root)`
- `run_make` (function) [`tools/mutate.py:116`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/mutate.py#L116) `def run_make(root, target)`
- `run_bin` (function) [`tools/mutate.py:125`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/mutate.py#L125) `def run_bin(path)`
- `main` (function) [`tools/mutate.py:137`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/mutate.py#L137) `def main(argv)`

## tools/pngdiff.c
- `pd_reader_close` (function) [`tools/pngdiff.c:79`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L79) `static void pd_reader_close(pd_reader *r)`
- `pd_reader_open` (function) [`tools/pngdiff.c:88`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L88) `static int pd_reader_open(pd_reader *r, const char *path)` -- Opens `path` and normalises whatever colour type it carries into 8-bit RGB, so * the two passes below can assume...
- `png_set_background` (function) [`tools/pngdiff.c:116`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L116) `png_set_background(r->png, &(png_color_16)` -- Compose against white rather than dropping alpha: a transparent region of a screenshot is what the viewer would see...
- `pd_lum` (function) [`tools/pngdiff.c:141`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L141) `static double pd_lum(const png_byte *p)`
- `pd_background` (function) [`tools/pngdiff.c:147`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L147) `static int pd_background(const char *path, double *out_bg)` -- Pass 1: the modal luminance IS the page background.
- `pd_profile_of` (function) [`tools/pngdiff.c:175`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L175) `static int pd_profile_of(const char *path, pd_profile *out)` -- int b = (int)(pd_lum(&r.row[(size_t)x * 3u]) + 0.5); if (b < 0) b = 0; if (b > 255) b = 255; hist[b]++; } } int best...
- `pd_mae` (function) [`tools/pngdiff.c:227`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L227) `static double pd_mae(const double *a, const double *b, size_t n)`
- `main` (function) [`tools/pngdiff.c:233`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngdiff.c#L233) `int main(int argc, char **argv)`

## tools/pngprof.py
- `load_rows` (function) [`tools/pngprof.py:41`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngprof.py#L41) `def load_rows(path)`
- `lum` (function) [`tools/pngprof.py:95`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngprof.py#L95) `def lum(p)`
- `render_glyph` (function) [`tools/pngprof.py:99`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngprof.py#L99) `def render_glyph(v)`
- `main` (function) [`tools/pngprof.py:109`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/pngprof.py#L109) `def main(argv)`

## tools/prune.py
- `main` (function) [`tools/prune.py:21`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/prune.py#L21) `def main()`

## tools/snapshot.py
- `fetch` (function) [`tools/snapshot.py:18`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot.py#L18) `def fetch(url)`
- `expand_imports` (function) [`tools/snapshot.py:32`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot.py#L32) `def expand_imports(css, base, depth)` -- Replace each @import with the imported text (wrapped in @media when the import carries a media condition), resolved...
- `repl` (function) [`tools/snapshot.py:35`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot.py#L35) `def repl(m)`
- `inline_css` (function) [`tools/snapshot.py:49`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot.py#L49) `def inline_css(html, base)`
- `repl` (function) [`tools/snapshot.py:50`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot.py#L50) `def repl(m)`
- `main` (function) [`tools/snapshot.py:70`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot.py#L70) `def main()`

## tools/snapshot_age.py
- `main` (function) [`tools/snapshot_age.py:16`](https://github.com/grisuno/FreeDom/blob/123bfb2f8eb9d2929ec409ad05c0ebcd6e1d7b3d/tools/snapshot_age.py#L16) `def main()`

