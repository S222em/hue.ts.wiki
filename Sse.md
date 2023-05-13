# Class: Sse

## Table of contents

### Constructors

- [constructor](../wiki/Sse#constructor)

### Properties

- [bridge](../wiki/Sse#bridge)
- [connection](../wiki/Sse#connection)
- [dispatcher](../wiki/Sse#dispatcher)

### Methods

- [add](../wiki/Sse#add)
- [connect](../wiki/Sse#connect)
- [debug](../wiki/Sse#debug)
- [delete](../wiki/Sse#delete)
- [event](../wiki/Sse#event)
- [parse](../wiki/Sse#parse)
- [update](../wiki/Sse#update)

## Constructors

### constructor

• **new Sse**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Defined in

[src/connections/Sse.ts:39](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L39)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Defined in

[src/connections/Sse.ts:35](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L35)

___

### connection

• `Optional` **connection**: `BodyReadable` & `BodyMixin`

#### Defined in

[src/connections/Sse.ts:37](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L37)

___

### dispatcher

• `Readonly` **dispatcher**: `Agent`

#### Defined in

[src/connections/Sse.ts:36](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L36)

## Methods

### add

▸ **add**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Record`<`string`, `any`\> |

#### Returns

`void`

#### Defined in

[src/connections/Sse.ts:108](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L108)

___

### connect

▸ **connect**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/connections/Sse.ts:57](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L57)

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

[src/connections/Sse.ts:53](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L53)

___

### delete

▸ **delete**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Record`<`string`, `any`\> |

#### Returns

`void`

#### Defined in

[src/connections/Sse.ts:130](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L130)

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

[src/connections/Sse.ts:82](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L82)

___

### parse

▸ **parse**(`raw`): `Record`<`string`, `any`\>[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `raw` | `string` |

#### Returns

`Record`<`string`, `any`\>[]

#### Defined in

[src/connections/Sse.ts:144](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L144)

___

### update

▸ **update**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Record`<`string`, `any`\> |

#### Returns

`void`

#### Defined in

[src/connections/Sse.ts:118](https://github.com/S222em/hue.ts/blob/b1c3250/src/connections/Sse.ts#L118)
