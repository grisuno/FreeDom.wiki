# Subsystem: fuzz (page 2 of 2)
Previous: [KB_fuzz.md](Agent-KB_fuzz)

## fuzz/fuzz_web_storage.c
- Layer: data_access
- Language: c
- Depends on: [`include/web_storage.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/web_storage.h)

## fuzz/fuzz_webfont.c
- Doc: libFuzzer harness for the webfont lookahead scanner (spec/webfont.md).
- Layer: utility
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 11) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
- Depends on: [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/webfont.h)

## fuzz/fuzz_webfont_register.c
- Layer: utility
- Language: c
- Symbols:
  - `LLVMFuzzerTestOneInput` (function, line 26) `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)`
  - `FZ_GLYPHS` (macro, line 24) `#define FZ_GLYPHS`
- Depends on: [`include/text_shape.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/text_shape.h), [`include/webfont.h`](https://github.com/grisuno/FreeDom/blob/8165ff104378eac91300a06f822cd12afa30d670/include/webfont.h)

