# Decompression

Everything on this page is imported from `deflate`. Decoding errors raise `ValueError`. The decoder uses only the low 8 bits of each input item.

## Decode a whole buffer

`inflate_all(data: list[int], max_output: int) -> list[int]`

Decodes one complete stream. It raises `ValueError` if the stream is corrupt or truncated, if the output would exceed `max_output` bytes, or if `max_output` is negative. Bytes after the end of the stream are ignored.

```tigr
from deflate import inflate_all

# "4142" stored in a single uncompressed block
packed: list[int] = [1, 2, 0, 253, 255, 65, 66]
assert inflate_all(packed, 100) == [65, 66]

try:
    inflate_all(packed, 1)
except ValueError:
    print("rejected: more than 1 byte of output")
```

## Decode a stream in chunks

Create a decoder with `inflater(max_output: int) -> Inflater`. `max_output` is a hard limit on the total output of the stream.

| Member | Meaning |
|---|---|
| `feed(data) -> list[int]` | Consume a chunk and return the output it completes (possibly empty) |
| `finished() -> bool` | True after the final block was decoded |
| `unused() -> list[int]` | Bytes received after the end of the stream; empty until `finished()` |
| `total_in() -> int` | Stream bytes consumed, excluding unused trailing bytes |
| `total_out() -> int` | Output bytes produced |
| `set_dictionary(dictionary)` | Preload history, see [below](#preset-dictionary) |
| `max_distance` | Largest accepted back-reference distance, default 32768 |
| `max_ratio` | Optional expansion limit, default 0 (off) |

Read `total_in()` when `finished()` first becomes true. In the current version, bytes passed to `feed` after that call are added to `unused()` but also lower `total_in()`.

A truncated stream does not raise from `feed`: the decoder waits for more input. Check `finished()` when your input ends. After `feed` has raised, the decoder stays failed and every later call raises again.

```tigr
from deflate import Inflater, inflater

packed: list[int] = [1, 2, 0, 253, 255, 65, 66, 9, 9]
st: Inflater = inflater(1000)
out: list[int] = []
pos: int = 0
while not st.finished() and pos < len(packed):
    got: list[int] = st.feed([packed[pos]])
    out.extend(got)
    pos += 1

assert st.finished()
assert out == [65, 66]
assert st.total_in() == 7 and st.total_out() == 2

st.feed(packed[pos:])
assert st.unused() == [9, 9]
print("ok")
```

### Expansion ratio limit

With `max_ratio` above 0, `feed` raises `ValueError` when the output exceeds `max_ratio` times the consumed input plus 4096 bytes. The check runs when a compressed block ends, not after every byte, so keep `max_output` as the real bound.

```tigr
from deflate import Inflater, inflater
from deflate.deflate_encoder import deflate_bytes

zeros: list[int] = []
zeros.resize(200000)
packed: list[int] = deflate_bytes(zeros)

st: Inflater = inflater(1000000)
st.max_ratio = 20
try:
    st.feed(packed)
except ValueError:
    print("rejected: expands too much")
```

### Preset dictionary

`set_dictionary` loads up to 32768 bytes of history (the last 32768 if you pass more). Call it before the first `feed`, otherwise it raises `ValueError`. The dictionary is not part of the output and does not count against `max_output`. The data must have been [compressed with the same dictionary](compression.md#preset-dictionary).

## Decode at an offset inside a buffer

Use these when a DEFLATE stream is embedded in a larger format.

| Function | Meaning |
|---|---|
| `inflate_bytes(data, start, max_output) -> State` | Decode one stream that starts at `start` |
| `inflate_source(data) -> State` | Copy the input once, to decode several streams from it |
| `inflate_at(state, start, max_output)` | Decode at `start` into `state`, replacing the previous output |
| `inflate_at_window(state, start, max_output, max_distance)` | Same, with a smaller window (1 to 32768) |

After success `state.out` holds the output and `state.pos` is the index of the first byte after the stream. An offset outside the buffer, a negative limit or an invalid window raises `ValueError`.

```tigr
from deflate import State, inflate_at, inflate_source

# one byte of header, an empty stream, a stored stream "AB", one trailing byte
data: list[int] = [77, 3, 0, 1, 2, 0, 253, 255, 65, 66, 99]
state: State = inflate_source(data)

inflate_at(state, 1, 0)
assert state.pos == 3 and len(state.out) == 0

inflate_at(state, state.pos, 2)
assert state.pos == 10 and state.out == [65, 66]
print("ok")
```

## Decode into a byte buffer of known size

`inflate_into(data: list[int], start: int, end: int, output: bytearray, max_distance: int = 32768) -> int`

Decodes the stream inside `[start, end)` into `output` and returns the index of the first unused input byte. The decoded size must equal `len(output)`; the buffer is never resized. An invalid range or window, corrupt input or a size mismatch raises `ValueError`, and the buffer may then hold partial output.

```tigr
from deflate import inflate_into

data: list[int] = [77, 3, 0, 1, 2, 0, 253, 255, 65, 66, 99]
output: bytearray = bytearray(2)
assert inflate_into(data, 3, 10, output) == 10
assert int(output[0]) == 65 and int(output[1]) == 66
print("ok")
```

## Hex strings

`inflate(hexdata: str) -> str` decodes a stream given as a hex string and returns the output as hex. It has no output limit, so use it only for trusted data and quick checks.

```tigr
from deflate import inflate

assert inflate("010200fdff4142") == "4142"
print("ok")
```
