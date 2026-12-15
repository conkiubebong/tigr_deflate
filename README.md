# tigr_deflate

Raw DEFLATE (RFC 1951) decompression and compression written in Tigr. It has a streaming decoder with output limits and an encoder with zlib-style levels 0 to 9 and dynamic Huffman blocks. Raw streams only: no zlib or gzip headers, no checksums (see [tigr_compression](https://github.com/conkiubebong/tigr_compression) for those).

## Install

```
daomai install tigr_deflate
```

It depends on [tigr_bytesutil](https://github.com/conkiubebong/tigr_bytesutil). Verified targets: windows-x64 and linux-x64.

## Quick start

```tigr
from deflate import inflate_all
from deflate.deflate_encoder import deflate_bytes

data: list[int] = [72, 101, 108, 108, 111]
packed: list[int] = deflate_bytes(data)
restored: list[int] = inflate_all(packed, 1048576)
assert restored == data
print("ok", len(packed))
```

The second argument of `inflate_all` is the largest output you accept. Set it whenever the input is not trusted.

## Imports

| Import | Contents | Documentation |
|---|---|---|
| `deflate` | One-shot and streaming decompression | [Decompression](deflate/docs/decompression.md) |
| `deflate.deflate_encoder` | One-shot and streaming compression | [Compression](deflate/docs/compression.md) |
| `deflate_encoder` | The same names, for code written against release v0.2.0 | [Compression](deflate/docs/compression.md#import-names) |

All pages: [documentation index](deflate/docs/README.md).

## License

MIT or Apache-2.0, see [LICENSE-MIT](deflate/LICENSE-MIT) and [LICENSE-APACHE](deflate/LICENSE-APACHE). The zlib notice is in [LICENSE-UPSTREAM](deflate/LICENSE-UPSTREAM).
