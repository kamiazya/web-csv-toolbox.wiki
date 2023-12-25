[web-csv-toolbox](../README.md) / [Exports](../modules.md) / parse

# Namespace: parse

## Table of contents

### Functions

- [toArray](parse.md#toarray)
- [toArray](parse.md#toarray-1)

## Functions

### toArray

▸ **toArray**\<`Header`\>(`csv`, `options?`): `Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `csv` | `string` \| `Response` \| `ReadableStream`\<`string` \| `Uint8Array`\> |
| `options?` | [`ParseOptions`](../interfaces/ParseOptions.md)\<`Header`\> |

#### Returns

`Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Defined in

[src/parse.ts:45](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parse.ts#L45)

___

### toArray

▸ **toArray**\<`Header`\>(`csv`, `options?`): `Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `csv` | `string` \| `Response` \| `ReadableStream`\<`string` \| `Uint8Array`\> |
| `options?` | [`ParseOptions`](../interfaces/ParseOptions.md)\<`Header`\> |

#### Returns

`Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Defined in

[src/parse.ts:45](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parse.ts#L45)
