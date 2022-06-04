# Class: REST

Manager for requests to the bridge

**`internal`**

## Table of contents

### Constructors

- [constructor](../wiki/REST#constructor)

### Properties

- [bridge](../wiki/REST#bridge)
- [manager](../wiki/REST#manager)

### Methods

- [delete](../wiki/REST#delete)
- [get](../wiki/REST#get)
- [post](../wiki/REST#post)
- [put](../wiki/REST#put)
- [request](../wiki/REST#request)

## Constructors

### constructor

• **new REST**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Defined in

[src/bridge/rest/REST.ts:14](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L14)

## Properties

### bridge

• `Private` **bridge**: [`Bridge`](../wiki/Bridge)

#### Defined in

[src/bridge/rest/REST.ts:11](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L11)

___

### manager

• **manager**: [`RequestManager`](../wiki/RequestManager)

#### Defined in

[src/bridge/rest/REST.ts:12](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L12)

## Methods

### delete

▸ **delete**(`route`, `data?`): `Promise`<[`ApiReturnDelete`](../wiki/Exports#apireturndelete)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | [`Route`](../wiki/Route) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<[`ApiReturnDelete`](../wiki/Exports#apireturndelete)<`any`\>\>

#### Defined in

[src/bridge/rest/REST.ts:31](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L31)

___

### get

▸ **get**(`route`, `data?`): `Promise`<[`ApiReturnGet`](../wiki/ApiReturnGet)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | [`Route`](../wiki/Route) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<[`ApiReturnGet`](../wiki/ApiReturnGet)<`any`\>\>

#### Defined in

[src/bridge/rest/REST.ts:19](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L19)

___

### post

▸ **post**(`route`, `data?`): `Promise`<[`ApiReturnPost`](../wiki/Exports#apireturnpost)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | [`Route`](../wiki/Route) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<[`ApiReturnPost`](../wiki/Exports#apireturnpost)<`any`\>\>

#### Defined in

[src/bridge/rest/REST.ts:27](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L27)

___

### put

▸ **put**(`route`, `data?`): `Promise`<[`ApiReturnPut`](../wiki/ApiReturnPut)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | [`Route`](../wiki/Route) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<[`ApiReturnPut`](../wiki/ApiReturnPut)<`any`\>\>

#### Defined in

[src/bridge/rest/REST.ts:23](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L23)

___

### request

▸ **request**(`method`, `route`, `data?`): `Promise`<`Record`<`string`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | ``"GET"`` \| ``"POST"`` \| ``"PUT"`` \| ``"DELETE"`` |
| `route` | [`Route`](../wiki/Route) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`Record`<`string`, `any`\>\>

#### Defined in

[src/bridge/rest/REST.ts:35](https://github.com/S222em/hue.ts/blob/5670834/src/bridge/rest/REST.ts#L35)
