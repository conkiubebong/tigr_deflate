# Troubleshooting

## Error messages

All errors are `ValueError`.

| Message | Cause |
|---|---|
| `tigr-deflate: corrupt or truncated DEFLATE stream` | Bad input, input that ends before the final block, a distance beyond the window, or a wrong output size in `inflate_into` |
| `tigr-deflate: output limit exceeded` | The output would be larger than `max_output` (or than the buffer of `inflate_into`) |
| `tigr-deflate: expansion ratio limit exceeded` | `max_ratio` of an `Inflater` was exceeded |
| `tigr-deflate: invalid input offset or decode limits` | Bad `start`, limit or window in the offset functions |
| `tigr-deflate: invalid input range or window` | Bad range or window in `inflate_into` |
| `tigr-deflate: invalid output limit` | Negative limit passed to `inflater` |
| `tigr-deflate: dictionary must be set before ...` | `set_dictionary` was called too late |
| `tigr-deflate: compression level must be -1 or 0 to 9` | Bad level |
| `tigr-deflate: invalid flush mode` | `flush` got a value other than 2, 3 or 4 |
| `tigr-deflate: stream already finished` | The encoder was used after it ended |
| `DEFLATE input item is not a byte` | Encoder input outside 0 to 255 |

## The data starts with `78 9c` or `1f 8b`

That is a zlib or gzip stream. This module reads raw DEFLATE only. Use [tigr-compression](https://github.com/conkiubebong/tigr-compression) for those formats.

## `feed` returns nothing

The decoder returns output as soon as it has it, but the encoder buffers until a block is complete. Call [`flush` or `finish`](compression.md#flush-modes).

## Release v0.2.0

The v0.2.0 release has the encoder as a separate top-level file, so there it is imported as `from deflate_encoder import ...`. The current source has it inside the package: `from deflate.deflate_encoder import ...`. `inflate_into` is also newer than v0.2.0.

## Supported targets

`update.json` lists windows-x64 and linux-x64 as verified. Android ARM64 is not supported.
