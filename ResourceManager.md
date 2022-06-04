# Class: ResourceManager<R, D\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends [`Resource`](../wiki/Resource)<`any`\> |
| `D` | extends `ApiResource` |

## Hierarchy

- [`Manager`](../wiki/Manager)<`R`, `D`\>

  ↳ **`ResourceManager`**

  ↳↳ [`LightManager`](../wiki/LightManager)

  ↳↳ [`GroupedLightManager`](../wiki/GroupedLightManager)

  ↳↳ [`RoomManager`](../wiki/RoomManager)

  ↳↳ [`ZoneManager`](../wiki/ZoneManager)

  ↳↳ [`SceneManager`](../wiki/SceneManager)

  ↳↳ [`DeviceManager`](../wiki/DeviceManager)

## Table of contents

### Constructors

- [constructor](../wiki/ResourceManager#constructor)

### Properties

- [bridge](../wiki/ResourceManager#bridge)
- [cache](../wiki/ResourceManager#cache)
- [makeCache](../wiki/ResourceManager#makecache)
- [resolveId](../wiki/ResourceManager#resolveid)
- [route](../wiki/ResourceManager#route)

### Methods

- [\_add](../wiki/ResourceManager#_add)
- [fetch](../wiki/ResourceManager#fetch)
- [resolve](../wiki/ResourceManager#resolve)

## Constructors

### constructor

• **new ResourceManager**<`R`, `D`\>(`bridge`, `options`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends [`Resource`](../wiki/Resource)<`any`, `R`\> |
| `D` | extends `ApiResource` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `options` | [`ResourceManagerOptions`](../wiki/ResourceManagerOptions)<`R`, `D`\> |

#### Overrides

[Manager](../wiki/Manager).[constructor](../wiki/Manager#constructor)

#### Defined in

[src/managers/ResourceManager.ts:21](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/ResourceManager.ts#L21)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, `R`\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<`R`, `D`\>, `data`: `D`) => `R`

#### Type declaration

▸ (`this`, `data`): `R`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<`R`, `D`\> |
| `data` | `D` |

##### Returns

`R`

#### Inherited from

[Manager](../wiki/Manager).[makeCache](../wiki/Manager#makecache)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<`R`, `D`\>, `data`: `D`) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<`R`, `D`\> |
| `data` | `D` |

##### Returns

`string`

#### Inherited from

[Manager](../wiki/Manager).[resolveId](../wiki/Manager#resolveid)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): `R`

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `D` |

#### Returns

`R`

#### Inherited from

[Manager](../wiki/Manager).[_add](../wiki/Manager#_add)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/Manager.ts#L28)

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

#### Defined in

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): `R`

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| `R` |

#### Returns

`R`

#### Inherited from

[Manager](../wiki/Manager).[resolve](../wiki/Manager#resolve)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/0bd39f8/src/managers/Manager.ts#L42)
