# Development

## Source layout

| File | Contents |
|---|---|
| `deflate/__init__.tg` | RFC 1951 tables, the streaming `Inflater` engine, the one-shot decode functions |
| `deflate/deflate_encoder.tg` | Match finders, Huffman length generation, block writer, `Deflater` |
| `deflate_encoder.tg` | Re-exports the encoder under the `deflate_encoder` import name |

The decoder looks up Huffman codes of up to 10 bits (literal and length) or 8 bits (distance) in a table and reads longer codes bit by bit. Each block also gets a second table that packs a base length and its extra-bit count (or two literals that fit in 10 bits) into one entry. A tight loop decodes with that table while at least 8 input bytes and 270 output bytes of room remain, and the general loop handles everything else (block ends, long codes, buffer edges, errors). The history list grows in large steps from an estimate based on the input size and never past the output limit. When a chunk ends inside a symbol or a block header, it rolls back and reads it again with the next chunk. A streaming `Inflater` keeps at most about 96 KiB of history between calls before trimming it to 32768 bytes.

`deflate/__init__.tg` imports `hexcodec` from [tigr_bytesutil](https://github.com/conkiubebong/tigr_bytesutil) for the hex string API.

## Other names in `deflate`

These are visible to importers but are not needed to use the module.

- Tables used by the encoder: `LEN_BASE`, `LEN_EXTRA`, `DIST_BASE`, `DIST_EXTRA`, `CLC_ORDER`, `REV8`, `FIXED_LIT_LENS`, `FIXED_DIST_LENS`, plus `POW2`.
- Decoder constants: `Inflater.status` takes `ST_HEADER`, `ST_STORED`, `ST_CODES`, `ST_DONE`, `ST_FAILED`; `Inflater.err` takes `ERR_NONE`, `ERR_CORRUPT`, `ERR_LIMIT`, `ERR_RATIO`; `LIT_BITS`, `DIST_BITS`, `UNLIMITED`.
- Helpers of the earlier bit-by-bit decoder: `hexval`, `hex_to_byte`, `append_n`, `next_byte`, `read_bits`, `construct`, `decode_symbol`, `process_stored`, `process_fixed`, `process_dynamic`, `block_decode_loop`. The one-shot and streaming functions do not use that decoder.

## Tests

The tests need a checkout of `tigr_bytesutil` next to this repository.

```
powershell -NoProfile -ExecutionPolicy Bypass -File tests/run_tests.ps1
```

| Option | Adds |
|---|---|
| `-Daomai PATH` | Uses that compiler instead of `daomai` from the path |
| `-Differential` | Compares both directions against Go `compress/flate` at levels 0 to 9 (needs Go) |
| `-Rust` | Also compares against C zlib through a Rust program (needs cargo and a C compiler) |

`tests/bench.tg` and `tests/bench.ps1` measure throughput against the same reference programs.
