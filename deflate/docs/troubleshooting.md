# Troubleshooting

## Error messages

All errors are `ValueError`.

| Message | Cause |
|---|---|
| `tigr_deflate: corrupt or truncated DEFLATE stream` | Bad input, input that ends before the final block, a distance beyond the window, or a wrong output size in `inflate_into` |
| `tigr_deflate: output limit exceeded` | The output would be larger than `max_output` (or than the buffer of `inflate_into`) |
| `tigr_deflate: expansion ratio limit exceeded` | `max_ratio` of an `Inflater` was exceeded |
| `tigr_deflate: invalid input offset or decode limits` | Bad `start`, limit or window in the offset functions |
| `tigr_deflate: invalid input range or window` | Bad range or window in `inflate_into` |
| `tigr_deflate: invalid output limit` | Negative limit passed to `inflater` |
| `tigr_deflate: dictionary must be set before ...` | `set_dictionary` was called too late |
| `tigr_deflate: compression level must be -1 or 0 to 9` | Bad level |
| `tigr_deflate: invalid flush mode` | `flush` got a value other than 2, 3 or 4 |
| `tigr_deflate: stream already finished` | The encoder was used after it ended |
| `DEFLATE input item is not a byte` | Encoder input outside 0 to 255 |

## The data starts with `78 9c` or `1f 8b`

That is a zlib or gzip stream. This module reads raw DEFLATE only. Use [tigr_compression](https://github.com/conkiubebong/tigr_compression) for those formats.

## `feed` returns nothing

The decoder returns output as soon as it has it, but the encoder buffers until a block is complete. Call [`flush` or `finish`](compression.md#flush-modes).

## Release v0.2.0

In the v0.2.0 release the encoder is imported only as `from deflate_encoder import ...`. The current source accepts that name and [`deflate.deflate_encoder`](compression.md#import-names). `inflate_into` is newer than v0.2.0.

## Supported targets

`update.json` lists windows-x64 and linux-x64 as verified. Android ARM64 is not supported.
