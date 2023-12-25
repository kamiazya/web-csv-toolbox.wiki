[web-csv-toolbox](../README.md) / [Exports](../modules.md) / streamingParse

# Namespace: streamingParse

## Table of contents

### Functions

- [toArray](streamingParse.md#toarray)
- [toArray](streamingParse.md#toarray-1)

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

[src/streamingParse.ts:19](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/streamingParse.ts#L19)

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

[src/streamingParse.ts:19](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/streamingParse.ts#L19)
