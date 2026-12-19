# src: tab_parent

*Community 11 | 21 files | cohesion 0.67*

## Definition

This community groups 21 file(s) rooted at `src` with dominant language c (cohesion 0.67). Central symbols: `A`, `ANY`, `CREATE`, `DELETE`, `FREEDOM_GL_WIRE_H`, `FREEDOM_GPU_PROC_H`, `FREEDOM_JS_WEBGL_CONSTS_H`, `FREEDOM_JS_WEBGL_H`. Core file: [`src/tab_parent.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab_parent.c) (75 symbols). Documented purpose: fuzz_gl_wire -- hostile WebGL command streams (spec/webgl.md). Oracle: a stream glw_check.

## Files

### `src` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`src/gl_wire.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/gl_wire.c) | c | utility | 22 | no |
| [`src/gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/gpu_exec.c) | c | utility | 28 | no |
| [`src/gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/gpu_proc.c) | c | utility | 14 | no |
| [`src/js_webgl.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/js_webgl.c) | c | utility | 11 | no |
| [`src/js_webgl_consts.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/js_webgl_consts.h) | h | utility | 1 | yes |
| [`src/os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/os_sandbox.c) | c | utility | 49 | no |
| [`src/renderer.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/renderer.c) | c | presentation | 6 | no |
| [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab.c) | c | utility | 70 | no |
| [`src/tab_child_js.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab_child_js.c) | c | utility | 21 | no |

### `include` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h) | h | utility | 34 | no |
| [`include/gpu_proc.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gpu_proc.h) | h | utility | 12 | no |
| [`include/js_webgl.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/js_webgl.h) | h | utility | 1 | no |
| [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/os_sandbox.h) | h | utility | 15 | no |
| [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/renderer.h) | h | presentation | 7 | no |

### `tests` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_gl_wire.c) | c | testing | 8 | yes |
| [`tests/test_gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_gpu_proc.c) | c | testing | 11 | yes |
| [`tests/test_os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_os_sandbox.c) | c | testing | 24 | no |
| [`tests/test_renderer.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_renderer.c) | c | testing | 8 | no |

