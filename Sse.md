# Class: Sse

## Table of contents

### Constructors

- [constructor](../wiki/Sse#constructor)

### Properties

- [connection](../wiki/Sse#connection)
- [dispatcher](../wiki/Sse#dispatcher)
- [hue](../wiki/Sse#hue)

### Methods

- [\_parse](../wiki/Sse#_parse)
- [connect](../wiki/Sse#connect)
- [debug](../wiki/Sse#debug)
- [event](../wiki/Sse#event)

## Constructors

### constructor

• **new Sse**(`hue`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |

#### Defined in

[src/connections/Sse.ts:12](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L12)

## Properties

### connection

• `Optional` **connection**: `BodyReadable` & `BodyMixin`

#### Defined in

[src/connections/Sse.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L10)

___

### dispatcher

• `Readonly` **dispatcher**: `Agent`

#### Defined in

[src/connections/Sse.ts:9](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L9)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Defined in

[src/connections/Sse.ts:8](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L8)

## Methods

### \_parse

▸ **_parse**(`raw`): `Record`<`string`, `any`\>[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `raw` | `string` |

#### Returns

`Record`<`string`, `any`\>[]

#### Defined in

[src/connections/Sse.ts:82](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L82)

___

### connect

▸ **connect**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/connections/Sse.ts:30](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L30)

___

### debug

▸ **debug**(`message`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`void`

#### Defined in

[src/connections/Sse.ts:26](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L26)

___

### event

▸ **event**(`raw`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `raw` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/connections/Sse.ts:55](https://github.com/S222em/hue.ts/blob/7597b9c/src/connections/Sse.ts#L55)
