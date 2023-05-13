# Class: Rest

## Table of contents

### Constructors

- [constructor](../wiki/Rest#constructor)

### Properties

- [bridge](../wiki/Rest#bridge)
- [dispatcher](../wiki/Rest#dispatcher)
- [limits](../wiki/Rest#limits)

### Methods

- [\_getLimit](../wiki/Rest#_getlimit)
- [\_queue](../wiki/Rest#_queue)
- [\_sanitizeRoute](../wiki/Rest#_sanitizeroute)
- [delete](../wiki/Rest#delete)
- [get](../wiki/Rest#get)
- [post](../wiki/Rest#post)
- [put](../wiki/Rest#put)

## Constructors

### constructor

• **new Rest**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Defined in

[src/connections/Rest.ts:30](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L30)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Defined in

[src/connections/Rest.ts:26](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L26)

___

### dispatcher

• `Readonly` **dispatcher**: `Agent`

#### Defined in

[src/connections/Rest.ts:27](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L27)

___

### limits

• `Readonly` **limits**: `Collection`<`string`, [`Limit`](../wiki/Limit)\>

#### Defined in

[src/connections/Rest.ts:28](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L28)

## Methods

### \_getLimit

▸ `Private` **_getLimit**(`route`): [`Limit`](../wiki/Limit)

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |

#### Returns

[`Limit`](../wiki/Limit)

#### Defined in

[src/connections/Rest.ts:105](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L105)

___

### \_queue

▸ `Private` **_queue**(`route`, `method`, `data?`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |
| `method` | [`RestRequestType`](../wiki/RestRequestType) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/connections/Rest.ts:61](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L61)

___

### \_sanitizeRoute

▸ `Private` **_sanitizeRoute**(`route`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |

#### Returns

`string`

#### Defined in

[src/connections/Rest.ts:109](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L109)

___

### delete

▸ **delete**(`route`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/connections/Rest.ts:57](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L57)

___

### get

▸ **get**(`route`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/connections/Rest.ts:45](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L45)

___

### post

▸ **post**(`route`, `data`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |
| `data` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/connections/Rest.ts:53](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L53)

___

### put

▸ **put**(`route`, `data`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |
| `data` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/connections/Rest.ts:49](https://github.com/S222em/hue.ts/blob/326aedd/src/connections/Rest.ts#L49)
