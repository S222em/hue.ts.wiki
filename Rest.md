# Class: Rest

## Table of contents

### Constructors

- [constructor](../wiki/Rest#constructor)

### Properties

- [dispatcher](../wiki/Rest#dispatcher)
- [hue](../wiki/Rest#hue)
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

• **new Rest**(`hue`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |

#### Defined in

[src/connections/Rest.ts:30](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L30)

## Properties

### dispatcher

• `Readonly` **dispatcher**: `Agent`

#### Defined in

[src/connections/Rest.ts:27](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L27)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Defined in

[src/connections/Rest.ts:26](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L26)

___

### limits

• `Readonly` **limits**: `Collection`<`string`, [`Limit`](../wiki/Limit)\>

#### Defined in

[src/connections/Rest.ts:28](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L28)

## Methods

### \_getLimit

▸ **_getLimit**(`route`): [`Limit`](../wiki/Limit)

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |

#### Returns

[`Limit`](../wiki/Limit)

#### Defined in

[src/connections/Rest.ts:104](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L104)

___

### \_queue

▸ **_queue**(`route`, `method`, `data?`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |
| `method` | [`RestRequestType`](../wiki/RestRequestType) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/connections/Rest.ts:59](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L59)

___

### \_sanitizeRoute

▸ **_sanitizeRoute**(`route`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | `string` |

#### Returns

`string`

#### Defined in

[src/connections/Rest.ts:108](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L108)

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

[src/connections/Rest.ts:55](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L55)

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

[src/connections/Rest.ts:43](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L43)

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

[src/connections/Rest.ts:51](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L51)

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

[src/connections/Rest.ts:47](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Rest.ts#L47)
