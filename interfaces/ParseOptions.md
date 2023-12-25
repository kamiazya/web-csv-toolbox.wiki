[web-csv-toolbox](../README.md) / [Exports](../modules.md) / ParseOptions

# Interface: ParseOptions\<Header\>

Parse options for CSV string.

## Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends `ReadonlyArray`\<`string`\> |

## Hierarchy

- [`CommonOptions`](CommonOptions.md)

- [`RecordAssemblerOptions`](RecordAssemblerOptions.md)\<`Header`\>

  ↳ **`ParseOptions`**

  ↳↳ [`ParseBinaryOptions`](ParseBinaryOptions.md)

## Table of contents

### Properties

- [demiliter](ParseOptions.md#demiliter)
- [header](ParseOptions.md#header)
- [quotation](ParseOptions.md#quotation)

## Properties

### demiliter

• `Optional` **demiliter**: `string`

CSV field delimiter.

**`Remarks`**

If you want to parse TSV, specify `'\t'`.

This library supports multi-character delimiters.

**`Default`**

```ts
','
```

#### Inherited from

[CommonOptions](CommonOptions.md).[demiliter](CommonOptions.md#demiliter)

#### Defined in

[src/common/types.ts:40](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L40)

___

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

#### Inherited from

[RecordAssemblerOptions](RecordAssemblerOptions.md).[header](RecordAssemblerOptions.md#header)

#### Defined in

[src/common/types.ts:120](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L120)

___

### quotation

• `Optional` **quotation**: `string`

CSV field quotation.

**`Remarks`**

This library supports multi-character quotations.

**`Default`**

```ts
'"'
```

#### Inherited from

[CommonOptions](CommonOptions.md).[quotation](CommonOptions.md#quotation)

#### Defined in

[src/common/types.ts:49](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L49)
