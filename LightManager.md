# Class: LightManager

Manager for all Hue lights

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`Light`](../wiki/Light), [`ApiLight`](../wiki/ApiLight)\>

  ↳ **`LightManager`**

## Table of contents

### Constructors

- [constructor](../wiki/LightManager#constructor-1)

### Properties

- [bridge](../wiki/LightManager#bridge-1)
- [cache](../wiki/LightManager#cache-1)
- [makeCache](../wiki/LightManager#makecache-1)
- [resolveId](../wiki/LightManager#resolveid-1)
- [route](../wiki/LightManager#route-1)

### Methods

- [\_add](../wiki/LightManager#_add-1)
- [fetch](../wiki/LightManager#fetch-1)
- [resolve](../wiki/LightManager#resolve-1)

## Constructors

### constructor

• **new LightManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor-1)

#### Defined in

[src/managers/LightManager.ts:15](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/LightManager.ts#L15)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge-1)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`Light`](../wiki/Light)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache-1)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`Light`](../wiki/Light), [`ApiLight`](../wiki/ApiLight)\>, `data`: [`ApiLight`](../wiki/ApiLight)) => [`Light`](../wiki/Light)

#### Type declaration

▸ (`this`, `data`): [`Light`](../wiki/Light)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Light`](../wiki/Light), [`ApiLight`](../wiki/ApiLight)\> |
| `data` | [`ApiLight`](../wiki/ApiLight) |

##### Returns

[`Light`](../wiki/Light)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache-1)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`Light`](../wiki/Light), [`ApiLight`](../wiki/ApiLight)\>, `data`: [`ApiLight`](../wiki/ApiLight)) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Light`](../wiki/Light), [`ApiLight`](../wiki/ApiLight)\> |
| `data` | [`ApiLight`](../wiki/ApiLight) |

##### Returns

`string`

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid-1)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route-1)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): [`Light`](../wiki/Light)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiLight`](../wiki/ApiLight) |

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add-1)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/Manager.ts#L28)

___

### fetch

▸ **fetch**(`id?`): `Promise`<`boolean` \| `void`\>

Fetches a specific resource from the bridge

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `id?` | `string` |

#### Returns

`Promise`<`boolean` \| `void`\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[fetch](../wiki/ResourceManager#fetch-1)

#### Defined in

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): [`Light`](../wiki/Light)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Light`](../wiki/Light) |

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve-1)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/6b5cba7/src/managers/Manager.ts#L42)
