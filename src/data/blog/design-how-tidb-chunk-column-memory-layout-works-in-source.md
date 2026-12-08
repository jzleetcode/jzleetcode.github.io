---
author: JZ
pubDatetime: 2026-12-08T19:00:00Z
modDatetime: 2026-12-08T19:00:00Z
title: System Design - How TiDB's Chunk and Column Store Rows in Memory
tags:
  - design-system
  - design-database
  - design-tidb
description: "Walk through TiDB's pkg/util/chunk: Chunk, Column, Row, and Codec. Learn the Arrow-style null bitmap, offsets, and data buffers, selection vectors, capacity growth, and tidb_max_chunk_size."
---

## Table of contents

## Context

Every executor in TiDB (TableReader, Selection, HashJoin, Limit, ...) has the same method, `Next(ctx, req *chunk.Chunk)`. Earlier posts on this blog followed those executors. This post looks at the thing they all pass around: the **Chunk**.

Small scope, four types, all in [`pkg/util/chunk`](https://github.com/pingcap/tidb/tree/master/pkg/util/chunk):

| Type     | File        | Job                                                            |
| -------- | ----------- | -------------------------------------------------------------- |
| `Chunk`  | `chunk.go`  | a batch of rows, stored column by column                       |
| `Column` | `column.go` | one column's bytes, in Apache Arrow layout                     |
| `Row`    | `row.go`    | a tiny "view" into one row of a Chunk                          |
| `Codec`  | `codec.go`  | turns a Chunk into bytes and back (for spilling to disk, etc.) |

## The Story: Why Not Just `[]Datum`?

Long ago TiDB executors passed rows one at a time as `[]types.Datum`. Each `Datum` is a struct with a kind tag plus an `interface{}`-like payload. For one million rows of `(id BIGINT, name VARCHAR)`, that means millions of small objects, a lot of garbage for Go's GC, and a function call per row.

In TiDB 2.0 the team moved to **Chunk**, borrowing the memory layout of [Apache Arrow](https://arrow.apache.org/docs/format/Columnar.html): store up to 1024 rows at a time, each column in one contiguous byte buffer. The comment in the source says it directly:

```go
// Column stores one column of data in Apache Arrow format.
type Column struct {
	length     int
	nullBitmap []byte  // bit 0 is null, 1 is not null
	offsets    []int64 // used for varLen column. Row i starts from data[offsets[i]]
	data       []byte
	elemBuf    []byte
	avoidReusing bool
}
```

## How the Pieces Fit

```
  +------------------------------- Chunk --------------------------------+
  | sel: []int (nil = all rows)    capacity    requiredRows              |
  |                                                                      |
  | columns[0] *Column (BIGINT)        columns[1] *Column (VARCHAR)      |
  |  length = 4                         length = 4                        |
  |  nullBitmap = 0b00001011            nullBitmap = 0b00001101           |
  |  data = [ 7 | 9 | 0 | 42 ]          offsets = [0, 3, 3, 8, 10]        |
  |          8B  8B  8B  8B             data    = "bobcarolhi"            |
  |  elemBuf = [8]byte scratch                                            |
  +----------------------------------------------------------------------+
            ^                                    ^
            |  Row{c: chunk, idx: 2}             |
            +------------- r.GetInt64(0) --------+-- r.GetString(1)
```

Row 2 has `id` NULL (bit 2 is 0, the 8 zero bytes are a placeholder) and `name = "carol"` (`data[3:8]`). Row 1 has `name` NULL: its offset does not move (`3 → 3`).

## Fixed-Length vs Variable-Length Columns

When a Column is created, `getFixedLen` in [`codec.go`](https://github.com/pingcap/tidb/blob/master/pkg/util/chunk/codec.go) decides its shape from the SQL type:

```go
switch colType.GetType() {
case mysql.TypeFloat:
	return 4
case mysql.TypeTiny, mysql.TypeShort, mysql.TypeInt24, mysql.TypeLong,
	mysql.TypeLonglong, mysql.TypeDouble, mysql.TypeYear, mysql.TypeDuration:
	return 8
case mysql.TypeDate, mysql.TypeDatetime, mysql.TypeTimestamp:
	return sizeTime
case mysql.TypeNewDecimal:
	return types.MyDecimalStructSize
default:
	return VarElemLen // -1: strings, JSON, enum, set, ...
}
```

Note that even a `TINYINT` gets 8 bytes: simpler code beats saving a few bytes.

**Fixed-length append** writes the value into the scratch `elemBuf`, then copies it into `data`:

```go
func (c *Column) AppendInt64(i int64) {
	*(*int64)(unsafe.Pointer(&c.elemBuf[0])) = i
	c.finishAppendFixed()
}

func (c *Column) finishAppendFixed() {
	c.data = append(c.data, c.elemBuf...)
	c.appendNullBitmap(true)
	c.length++
}
```

**Variable-length append** writes the bytes and records where they end:

```go
func (c *Column) AppendString(str string) {
	c.data = append(c.data, str...)
	c.finishAppendVar()
}

func (c *Column) finishAppendVar() {
	c.appendNullBitmap(true)
	c.offsets = append(c.offsets, int64(len(c.data)))
	c.length++
}
```

`offsets` always has `length + 1` entries (it starts as `[0]`), so row `i` is simply `data[offsets[i]:offsets[i+1]]`.

## The Null Bitmap

One bit per row, 1 = not null. Bit math from `column.go`:

```go
func (c *Column) appendNullBitmap(notNull bool) {
	idx := c.length >> 3          // which byte
	if idx >= len(c.nullBitmap) {
		c.nullBitmap = append(c.nullBitmap, 0)
	}
	if notNull {
		pos := uint(c.length) & 7 // which bit in that byte
		c.nullBitmap[idx] |= byte(1 << pos)
	}
}

func (c *Column) IsNull(rowIdx int) bool {
	nullByte := c.nullBitmap[rowIdx/8]
	return nullByte&(1<<(uint(rowIdx)&7)) == 0
}
```

`AppendNull` still pushes placeholder bytes (fixed) or a repeated offset (var), so row `i` is always at `data[i*8]`. That is what makes the next trick possible.

## Reading Without Copying

```go
func (c *Column) GetInt64(rowID int) int64 {
	return *(*int64)(unsafe.Pointer(&c.data[rowID*8]))
}

func (c *Column) Int64s() []int64 {
	if len(c.data) == 0 {
		return nil
	}
	return unsafe.Slice((*int64)(unsafe.Pointer(&c.data[0])), c.length)
}

func (c *Column) GetString(rowID int) string {
	return string(hack.String(c.data[c.offsets[rowID]:c.offsets[rowID+1]]))
}
```

`Int64s()` reinterprets the whole byte buffer as `[]int64` with zero copying. Vectorized expressions (`a + b` over 1024 rows) loop over such slices in tight, cache-friendly code. `hack.String` builds a string header pointing at the same bytes, so `GetString` does not allocate either — but it also means the string is only valid until the chunk is reset.

## Row: A Two-Word View

```go
type Row struct {
	c   *Chunk
	idx int
}

func (r Row) GetInt64(colIdx int) int64 {
	return r.c.columns[colIdx].GetInt64(r.idx)
}
```

A `Row` owns nothing; it is a pointer plus an index. Code that thinks row-by-row (hash join building a hash table, sort comparing two rows) uses `Row`, while the bytes stay columnar.

## The Selection Vector: Filtering Without Moving Data

When `SelectionExec` evaluates `WHERE age > 30`, it does not copy the surviving rows. It records their indexes in `sel`:

```go
func (c *Chunk) NumRows() int {
	if c.sel != nil {
		return len(c.sel)
	}
	...
	return c.columns[0].length
}

func (c *Chunk) GetRow(idx int) Row {
	if c.sel != nil {
		// if the Sel is [1, 5, 6], then logical 0 -> physical 1 ...
		return Row{c: c, idx: c.sel[idx]}
	}
	return Row{c: c, idx: idx}
}
```

```
  physical rows : 0  1  2  3  4  5  6  7
  sel           :    1           5  6
  logical rows  :    0           1  2        NumRows() = 3
```

## One Batch, End to End

```
 Parent exec        Child exec (e.g. TableReader)     Chunk / Column
     |                        |                             |
     | req.Reset()            |                             |
     |---------------------------------------------------->| length=0, sel=nil
     |                        |                             | (keep buffers)
     | Next(ctx, req)         |                             |
     |----------------------->|                             |
     |                        | for !req.IsFull():          |
     |                        |   AppendInt64 / AppendString|
     |                        |---------------------------->| grow data, offsets,
     |                        |                             | nullBitmap
     |<-----------------------| return                      |
     | req.Column(0).Int64s() / req.GetRow(i)               |
     |---------------------------------------------------->| zero-copy reads
     | (next round: Reset again, buffers reused)            |
```

`Reset` truncates slices to length 0 but keeps their capacity, so after warm-up an executor appends into memory it already owns — almost no new allocations per batch.

## How Big Is a Chunk? Capacity and requiredRows

```go
const (
	InitialCapacity = 32
	ZeroCapacity    = 0
)

func (c *Chunk) IsFull() bool {
	return c.NumRows() >= c.requiredRows
}

func reCalcCapacity(c *Chunk, maxChunkSize int) int {
	if c.NumRows() < c.capacity {
		return c.capacity
	}
	newCapacity := c.capacity * 2
	if newCapacity == 0 {
		newCapacity = InitialCapacity
	}
	return min(newCapacity, maxChunkSize)
}
```

A chunk starts small (`tidb_init_chunk_size`, default 32). Each time the executor fills it completely, `GrowAndReset` doubles it: 32 → 64 → ... → 1024 (`tidb_max_chunk_size`). Small queries like `SELECT ... LIMIT 1` never pay for a 1024-row buffer, while big scans quickly reach full size.

`requiredRows` is the other knob: a parent like `LimitExec` can say "I only need 5 rows" through `SetRequiredRows`, and children stop filling early because `IsFull()` returns true at 5.

## Codec: Chunk to Bytes

When a sort or hash join spills to disk, or when TiKV/TiFlash returns results in chunk encoding, `Codec` serializes column by column:

```
  per column:
  +---------+-----------+--------------------+------------------------+-----------+
  | length  | nullCount | nullBitmap         | offsets                | data      |
  | uint32  | uint32    | only if nullCount>0| only if var-len        | raw bytes |
  |         |           | (length+7)/8 bytes | (length+1)*8 bytes     |           |
  +---------+-----------+--------------------+------------------------+-----------+
```

Because the in-memory layout is already flat, `Encode` is mostly `append` calls, and `Decode` can point the new Column's slices directly at the input buffer.

## Important Configs

| Variable                | Default | Effect                                                                 |
| ----------------------- | ------- | ---------------------------------------------------------------------- |
| `tidb_max_chunk_size`   | 1024    | max rows per chunk; bigger = fewer `Next` calls, more memory per batch |
| `tidb_init_chunk_size`  | 32      | starting capacity before doubling                                      |
| `tidb_enable_chunk_rpc` | ON      | ask TiKV to return results in chunk encoding instead of row encoding   |
| `tidb_mem_quota_query`  | 1 GiB   | memory limit; chunk memory is tracked via `MemoryUsage()`              |

Defaults are in [`pkg/sessionctx/vardef/tidb_vars.go`](https://github.com/pingcap/tidb/blob/master/pkg/sessionctx/vardef/tidb_vars.go) (`DefInitChunkSize = 32`, `DefMaxChunkSize = 1024`).

## Gotchas for New Contributors

- **Strings are borrowed.** `GetString` points into `data`. If you keep it after the next `Reset`, it will change under you. Copy it if it must live longer.
- **Respect `sel`.** Code that reads `Column` slices directly (`Int64s()`) sees _physical_ rows, including filtered-out ones. Use `GetRow` / `NumRows` or check `Sel()`.
- **No validation.** The header comment says "All Chunk's API should not do the validation work." Appending a string to an int column will corrupt memory silently.

## Summary

- `Chunk` = up to 1024 rows stored as a list of `Column`s.
- `Column` = Arrow layout: null bitmap + (offsets) + one flat `data` buffer.
- `Row` = `(chunk, index)` view; `sel` filters rows without copying.
- Capacity starts at 32 and doubles to `tidb_max_chunk_size`; `requiredRows` lets parents stop children early.
- `Codec` writes that same layout to bytes for spilling and RPC.

## References

- [pkg/util/chunk/chunk.go](https://github.com/pingcap/tidb/blob/master/pkg/util/chunk/chunk.go)
- [pkg/util/chunk/column.go](https://github.com/pingcap/tidb/blob/master/pkg/util/chunk/column.go)
- [pkg/util/chunk/row.go](https://github.com/pingcap/tidb/blob/master/pkg/util/chunk/row.go)
- [pkg/util/chunk/codec.go](https://github.com/pingcap/tidb/blob/master/pkg/util/chunk/codec.go)
- [Apache Arrow Columnar Format](https://arrow.apache.org/docs/format/Columnar.html)
- [TiDB System Variables](https://docs.pingcap.com/tidb/stable/system-variables)
- [PingCAP blog — TiDB source code reading: Chunk and execution framework](https://pingcap.com/blog-cn/tidb-source-code-reading-10/)
