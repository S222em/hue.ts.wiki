# Class: GroupedLightManager

Manager for all Hue grouped lights

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`GroupedLight`](../wiki/GroupedLight), [`ApiGroupedLight`](../wiki/ApiGroupedLight)\>

  ↳ **`GroupedLightManager`**

## Table of contents

### Constructors

- [constructor](../wiki/GroupedLightManager#constructor)

### Properties

- [bridge](../wiki/GroupedLightManager#bridge)
- [cache](../wiki/GroupedLightManager#cache)
- [makeCache](../wiki/GroupedLightManager#makecache)
- [resolveId](../wiki/GroupedLightManager#resolveid)
- [route](../wiki/GroupedLightManager#route)

### Methods

- [\_add](../wiki/GroupedLightManager#_add)
- [fetch](../wiki/GroupedLightManager#fetch)
- [resolve](../wiki/GroupedLightManager#resolve)

## Constructors

### constructor

• **new GroupedLightManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor)

#### Defined in

[src/managers/GroupedLightManager.ts:11](https://github.com/S222em/hue.ts/blob/f535975/src/managers/GroupedLightManager.ts#L11)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/f535975/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`GroupedLight`](../wiki/GroupedLight)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/f535975/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`GroupedLight`](../wiki/GroupedLight), [`ApiGroupedLight`](../wiki/ApiGroupedLight)\>, `data`: [`ApiGroupedLight`](../wiki/ApiGroupedLight)) => [`GroupedLight`](../wiki/GroupedLight)

#### Type declaration

▸ (`this`, `data`): [`GroupedLight`](../wiki/GroupedLight)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`GroupedLight`](../wiki/GroupedLight), [`ApiGroupedLight`](../wiki/ApiGroupedLight)\> |
| `data` | [`ApiGroupedLight`](../wiki/ApiGroupedLight) |

##### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/f535975/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`GroupedLight`](../wiki/GroupedLight), [`ApiGroupedLight`](../wiki/ApiGroupedLight)\>, `data`: [`ApiGroupedLight`](../wiki/ApiGroupedLight)) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`GroupedLight`](../wiki/GroupedLight), [`ApiGroupedLight`](../wiki/ApiGroupedLight)\> |
| `data` | [`ApiGroupedLight`](../wiki/ApiGroupedLight) |

##### Returns

`string`

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/f535975/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/f535975/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): [`GroupedLight`](../wiki/GroupedLight)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiGroupedLight`](../wiki/ApiGroupedLight) |

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/f535975/src/managers/Manager.ts#L28)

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

[ResourceManager](../wiki/ResourceManager).[fetch](../wiki/ResourceManager#fetch)

#### Defined in

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/f535975/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): [`GroupedLight`](../wiki/GroupedLight)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`GroupedLight`](../wiki/GroupedLight) |

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/f535975/src/managers/Manager.ts#L42)
