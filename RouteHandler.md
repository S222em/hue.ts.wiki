# Class: RouteHandler

## Table of contents

### Constructors

- [constructor](../wiki/RouteHandler#constructor)

### Properties

- [asyncQueue](../wiki/RouteHandler#asyncqueue)
- [intervalUntil](../wiki/RouteHandler#intervaluntil)
- [left](../wiki/RouteHandler#left)
- [manager](../wiki/RouteHandler#manager)
- [route](../wiki/RouteHandler#route)

### Methods

- [hasRateLimit](../wiki/RouteHandler#hasratelimit)
- [queueRequest](../wiki/RouteHandler#queuerequest)
- [rateLimitEndsIn](../wiki/RouteHandler#ratelimitendsin)
- [resetRateLimit](../wiki/RouteHandler#resetratelimit)

## Constructors

### constructor

• **new RouteHandler**(`manager`, `route`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `manager` | [`RequestManager`](../wiki/RequestManager) |
| `route` | [`Route`](../wiki/Route) |

#### Defined in

[src/bridge/rest/RouteHandler.ts:16](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L16)

## Properties

### asyncQueue

• **asyncQueue**: `AsyncQueue`

#### Defined in

[src/bridge/rest/RouteHandler.ts:12](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L12)

___

### intervalUntil

• **intervalUntil**: `Date`

#### Defined in

[src/bridge/rest/RouteHandler.ts:14](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L14)

___

### left

• **left**: `number`

#### Defined in

[src/bridge/rest/RouteHandler.ts:13](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L13)

___

### manager

• **manager**: [`RequestManager`](../wiki/RequestManager)

#### Defined in

[src/bridge/rest/RouteHandler.ts:10](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L10)

___

### route

• **route**: [`Route`](../wiki/Route)

#### Defined in

[src/bridge/rest/RouteHandler.ts:11](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L11)

## Methods

### hasRateLimit

▸ **hasRateLimit**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/bridge/rest/RouteHandler.ts:54](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L54)

___

### queueRequest

▸ **queueRequest**(`route`, `options?`): `Promise`<`Record`<`string`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | [`Route`](../wiki/Route) |
| `options?` | { `dispatcher?`: `Dispatcher`  } & `Omit`<`RequestOptions`, ``"origin"`` \| ``"path"`` \| ``"method"``\> & `Partial`<`Pick`<`RequestOptions`, ``"method"``\>\> |

#### Returns

`Promise`<`Record`<`string`, `any`\>\>

#### Defined in

[src/bridge/rest/RouteHandler.ts:22](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L22)

___

### rateLimitEndsIn

▸ **rateLimitEndsIn**(): `number`

#### Returns

`number`

#### Defined in

[src/bridge/rest/RouteHandler.ts:59](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L59)

___

### resetRateLimit

▸ **resetRateLimit**(): `void`

#### Returns

`void`

#### Defined in

[src/bridge/rest/RouteHandler.ts:63](https://github.com/S222em/hue.ts/blob/f535975/src/bridge/rest/RouteHandler.ts#L63)
