## Constants
```
CHUNKSIZE = 256
HEADEROVERHEAD = 1060
```

## File format description

Data | Offset in file (in bytes) | Size (in bytes)
--- | --- | ---
`HEADERSIZE`-`HEADEROVERHEAD` | 0x74 | 4
Number of tiles | 0x7c | 4
width | 0x41c | 4
height | 0x420 | 4
Offset in the file of tile number `n` | `HEADERSIZE` + `n` * 8 | 8

## Algorithm
Each tile has an index.
The first metadata can be retrieved with a call to the servlet with the peremeter "requestType=1"