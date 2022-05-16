# Class: SceneManager

Manager for all Hue scenes

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`Scene`](../wiki/Scene), [`ApiScene`](../wiki/ApiScene)\>

  ↳ **`SceneManager`**

## Table of contents

### Constructors

- [constructor](../wiki/SceneManager#constructor-1)

### Properties

- [bridge](../wiki/SceneManager#bridge-1)
- [cache](../wiki/SceneManager#cache-1)
- [makeCache](../wiki/SceneManager#makecache-1)
- [resolveId](../wiki/SceneManager#resolveid-1)
- [route](../wiki/SceneManager#route-1)

### Methods

- [\_add](../wiki/SceneManager#_add-1)
- [fetch](../wiki/SceneManager#fetch-1)
- [resolve](../wiki/SceneManager#resolve-1)

## Constructors

### constructor

• **new SceneManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor-1)

#### Defined in

[src/managers/SceneManager.ts:11](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/SceneManager.ts#L11)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge-1)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache-1)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`Scene`](../wiki/Scene), [`ApiScene`](../wiki/ApiScene)\>, `data`: [`ApiScene`](../wiki/ApiScene)) => [`Scene`](../wiki/Scene)

#### Type declaration

▸ (`this`, `data`): [`Scene`](../wiki/Scene)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Scene`](../wiki/Scene), [`ApiScene`](../wiki/ApiScene)\> |
| `data` | [`ApiScene`](../wiki/ApiScene) |

##### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache-1)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`Scene`](../wiki/Scene), [`ApiScene`](../wiki/ApiScene)\>, `data`: [`ApiScene`](../wiki/ApiScene)) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Scene`](../wiki/Scene), [`ApiScene`](../wiki/ApiScene)\> |
| `data` | [`ApiScene`](../wiki/ApiScene) |

##### Returns

`string`

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid-1)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route-1)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): [`Scene`](../wiki/Scene)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiScene`](../wiki/ApiScene) |

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add-1)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L28)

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

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): [`Scene`](../wiki/Scene)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Scene`](../wiki/Scene) |

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve-1)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L42)
