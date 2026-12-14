# tigr-deflate documentation

Raw DEFLATE ([RFC 1951](https://www.rfc-editor.org/rfc/rfc1951.html)) in Tigr. Data is passed as `list[int]` with one byte (0 to 255) per item.

| Page | Read it when you want to |
|---|---|
| [Decompression](decompression.md) | Decode a buffer or a stream and limit what it may produce |
| [Compression](compression.md) | Compress a buffer or a stream, flush, use a dictionary |
| [Troubleshooting](troubleshooting.md) | Understand an error, check supported targets |
| [Development](development.md) | Read the source layout and run the tests |

Install with `daomai install tigr-deflate`.

The module works on raw DEFLATE streams. It does not read or write zlib or gzip headers and does not compute CRC-32 or Adler-32. [tigr-compression](https://github.com/conkiubebong/tigr-compression) provides those formats.
