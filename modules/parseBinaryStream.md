[web-csv-toolbox](../README.md) / [Exports](../modules.md) / parseBinaryStream

# Namespace: parseBinaryStream

## Table of contents

### Functions

- [toArray](parseBinaryStream.md#toarray)
- [toArray](parseBinaryStream.md#toarray-1)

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
| `options?` | [`ParseBinaryOptions`](../interfaces/ParseBinaryOptions.md)\<`Header`\> |

#### Returns

`Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Defined in

[src/parseBinaryStream.ts:34](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parseBinaryStream.ts#L34)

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
| `options?` | [`ParseBinaryOptions`](../interfaces/ParseBinaryOptions.md)\<`Header`\> |

#### Returns

`Promise`\<[`CSVRecord`](../modules.md#csvrecord)\<`Header`\>[]\>

#### Defined in

[src/parseBinaryStream.ts:34](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parseBinaryStream.ts#L34)
