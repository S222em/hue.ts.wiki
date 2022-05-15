# Class: Route

## Table of contents

### Constructors

- [constructor](../wiki/Route#constructor-1)

### Properties

- [\_id](../wiki/Route#_id-1)
- [base](../wiki/Route#base-1)
- [ratelimit](../wiki/Route#ratelimit-1)

### Methods

- [global](../wiki/Route#global-1)
- [id](../wiki/Route#id-1)
- [join](../wiki/Route#join-1)
- [route](../wiki/Route#route-1)
- [setRatelimitOptions](../wiki/Route#setratelimitoptions-1)

## Constructors

### constructor

• **new Route**(`base`, `ratelimit?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `base` | \`/${string}\` |
| `ratelimit?` | [`RouteRateLimitOptions`](../wiki/RouteRateLimitOptions) |

#### Defined in

[src/bridge/rest/Route.ts:21](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L21)

## Properties

### \_id

• `Private` `Optional` **\_id**: `string`

#### Defined in

[src/bridge/rest/Route.ts:19](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L19)

___

### base

• **base**: \`/${string}\`

#### Defined in

[src/bridge/rest/Route.ts:17](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L17)

___

### ratelimit

• **ratelimit**: [`RouteRateLimitOptions`](../wiki/RouteRateLimitOptions)

#### Defined in

[src/bridge/rest/Route.ts:18](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L18)

## Methods

### global

▸ **global**(): [`Route`](../wiki/Route)

#### Returns

[`Route`](../wiki/Route)

#### Defined in

[src/bridge/rest/Route.ts:41](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L41)

___

### id

▸ **id**(`id`): [`Route`](../wiki/Route)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

[`Route`](../wiki/Route)

#### Defined in

[src/bridge/rest/Route.ts:45](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L45)

___

### join

▸ **join**(`route`): [`Route`](../wiki/Route)

#### Parameters

| Name | Type |
| :------ | :------ |
| `route` | \`/${string}\` |

#### Returns

[`Route`](../wiki/Route)

#### Defined in

[src/bridge/rest/Route.ts:26](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L26)

___

### route

▸ **route**(): `string`

#### Returns

`string`

#### Defined in

[src/bridge/rest/Route.ts:36](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L36)

___

### setRatelimitOptions

▸ **setRatelimitOptions**(`ratelimit`): [`Route`](../wiki/Route)

#### Parameters

| Name | Type |
| :------ | :------ |
| `ratelimit` | [`RouteRateLimitOptions`](../wiki/RouteRateLimitOptions) |

#### Returns

[`Route`](../wiki/Route)

#### Defined in

[src/bridge/rest/Route.ts:30](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/rest/Route.ts#L30)
