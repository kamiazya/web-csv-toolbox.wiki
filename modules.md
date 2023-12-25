[web-csv-toolbox](README.md) / Exports

# web-csv-toolbox

## Table of contents

### Namespaces

- [parse](modules/parse.md)
- [parseBinaryStream](modules/parseBinaryStream.md)
- [parseStringStream](modules/parseStringStream.md)
- [streamingParse](modules/streamingParse.md)

### Classes

- [LexerTransformer](classes/LexerTransformer.md)
- [RecordAssemblerTransformar](classes/RecordAssemblerTransformar.md)

### Interfaces

- [BinaryOptions](interfaces/BinaryOptions.md)
- [CommonOptions](interfaces/CommonOptions.md)
- [ParseBinaryOptions](interfaces/ParseBinaryOptions.md)
- [ParseOptions](interfaces/ParseOptions.md)
- [RecordAssemblerOptions](interfaces/RecordAssemblerOptions.md)
- [Token](interfaces/Token.md)

### Type Aliases

- [CSVRecord](modules.md#csvrecord)
- [TokenType](modules.md#tokentype)

### Variables

- [Field](modules.md#field)
- [FieldDelimiter](modules.md#fielddelimiter)
- [RecordDelimiter](modules.md#recorddelimiter)

### Functions

- [parse](modules.md#parse)
- [parseBinaryStream](modules.md#parsebinarystream)
- [parseStringStream](modules.md#parsestringstream)
- [streamingParse](modules.md#streamingparse)

## Type Aliases

### CSVRecord

Ƭ **CSVRecord**\<`Header`\>: `Record`\<`Header`[`number`], `string`\>

CSV Record.

**`Example`**

```ts
const record: CSVRecord<["foo", "bar"]> = {
  foo: "1",
  bar: "2",
};
```

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `Header` | extends `ReadonlyArray`\<`string`\> | Header of the CSV. |

#### Defined in

[src/common/types.ts:149](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L149)

___

### TokenType

Ƭ **TokenType**: typeof [`FieldDelimiter`](modules.md#fielddelimiter) \| typeof [`RecordDelimiter`](modules.md#recorddelimiter) \| typeof [`Field`](modules.md#field)

Type of a token for CSV.

#### Defined in

[src/common/types.ts:22](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/types.ts#L22)

## Variables

### Field

• `Const` **Field**: typeof [`Field`](modules.md#field)

Field is a symbol for field of CSV.

#### Defined in

[src/common/constants.ts:12](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/constants.ts#L12)

___

### FieldDelimiter

• `Const` **FieldDelimiter**: typeof [`FieldDelimiter`](modules.md#fielddelimiter)

FiledDelimiter is a symbol for field delimiter of CSV.

#### Defined in

[src/common/constants.ts:4](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/constants.ts#L4)

___

### RecordDelimiter

• `Const` **RecordDelimiter**: typeof [`RecordDelimiter`](modules.md#recorddelimiter)

RecordDelimiter is a symbol for record delimiter of CSV.

#### Defined in

[src/common/constants.ts:8](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/common/constants.ts#L8)

## Functions

### parse

▸ **parse**\<`Header`\>(`csv`, `options?`): `AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

Parse CSV to records.

String, Uint8Array, ReadableStream<string | Uint8Array> and Response are supported.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `csv` | `string` \| `Response` \| `ReadableStream`\<`string` \| `Uint8Array`\> | CSV string to parse |
| `options?` | [`ParseOptions`](interfaces/ParseOptions.md)\<`Header`\> | Parsing options. See [ParseOptions](interfaces/ParseOptions.md). |

#### Returns

`AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

**`Remarks`**

[streamingParse](modules.md#streamingparse), [parseBinaryStream](modules.md#parsebinarystream),
[parseStringStream](modules.md#parsestringstream) and parseResponse are used internally.
If you known the type of the stream, it performs better to use them directly.

If you want to parse a string, use [streamingParse](modules.md#streamingparse).
If you want to parse a Uint8Array, use parseStream.
If you want to parse a ReadableStream<string>, use [parseStringStream](modules.md#parsestringstream).
If you want to parse a ReadableStream<Uint8Array>, use [parseBinaryStream](modules.md#parsebinarystream).
If you want to parse a Response, use parseResponse.

#### Defined in

[src/parse.ts:28](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parse.ts#L28)

___

### parseBinaryStream

▸ **parseBinaryStream**\<`Header`\>(`stream`, `options?`): `AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

Parse CSV to records.
This function is for parsing a binary stream.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `stream` | `ReadableStream`\<`Uint8Array`\> | CSV string to parse |
| `options?` | [`ParseBinaryOptions`](interfaces/ParseBinaryOptions.md)\<`Header`\> | Parsing options. See [ParseBinaryOptions](interfaces/ParseBinaryOptions.md). |

#### Returns

`AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

**`Remarks`**

If you want to parse a string, use [streamingParse](modules/streamingParse.md).

#### Defined in

[src/parseBinaryStream.ts:14](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parseBinaryStream.ts#L14)

___

### parseStringStream

▸ **parseStringStream**\<`Header`\>(`stream`, `options?`): `AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

Parse CSV string to records.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `stream` | `ReadableStream`\<`string`\> | CSV string stream to parse |
| `options?` | [`ParseOptions`](interfaces/ParseOptions.md)\<`Header`\> | Parsing options. See [ParseOptions](interfaces/ParseOptions.md). |

#### Returns

`AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

#### Defined in

[src/parseStringStream.ts:14](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/parseStringStream.ts#L14)

___

### streamingParse

▸ **streamingParse**\<`Header`\>(`csv`, `options?`): `AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

Parse CSV string to records.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `csv` | `string` | CSV string to parse |
| `options?` | [`ParseOptions`](interfaces/ParseOptions.md)\<`Header`\> | Parsing options. See [ParseOptions](interfaces/ParseOptions.md). |

#### Returns

`AsyncIterableIterator`\<[`CSVRecord`](modules.md#csvrecord)\<`Header`\>\>

#### Defined in

[src/streamingParse.ts:12](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/streamingParse.ts#L12)
