[web-csv-toolbox](../README.md) / [Exports](../modules.md) / parseStringStream

# Namespace: parseStringStream

## Table of contents

### Functions

- [toArray](parseStringStream.md#toarray)
- [toArray](parseStringStream.md#toarray-1)

## Functions

### toArray

▸ **toArray**\<`Header`\>(`stream`, `options?`): `Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | `ReadableStream`\<`Uint8Array`\> |
| `options?` | [`ParseOptions`](../interfaces/ParseOptions.md)\<`Header`\> |

#### Returns

`Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Defined in

[src/parseStringStream.ts:44](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parseStringStream.ts#L44)

___

### toArray

▸ **toArray**\<`Header`\>(`stream`, `options?`): `Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | `ReadableStream`\<`Uint8Array`\> |
| `options?` | [`ParseOptions`](../interfaces/ParseOptions.md)\<`Header`\> |

#### Returns

`Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Defined in

[src/parseStringStream.ts:44](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parseStringStream.ts#L44)
