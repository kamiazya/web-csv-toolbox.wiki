[web-csv-toolbox](../README.md) / [Exports](../modules.md) / CommonOptions

# Interface: CommonOptions

CSV Common Options.

## Hierarchy

- **`CommonOptions`**

  ↳ [`ParseOptions`](ParseOptions.md)

## Table of contents

### Properties

- [demiliter](CommonOptions.md#demiliter)
- [quotation](CommonOptions.md#quotation)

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

#### Defined in

[src/common/types.ts:40](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L40)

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

#### Defined in

[src/common/types.ts:49](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L49)
