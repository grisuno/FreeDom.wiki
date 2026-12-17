# src: tab_parent

*Community 10 | 26 files | cohesion 0.69*

## Definition

This community groups 26 file(s) rooted at `src` with dominant language c (cohesion 0.69). Central symbols: `A`, `ANY`, `CANARY`, `CREATE`, `DELETE`, `FMZ_CANARY`, `FMZ_MAX`, `FREEDOM_GL_WIRE_H`. Core file: [`src/tab_parent.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/tab_parent.c) (75 symbols). Documented purpose: fuzz_gl_wire -- hostile WebGL command streams (spec/webgl.md). Oracle: a stream glw_check.

## Files

### `src` (12 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/gl_wire.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/gl_wire.c) | c | utility | 22 | no |
| [`src/gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/gpu_exec.c) | c | utility | 28 | no |
| [`src/gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/gpu_proc.c) | c | utility | 14 | no |
| [`src/js_webgl.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_webgl.c) | c | utility | 11 | no |
| [`src/js_webgl_consts.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_webgl_consts.h) | h | utility | 1 | yes |
| [`src/media_convert.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/media_convert.c) | c | utility | 10 | yes |

### `include` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h) | h | utility | 34 | no |
| [`include/gpu_proc.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gpu_proc.h) | h | utility | 12 | no |
| [`include/js_webgl.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_webgl.h) | h | utility | 1 | no |
| [`include/media_convert.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/media_convert.h) | h | utility | 8 | no |
| [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/os_sandbox.h) | h | utility | 15 | no |
| [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/renderer.h) | h | presentation | 7 | no |

### `tests` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/tests/test_gl_wire.c) | c | testing | 8 | yes |
| [`tests/test_gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/tests/test_gpu_proc.c) | c | testing | 11 | yes |
| [`tests/test_media_convert.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/tests/test_media_convert.c) | c | testing | 12 | yes |
| [`tests/test_os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/tests/test_os_sandbox.c) | c | testing | 24 | no |
| [`tests/test_renderer.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/tests/test_renderer.c) | c | testing | 8 | no |

### `fuzz` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gl_wire.c) | c | utility | 2 | yes |
| [`fuzz/fuzz_gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c) | c | utility | 5 | yes |
| [`fuzz/fuzz_media_convert.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_media_convert.c) | c | utility | 3 | yes |

*... and 6 more files in this community.*


## Key Symbols

- `byte` (function, [`fuzz/fuzz_gl_wire.c:3`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gl_wire.c#L3)) `* input byte for byte (nothing the decoder accepted is lost or invented);`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_gl_wire.c:11`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gl_wire.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `add` (function, [`fuzz/fuzz_gpu_exec.c:17`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c#L17)) `static void add(uint8_t **b, size_t *n, size_t *cap, uint16_t op, const uint32_t`
- `write_seed` (function, [`fuzz/fuzz_gpu_exec.c:22`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c#L22)) `static void write_seed(const char *dir)`
- `A` (macro, [`fuzz/fuzz_gpu_exec.c:36`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c#L36)) `#define A(...)`
- `LLVMFuzzerInitialize` (function, [`fuzz/fuzz_gpu_exec.c:66`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c#L66)) `int LLVMFuzzerInitialize(int *argc, char ***argv)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_gpu_exec.c:75`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c#L75)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FMZ_CANARY` (macro, [`fuzz/fuzz_media_convert.c:10`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_media_convert.c#L10)) `#define FMZ_CANARY`
- `FMZ_MAX` (macro, [`fuzz/fuzz_media_convert.c:11`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_media_convert.c#L11)) `#define FMZ_MAX`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_media_convert.c:16`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_media_convert.c#L16)) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- `FREEDOM_GL_WIRE_H` (macro, [`include/gl_wire.h:2`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L2)) `#define FREEDOM_GL_WIRE_H`
- `GLW_MAX_STREAM` (macro, [`include/gl_wire.h:19`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L19)) `#define GLW_MAX_STREAM`
- `GLW_MAX_ARGS` (macro, [`include/gl_wire.h:20`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L20)) `#define GLW_MAX_ARGS`
- `GLW_MAX_OBJECTS` (macro, [`include/gl_wire.h:21`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L21)) `#define GLW_MAX_OBJECTS`
- `GLW_MAX_DIM` (macro, [`include/gl_wire.h:22`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L22)) `#define GLW_MAX_DIM`
- `GLW_MAX_SHADER` (macro, [`include/gl_wire.h:23`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L23)) `#define GLW_MAX_SHADER`
- `GLW_MAX_NAME` (macro, [`include/gl_wire.h:24`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L24)) `#define GLW_MAX_NAME`
- `GLW_MAX_BUFFER` (macro, [`include/gl_wire.h:25`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L25)) `#define GLW_MAX_BUFFER`
- `GLW_MAX_ATTRIBS` (macro, [`include/gl_wire.h:26`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L26)) `#define GLW_MAX_ATTRIBS`
- `GLW_MAX_UNITS` (macro, [`include/gl_wire.h:27`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L27)) `#define GLW_MAX_UNITS`
- `GLW_MAX_UNIFORM` (macro, [`include/gl_wire.h:28`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L28)) `#define GLW_MAX_UNIFORM`
- `GLW_MAX_DRAW` (macro, [`include/gl_wire.h:29`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L29)) `#define GLW_MAX_DRAW`
- `GLW_MAX_REPLY` (macro, [`include/gl_wire.h:30`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L30)) `#define GLW_MAX_REPLY`
- `glw_status` (enum, [`include/gl_wire.h:32`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L32))
- `glw_op` (enum, [`include/gl_wire.h:44`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L44))
- `glw_ukind` (enum, [`include/gl_wire.h:125`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L125)) - GLW_GET_SHADER_INFO_LOG,      /* shader -> blob GLW_GET_PROGRAM_PARAM,        /* program, pname GLW_
- `op` (type_alias, [`include/gl_wire.h:132`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L132)) `typedef struct glw_cmd { uint16_t op;`
- `glw_cmd` (struct, [`include/gl_wire.h:133`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L133))
- `GLW_HDR_BYTES` (macro, [`include/gl_wire.h:142`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L142)) `#define GLW_HDR_BYTES`
- `GLW_FLAG_WEBGL2` (macro, [`include/gl_wire.h:143`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h#L143)) `#define GLW_FLAG_WEBGL2`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 29
- Cross-boundary resolved imports (EXTRACTED): 13

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [layer strict] [`tests/test_renderer.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/tests/test_renderer.c) (testing) -> [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/renderer.h) (presentation)

## Open Questions

- Why do 18 file(s) lack file-level docs (e.g. [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h))? What purpose do they serve?
- What would break if the most connected file in src: tab_parent changed?
- Should src: tab_parent be split, given cohesion 0.69?

## Sources

- [`fuzz/fuzz_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gl_wire.c)
- [`fuzz/fuzz_gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_gpu_exec.c)
- [`fuzz/fuzz_media_convert.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/fuzz/fuzz_media_convert.c)
- [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gl_wire.h)
- [`include/gpu_proc.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/gpu_proc.h)
- [`include/js_webgl.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/js_webgl.h)
- [`include/media_convert.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/media_convert.h)
- [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/os_sandbox.h)
- [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/include/renderer.h)
- [`src/gl_wire.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/gl_wire.c)
- [`src/gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/gpu_exec.c)
- [`src/gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/gpu_proc.c)
- [`src/js_webgl.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_webgl.c)
- [`src/js_webgl_consts.h`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/js_webgl_consts.h)
- [`src/media_convert.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/media_convert.c)
- [`src/media_decoder.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/media_decoder.c)
- [`src/os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/os_sandbox.c)
- [`src/renderer.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/renderer.c)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/tab.c)
- [`src/tab_child_js.c`](https://github.com/grisuno/FreeDom/blob/312a707eeb4e77dae414e00221d51181cf4f6de7/src/tab_child_js.c)
- *... and 6 more*
