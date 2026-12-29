# quilnath-press — a lossless (de)compressor

```sh
quilnath run subprojects/quilnath-press/press.zorve c [-f] [-o OUT] IN
quilnath run subprojects/quilnath-press/press.zorve d [-f] [-o OUT] IN
```

`-` as `IN` reads stdin, `-` as `OUT` writes stdout. Default outputs:
`IN.zpv` when compressing; `IN` with a trailing `.zpv` stripped (or
`IN.out`) when decompressing. Existing outputs are never overwritten
without `-f`.

## Format ZPV1

| Part | Size | Meaning |
| --- | --- | --- |
| magic | 4 bytes | `ZPV1` |
| original length | 8 bytes, little-endian | byte count of the original data |
| CRC32 | 4 bytes, little-endian | CRC-32 (IEEE polynomial) of the original data |
| chunks | variable | see below |

Chunks:

- **Literal**: one token byte `t < 128`, then `t + 1` (1–128) raw bytes.
- **Run**: one token byte `t >= 128`, then one byte repeated `t - 127`
  (1–128) times.

The encoder emits a run only for runs of length >= 3, and caps literal
chunks at 128 bytes. Decompression verifies the magic, that the decoded
length matches the header, and that the CRC32 matches; damaged,
truncated, or invalid input is reported as an error result (exit 1 with
a message), never a crash.

Limits: files of any size are handled in memory (this is a small tool
for project files); chunks are at most 128 bytes, so highly repetitive
input compresses well and random input grows by about one token byte
per 128 bytes plus the 16-byte header.
