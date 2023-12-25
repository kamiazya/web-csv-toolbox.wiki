[web-csv-toolbox](../README.md) / [Exports](../modules.md) / RecordAssemblerTransformar

# Class: RecordAssemblerTransformar\<Header\>

A transform stream that converts a stream of tokens into a stream of rows.

**`Param`**

The options for the parser.

**`Example`**

```ts
new ReadableStream({
  start(controller) {
    controller.enqueue("name,age\r\n");
    controller.enqueue("Alice,20\r\n");
    controller.enqueue("Bob,25\r\n");
    controller.enqueue("Charlie,30\r\n");
    controller.close();
  })
  .pipeThrough(new LexerTransformer())
  .pipeThrough(new RecordAssemblerTransformar())
  .pipeTo(new WritableStream({ write(row) { console.log(row); }}));
// { name: "Alice", age: "20" }
// { name: "Bob", age: "25" }
// { name: "Charlie", age: "30" }
```

**`Example`**

```ts
new ReadableStream({
  start(controller) {
    controller.enqueue("Alice,20\r\n");
    controller.enqueue("Bob,25\r\n");
    controller.enqueue("Charlie,30\r\n");
    controller.close();
  }
})
.pipeThrough(new LexerTransformer())
.pipeThrough(new RecordAssemblerTransformar({ header: ["name", "age"] }))
.pipeTo(new WritableStream({ write(row) { console.log(row); }}));
// { name: "Alice", age: "20" }
// { name: "Bob", age: "25" }
// { name: "Charlie", age: "30" }
```

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `Header` | extends `ReadonlyArray`\<`string`\> | The type of the header row. |

## Hierarchy

- `TransformStream`\<[`Token`](../interfaces/Token.md), `Record`\<`Header`[`number`], `string` \| `undefined`\>\>

  ↳ **`RecordAssemblerTransformar`**

## Table of contents

### Constructors

- [constructor](RecordAssemblerTransformar.md#constructor)

### Properties

- [#darty](RecordAssemblerTransformar.md##darty)
- [#fieldIndex](RecordAssemblerTransformar.md##fieldindex)
- [#header](RecordAssemblerTransformar.md##header)
- [#row](RecordAssemblerTransformar.md##row)
- [readable](RecordAssemblerTransformar.md#readable)
- [writable](RecordAssemblerTransformar.md#writable)

### Methods

- [#setHeader](RecordAssemblerTransformar.md##setheader)

## Constructors

### constructor

• **new RecordAssemblerTransformar**\<`Header`\>(`options?`): [`RecordAssemblerTransformar`](RecordAssemblerTransformar.md)\<`Header`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Header` | extends readonly `string`[] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`RecordAssemblerOptions`](../interfaces/RecordAssemblerOptions.md)\<`Header`\> |

#### Returns

[`RecordAssemblerTransformar`](RecordAssemblerTransformar.md)\<`Header`\>

#### Overrides

TransformStream\&lt;Token, Record\&lt;Header[number], string \| undefined\&gt;\&gt;.constructor

#### Defined in

[src/transformers/RecordAssemblerTransformar.ts:58](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/RecordAssemblerTransformar.ts#L58)

## Properties

### #darty

• `Private` **#darty**: `boolean` = `false`

#### Defined in

[src/transformers/RecordAssemblerTransformar.ts:56](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/RecordAssemblerTransformar.ts#L56)

___

### #fieldIndex

• `Private` **#fieldIndex**: `number` = `0`

#### Defined in

[src/transformers/RecordAssemblerTransformar.ts:53](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/RecordAssemblerTransformar.ts#L53)

___

### #header

• `Private` **#header**: `undefined` \| `Header`

#### Defined in

[src/transformers/RecordAssemblerTransformar.ts:55](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/RecordAssemblerTransformar.ts#L55)

___

### #row

• `Private` **#row**: `string`[] = `[]`

#### Defined in

[src/transformers/RecordAssemblerTransformar.ts:54](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/RecordAssemblerTransformar.ts#L54)

___

### readable

• `Readonly` **readable**: `ReadableStream`\<`Record`\<`Header`[`number`], `undefined` \| `string`\>\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TransformStream/readable)

#### Inherited from

TransformStream.readable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22417

___

### writable

• `Readonly` **writable**: `WritableStream`\<[`Token`](../interfaces/Token.md)\<[`TokenType`](../modules.md#tokentype)\>\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/TransformStream/writable)

#### Inherited from

TransformStream.writable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22419

## Methods

### #setHeader

▸ **#setHeader**(`header`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `header` | `Header` |

#### Returns

`void`

#### Defined in

[src/transformers/RecordAssemblerTransformar.ts:118](https://github.com/kamiazya/web-csv-toolbox/blob/8e8a071/src/transformers/RecordAssemblerTransformar.ts#L118)
