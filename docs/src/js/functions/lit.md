[**@lancedb/lancedb**](../README.md) • **Docs**

***

[@lancedb/lancedb](../globals.md) / lit

# Function: lit()

```ts
function lit(value): Expr
```

Create a string, numeric, timestamp or binary literal. Unsafe integers are
represented as Float64. Pass a bigint to keep every digit of a 64-bit integer.

A Date is compared as an instant, whatever timezone the column has. Columns
without a timezone are read as UTC, which is how LanceDB stores a Date. For a
date column, `lit(date).cast("Date32")` compares whole UTC days and can use an
index. An invalid Date throws RangeError.

## Parameters

* **value**:
    \| `string`
    \| `number`
    \| `bigint`
    \| `Uint8Array`
    \| `Date`

## Returns

[`Expr`](../classes/Expr.md)

## Example

```ts
import { col } from "@lancedb/lancedb";
const recent = col("createdAt").gte(new Date("2026-01-09T00:00:00Z"));
const match = col("digest").eq(new Uint8Array([0xca, 0xfe]));
```
