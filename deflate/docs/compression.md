# Compression

Everything on this page is imported from `deflate.deflate_encoder`. The output is a raw DEFLATE stream.

## Import names

`deflate_encoder` is a second name for the same module, kept because release v0.2.0 used it. `from deflate_encoder import ...` gives `Deflater`, `deflater`, `deflate_bytes`, `deflate_level` and the four `FLUSH_*` constants.

```tigr
from deflate import inflate_all
from deflate_encoder import deflate_bytes

assert inflate_all(deflate_bytes([5, 5, 5]), 3) == [5, 5, 5]
print("ok")
```

## Compress a whole buffer

| Function | Meaning |
|---|---|
| `deflate_bytes(data) -> list[int]` | Compress at level 6 |
| `deflate_level(data, level) -> list[int]` | Compress at level 0 to 9; -1 selects 6 |

An input item outside 0 to 255, or a level outside -1 to 9, raises `ValueError`.

```tigr
from deflate import inflate_all
from deflate.deflate_encoder import deflate_level

data: list[int] = []
for i in range(3000):
    data.append(65 + i % 4)

for level in range(0, 10):
    packed: list[int] = deflate_level(data, level)
    assert inflate_all(packed, len(data)) == data
    print(level, len(packed))
```

## Levels

| Level | Method |
|---|---|
| 0 | Stored blocks, no compression |
| 1 to 3 | Greedy matching |
| 4 to 9 | Lazy matching |

Levels use the same good, lazy, nice and chain settings as zlib. For levels 1 to 9 each block is written in the smallest of three forms: stored, fixed Huffman or dynamic Huffman.

## Compress a stream

Create an encoder with `deflater(level: int) -> Deflater`.

| Member | Meaning |
|---|---|
| `feed(data) -> list[int]` | Add input, return the compressed bytes that are ready |
| `flush(mode) -> list[int]` | End the current block and align to a byte boundary |
| `finish() -> list[int]` | Write the final block and return the rest |
| `finished() -> bool` | True after the stream has ended |
| `set_dictionary(dictionary)` | Prime the match window before the first `feed` |

Output comes in whole blocks, so `feed` often returns nothing for small input. Append everything that `feed`, `flush` and `finish` return. After the stream has ended, further input, `flush` or `finish` raise `ValueError`.

```tigr
from deflate import inflate_all
from deflate.deflate_encoder import Deflater, deflater

en: Deflater = deflater(6)
data: list[int] = []
packed: list[int] = []
for i in range(100):
    chunk: list[int] = [i, i, i, i, 7, 7, 7, 7]
    data.extend(chunk)
    part: list[int] = en.feed(chunk)
    packed.extend(part)
tail: list[int] = en.finish()
packed.extend(tail)

assert en.finished()
assert inflate_all(packed, len(data)) == data
print("ok", len(data), len(packed))
```

## Flush modes

| Constant | Value | Effect |
|---|---|---|
| `FLUSH_SYNC` | 2 | Appends an empty stored block, so a decoder can emit everything fed so far |
| `FLUSH_FULL` | 3 | Like sync, and forgets the history, so decoding can restart from this point |
| `FLUSH_FINISH` | 4 | Ends the stream, same as `finish()` |

Other values passed to `flush` raise `ValueError`. The module also defines `FLUSH_NONE` (0), which `flush` does not accept.

```tigr
from deflate import Inflater, inflater
from deflate.deflate_encoder import Deflater, deflater, FLUSH_SYNC

en: Deflater = deflater(6)
de: Inflater = inflater(1000)

first: list[int] = en.feed([1, 2, 3])
synced: list[int] = en.flush(FLUSH_SYNC)
first.extend(synced)
assert de.feed(first) == [1, 2, 3]
assert not de.finished()

second: list[int] = en.feed([4, 5])
tail: list[int] = en.finish()
second.extend(tail)
assert de.feed(second) == [4, 5]
assert de.finished()
print("ok")
```

## Preset dictionary

`set_dictionary` primes the match window with up to 32768 bytes (the last 32768 if you pass more). Call it once, before the first `feed`. The dictionary is not written to the stream, so the [decoder needs the same one](decompression.md#preset-dictionary).

```tigr
from deflate import Inflater, inflater
from deflate.deflate_encoder import Deflater, deflater

dictionary: list[int] = [10, 20, 30, 40, 50, 60, 70, 80]
message: list[int] = [10, 20, 30, 40, 50, 60, 70, 80]

en: Deflater = deflater(9)
en.set_dictionary(dictionary)
packed: list[int] = en.feed(message)
tail: list[int] = en.finish()
packed.extend(tail)

de: Inflater = inflater(1000)
de.set_dictionary(dictionary)
assert de.feed(packed) == message
print("ok", len(packed))
```
