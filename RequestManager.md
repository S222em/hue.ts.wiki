# Class: RequestManager

## Table of contents

### Constructors

- [constructor](../wiki/RequestManager#constructor-1)

### Properties

- [bridge](../wiki/RequestManager#bridge-1)
- [dispatcher](../wiki/RequestManager#dispatcher-1)
- [handlers](../wiki/RequestManager#handlers-1)

### Methods

- [debug](../wiki/RequestManager#debug-1)
- [queueRequest](../wiki/RequestManager#queuerequest-1)

## Constructors

### constructor

• **new RequestManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Defined in

[src/bridge/rest/RequestManager.ts:13](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/bridge/rest/RequestManager.ts#L13)

## Properties

### bridge

• **bridge**: [`Bridge`](../wiki/Bridge)

#### Defined in

[src/bridge/rest/RequestManager.ts:9](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/bridge/rest/RequestManager.ts#L9)

___

### dispatcher

• **dispatcher**: `Agent`

#### Defined in

[src/bridge/rest/RequestManager.ts:11](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/bridge/rest/RequestManager.ts#L11)

___

### handlers

• **handlers**: `Collection`<`string`, [`RouteHandler`](../wiki/RouteHandler)\>

#### Defined in

[src/bridge/rest/RequestManager.ts:10](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/bridge/rest/RequestManager.ts#L10)

## Methods

### debug

▸ **debug**(`message`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`boolean`

#### Defined in

[src/bridge/rest/RequestManager.ts:27](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/bridge/rest/RequestManager.ts#L27)

___

### queueRequest

▸ **queueRequest**(`method`, `route`, `data?`): `Promise`<`Record`<`string`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | ``"GET"`` \| ``"PUT"`` \| ``"POST"`` \| ``"DELETE"`` |
| `route` | [`Route`](../wiki/Route) |
| `data?` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`Record`<`string`, `any`\>\>

#### Defined in

[src/bridge/rest/RequestManager.ts:31](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/bridge/rest/RequestManager.ts#L31)