### `fuzz` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fuzz/fuzz_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gl_wire.c) | c | utility | 2 | yes |
| [`fuzz/fuzz_gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c) | c | utility | 5 | yes |

*... and 1 more files in this community.*


## Key Symbols

- `byte` (function, [`fuzz/fuzz_gl_wire.c:3`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gl_wire.c#L3)) `* input byte for byte (nothing the decoder accepted is lost or invented);`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_gl_wire.c:11`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gl_wire.c#L11)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `add` (function, [`fuzz/fuzz_gpu_exec.c:17`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c#L17)) `static void add(uint8_t **b, size_t *n, size_t *cap, uint16_t op, const uint32_t`
- `write_seed` (function, [`fuzz/fuzz_gpu_exec.c:22`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c#L22)) `static void write_seed(const char *dir)`
- `A` (macro, [`fuzz/fuzz_gpu_exec.c:36`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c#L36)) `#define A(...)`
- `LLVMFuzzerInitialize` (function, [`fuzz/fuzz_gpu_exec.c:66`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c#L66)) `int LLVMFuzzerInitialize(int *argc, char ***argv)`
- `LLVMFuzzerTestOneInput` (function, [`fuzz/fuzz_gpu_exec.c:75`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c#L75)) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- `FREEDOM_GL_WIRE_H` (macro, [`include/gl_wire.h:2`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L2)) `#define FREEDOM_GL_WIRE_H`
- `GLW_MAX_STREAM` (macro, [`include/gl_wire.h:19`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L19)) `#define GLW_MAX_STREAM`
- `GLW_MAX_ARGS` (macro, [`include/gl_wire.h:20`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L20)) `#define GLW_MAX_ARGS`
- `GLW_MAX_OBJECTS` (macro, [`include/gl_wire.h:21`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L21)) `#define GLW_MAX_OBJECTS`
- `GLW_MAX_DIM` (macro, [`include/gl_wire.h:22`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L22)) `#define GLW_MAX_DIM`
- `GLW_MAX_SHADER` (macro, [`include/gl_wire.h:23`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L23)) `#define GLW_MAX_SHADER`
- `GLW_MAX_NAME` (macro, [`include/gl_wire.h:24`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L24)) `#define GLW_MAX_NAME`
- `GLW_MAX_BUFFER` (macro, [`include/gl_wire.h:25`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L25)) `#define GLW_MAX_BUFFER`
- `GLW_MAX_ATTRIBS` (macro, [`include/gl_wire.h:26`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L26)) `#define GLW_MAX_ATTRIBS`
- `GLW_MAX_UNITS` (macro, [`include/gl_wire.h:27`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L27)) `#define GLW_MAX_UNITS`
- `GLW_MAX_UNIFORM` (macro, [`include/gl_wire.h:28`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L28)) `#define GLW_MAX_UNIFORM`
- `GLW_MAX_DRAW` (macro, [`include/gl_wire.h:29`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L29)) `#define GLW_MAX_DRAW`
- `GLW_MAX_REPLY` (macro, [`include/gl_wire.h:30`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L30)) `#define GLW_MAX_REPLY`
- `glw_status` (enum, [`include/gl_wire.h:32`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L32))
- `glw_op` (enum, [`include/gl_wire.h:44`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L44))
- `glw_ukind` (enum, [`include/gl_wire.h:125`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L125)) - GLW_GET_SHADER_INFO_LOG,      /* shader -> blob GLW_GET_PROGRAM_PARAM,        /* program, pname GLW_
- `op` (type_alias, [`include/gl_wire.h:132`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L132)) `typedef struct glw_cmd { uint16_t op;`
- `glw_cmd` (struct, [`include/gl_wire.h:133`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L133))
- `GLW_HDR_BYTES` (macro, [`include/gl_wire.h:142`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L142)) `#define GLW_HDR_BYTES`
- `GLW_FLAG_WEBGL2` (macro, [`include/gl_wire.h:143`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L143)) `#define GLW_FLAG_WEBGL2`
- `GLW_FLAG_ALPHA` (macro, [`include/gl_wire.h:144`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L144)) `#define GLW_FLAG_ALPHA`
- `GLW_FLAG_DEPTH` (macro, [`include/gl_wire.h:145`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L145)) `#define GLW_FLAG_DEPTH`
- `GLW_FLAG_STENCIL` (macro, [`include/gl_wire.h:146`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h#L146)) `#define GLW_FLAG_STENCIL`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 24
- Cross-boundary resolved imports (EXTRACTED): 12

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- [layer strict] [`tests/test_renderer.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_renderer.c) (testing) -> [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/renderer.h) (presentation)

## Open Questions

- Why do 16 file(s) lack file-level docs (e.g. [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h))? What purpose do they serve?
- What would break if the most connected file in src: tab_parent changed?
- Should src: tab_parent be split, given cohesion 0.67?

## Sources

- [`fuzz/fuzz_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gl_wire.c)
- [`fuzz/fuzz_gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/fuzz/fuzz_gpu_exec.c)
- [`include/gl_wire.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gl_wire.h)
- [`include/gpu_proc.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/gpu_proc.h)
- [`include/js_webgl.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/js_webgl.h)
- [`include/os_sandbox.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/os_sandbox.h)
- [`include/renderer.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/include/renderer.h)
- [`src/gl_wire.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/gl_wire.c)
- [`src/gpu_exec.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/gpu_exec.c)
- [`src/gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/gpu_proc.c)
- [`src/js_webgl.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/js_webgl.c)
- [`src/js_webgl_consts.h`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/js_webgl_consts.h)
- [`src/os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/os_sandbox.c)
- [`src/renderer.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/renderer.c)
- [`src/tab.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab.c)
- [`src/tab_child_js.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab_child_js.c)
- [`src/tab_parent.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/src/tab_parent.c)
- [`tests/test_gl_wire.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_gl_wire.c)
- [`tests/test_gpu_proc.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_gpu_proc.c)
- [`tests/test_os_sandbox.c`](https://github.com/grisuno/FreeDom/blob/f29c9152722946b01bd61de1125422f8763f839b/tests/test_os_sandbox.c)
- *... and 1 more*
