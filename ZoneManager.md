# Class: ZoneManager

Manager for all Hue zones

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`Zone`](../wiki/Zone), [`ApiZone`](../wiki/ApiZone)\>

  ↳ **`ZoneManager`**

## Table of contents

### Constructors

- [constructor](../wiki/ZoneManager#constructor-1)

### Properties

- [bridge](../wiki/ZoneManager#bridge-1)
- [cache](../wiki/ZoneManager#cache-1)
- [makeCache](../wiki/ZoneManager#makecache-1)
- [resolveId](../wiki/ZoneManager#resolveid-1)
- [route](../wiki/ZoneManager#route-1)

### Methods

- [\_add](../wiki/ZoneManager#_add-1)
- [fetch](../wiki/ZoneManager#fetch-1)
- [resolve](../wiki/ZoneManager#resolve-1)

## Constructors

### constructor

• **new ZoneManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor-1)

#### Defined in

[src/managers/ZoneManager.ts:11](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/ZoneManager.ts#L11)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge-1)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache-1)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`Zone`](../wiki/Zone), [`ApiZone`](../wiki/ApiZone)\>, `data`: [`ApiZone`](../wiki/ApiZone)) => [`Zone`](../wiki/Zone)

#### Type declaration

▸ (`this`, `data`): [`Zone`](../wiki/Zone)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Zone`](../wiki/Zone), [`ApiZone`](../wiki/ApiZone)\> |
| `data` | [`ApiZone`](../wiki/ApiZone) |

##### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache-1)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`Zone`](../wiki/Zone), [`ApiZone`](../wiki/ApiZone)\>, `data`: [`ApiZone`](../wiki/ApiZone)) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Zone`](../wiki/Zone), [`ApiZone`](../wiki/ApiZone)\> |
| `data` | [`ApiZone`](../wiki/ApiZone) |

##### Returns

`string`

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid-1)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route-1)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): [`Zone`](../wiki/Zone)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiZone`](../wiki/ApiZone) |

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add-1)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/Manager.ts#L28)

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

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): [`Zone`](../wiki/Zone)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Zone`](../wiki/Zone) |

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve-1)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/8ec3a7a/src/managers/Manager.ts#L42)
