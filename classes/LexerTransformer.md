[web-csv-toolbox](../README.md) / [Exports](../modules.md) / LexerTransformer

# Class: LexerTransformer

A transform stream that converts a stream of tokens into a stream of rows.

**`Example`**

```ts
new ReadableStream({
 start(controller) {
  controller.enqueue("name,age\r\n");
 controller.enqueue("Alice,20\r\n");
controller.close();
}
})
.pipeThrough(new LexerTransformer())
.pipeTo(new WritableStream({ write(token) { console.log(token); }}));
// { type: Field, value: "name" }
// { type: FieldDelimiter, value: "," }
// { type: Field, value: "age" }
// { type: RecordDelimiter, value: "\r\n" }
// { type: Field, value: "Alice" }
// { type: FieldDelimiter, value: "," }
// { type: Field, value: "20" }
// { type: RecordDelimiter, value: "\r\n" }
```

## Hierarchy

- `TransformStream`\<`string`, [`Token`](../interfaces/Token.md)\>

  ↳ **`LexerTransformer`**

## Table of contents

### Constructors

- [constructor](LexerTransformer.md#constructor)

### Properties

- [#buffer](LexerTransformer.md##buffer)
- [#demiliter](LexerTransformer.md##demiliter)
- [#demiliterLength](LexerTransformer.md##demiliterlength)
- [#matcher](LexerTransformer.md##matcher)
- [#quotation](LexerTransformer.md##quotation)
- [#quotationLength](LexerTransformer.md##quotationlength)
- [readable](LexerTransformer.md#readable)
- [writable](LexerTransformer.md#writable)

### Accessors

- [demiliter](LexerTransformer.md#demiliter)
- [quotation](LexerTransformer.md#quotation)

### Methods

- [#nextToken](LexerTransformer.md##nexttoken)
- [#tokens](LexerTransformer.md##tokens)
- [extractQuotedString](LexerTransformer.md#extractquotedstring)

## Constructors

### constructor

• **new LexerTransformer**(`«destructured»?`): [`LexerTransformer`](LexerTransformer.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [`CommonOptions`](../interfaces/CommonOptions.md) |

#### Returns

[`LexerTransformer`](LexerTransformer.md)

#### Overrides

TransformStream\&lt;string, Token\&gt;.constructor

#### Defined in

[src/transformers/LexerTransformer.ts:50](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L50)

## Properties

### #buffer

• `Private` **#buffer**: `string` = `""`

#### Defined in

[src/transformers/LexerTransformer.ts:42](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L42)

___

### #demiliter

• `Private` **#demiliter**: `string`

#### Defined in

[src/transformers/LexerTransformer.ts:37](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L37)

___

### #demiliterLength

• `Private` **#demiliterLength**: `number`

#### Defined in

[src/transformers/LexerTransformer.ts:38](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L38)

___

### #matcher

• `Private` **#matcher**: `RegExp`

#### Defined in

[src/transformers/LexerTransformer.ts:41](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L41)

___

### #quotation

• `Private` **#quotation**: `string`

#### Defined in

[src/transformers/LexerTransformer.ts:39](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L39)

___

### #quotationLength

• `Private` **#quotationLength**: `number`

#### Defined in

[src/transformers/LexerTransformer.ts:40](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L40)

___

### readable

• `Readonly` **readable**: `ReadableStream`\<[`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TransformStream/readable)

#### Inherited from

TransformStream.readable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22417

___

### writable

• `Readonly` **writable**: `WritableStream`\<`string`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TransformStream/writable)

#### Inherited from

TransformStream.writable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22419

## Accessors

### demiliter

• `get` **demiliter**(): `string`

#### Returns

`string`

#### Defined in

[src/transformers/LexerTransformer.ts:43](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L43)

___

### quotation

• `get` **quotation**(): `string`

#### Returns

`string`

#### Defined in

[src/transformers/LexerTransformer.ts:46](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L46)

## Methods

### #nextToken

▸ **#nextToken**(`«destructured»?`): ``null`` \| [`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `flush` | `undefined` \| `boolean` |

#### Returns

``null`` \| [`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>

#### Defined in

[src/transformers/LexerTransformer.ts:118](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L118)

___

### #tokens

▸ **#tokens**(`«destructured»`): `Generator`\<[`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>, `any`, `unknown`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `flush` | `boolean` |

#### Returns

`Generator`\<[`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>, `any`, `unknown`\>

#### Defined in

[src/transformers/LexerTransformer.ts:86](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L86)

___

### extractQuotedString

▸ **extractQuotedString**(): ``null`` \| [`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>

#### Returns

``null`` \| [`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>

#### Defined in

[src/transformers/LexerTransformer.ts:167](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/LexerTransformer.ts#L167)
