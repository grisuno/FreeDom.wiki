# Subsystem: fuzz (page 2 of 2)
Previous: [KB_fuzz.md](Agent-KB_fuzz)

## fuzz/fuzz_wasm.c
- Doc: fuzz_wasm -- hostile bytes into WAMR's loader, then instantiate and run every nullary export...
- Layer: utility
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 14) `int LLVMFuzzerTestOneInput(const uint8_t *d, size_t n)`
- Depends on: [`include/freedom_config.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/freedom_config.h), [`include/wamr_glue.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/wamr_glue.h)

## fuzz/fuzz_web_storage.c
- Layer: data_access
- Language: c
- Depends on: [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/web_storage.h)

## fuzz/fuzz_webfont.c
- Doc: libFuzzer harness for the webfont lookahead scanner (spec/webfont.md).
- Layer: utility
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/webfont.h)

## fuzz/fuzz_webfont_register.c
- Layer: utility
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 26) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `FZ_GLYPHS` (macro, line 24) `#define FZ_GLYPHS`
- Depends on: [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/text_shape.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/aa4bffae64279747b23effa559e5f6b6dd533cc1/include/webfont.h)

