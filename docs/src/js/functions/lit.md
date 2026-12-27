[**@lancedb/lancedb**](../README.md) • **Docs**

***

[@lancedb/lancedb](../globals.md) / lit

# Function: lit()

```ts
function lit(value): Expr
```

Create a string, numeric, date or binary literal. Unsafe integers are
represented as Float64. Pass a bigint to keep every digit of a 64-bit integer.

A Date is compared as an instant, whatever timezone the column has. A column
without a timezone holds UTC, which is how a Date is written to it.

For a date column, cast the literal to its type, for example
`lit(date).cast("Date32")`. The filter can then use an index on the column,
and the column can hold years outside 1677 to 2262.

## Parameters

* **value**:
    \| `string`
    \| `number`
    \| `bigint`
    \| `Uint8Array`
    \| `ArrayBuffer`
    \| `Date`

## Returns

[`Expr`](../classes/Expr.md)

## Example

```ts
table.query().where(col("createdAt").gte(new Date("2026-01-09")));
table.query().where(col("digest").eq(new Uint8Array([0xca, 0xfe])));
```
