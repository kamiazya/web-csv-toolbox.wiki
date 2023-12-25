[web-csv-toolbox](../README.md) / [Exports](../modules.md) / Token

# Interface: Token\<T\>

Token is a atomic unit of a CSV file.
It can be a field, field delimiter, or record delimiter.

**`Example`**

```ts
const fieldToken: Token = { type: Field, value: "foo" };
const fieldDelimiterToken: Token = { type: FieldDelimiter, value: "," };
const recordDelimiterToken: Token = { type: RecordDelimiter, value: "\n" };
```

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`TokenType`](../modules.md#tokentype) = [`TokenType`](../modules.md#tokentype) |

## Table of contents

### Properties

- [type](Token.md#type)
- [value](Token.md#value)

## Properties

### type

• **type**: `T`

#### Defined in

[src/common/types.ts:15](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L15)

___

### value

• **value**: `string`

#### Defined in

[src/common/types.ts:16](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L16)
