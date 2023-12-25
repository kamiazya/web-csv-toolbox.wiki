[web-csv-toolbox](../README.md) / [Exports](../modules.md) / RecordAssemblerOptions

# Interface: RecordAssemblerOptions\<Header\>

Record Assembler Options for CSV.

**`Remarks`**

If you specify `header: ['foo', 'bar']`,
the first record will be treated as a normal record.

If you don't specify `header`,
the first record will be treated as a header.

## Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends `ReadonlyArray`\<`string`\> |

## Hierarchy

- **`RecordAssemblerOptions`**

  ↳ [`ParseOptions`](ParseOptions.md)

## Table of contents

### Properties

- [header](RecordAssemblerOptions.md#header)

## Properties

### header

• `Optional` **header**: `Header`

CSV header.

**`Remarks`**

If you specify this option,
the first record will be treated as a normal record.

If you don't specify this option,
the first record will be treated as a header.

**`Default`**

```ts
undefined
```

#### Defined in

[src/common/types.ts:120](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L120)
