# Class: RoomManager

Manager for all Hue rooms

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`Room`](../wiki/Room), [`ApiRoom`](../wiki/ApiRoom)\>

  ↳ **`RoomManager`**

## Table of contents

### Constructors

- [constructor](../wiki/RoomManager#constructor)

### Properties

- [bridge](../wiki/RoomManager#bridge)
- [cache](../wiki/RoomManager#cache)
- [makeCache](../wiki/RoomManager#makecache)
- [resolveId](../wiki/RoomManager#resolveid)
- [route](../wiki/RoomManager#route)

### Methods

- [\_add](../wiki/RoomManager#_add)
- [fetch](../wiki/RoomManager#fetch)
- [resolve](../wiki/RoomManager#resolve)

## Constructors

### constructor

• **new RoomManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor)

#### Defined in

[src/managers/RoomManager.ts:11](https://github.com/S222em/hue.ts/blob/b345426/src/managers/RoomManager.ts#L11)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/b345426/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`Room`](../wiki/Room)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/b345426/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`Room`](../wiki/Room), [`ApiRoom`](../wiki/ApiRoom)\>, `data`: [`ApiRoom`](../wiki/ApiRoom)) => [`Room`](../wiki/Room)

#### Type declaration

▸ (`this`, `data`): [`Room`](../wiki/Room)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Room`](../wiki/Room), [`ApiRoom`](../wiki/ApiRoom)\> |
| `data` | [`ApiRoom`](../wiki/ApiRoom) |

##### Returns

[`Room`](../wiki/Room)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/b345426/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`Room`](../wiki/Room), [`ApiRoom`](../wiki/ApiRoom)\>, `data`: [`ApiRoom`](../wiki/ApiRoom)) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Room`](../wiki/Room), [`ApiRoom`](../wiki/ApiRoom)\> |
| `data` | [`ApiRoom`](../wiki/ApiRoom) |

##### Returns

`string`

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/b345426/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/b345426/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): [`Room`](../wiki/Room)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiRoom`](../wiki/ApiRoom) |

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/b345426/src/managers/Manager.ts#L28)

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

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/b345426/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): [`Room`](../wiki/Room)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Room`](../wiki/Room) |

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/b345426/src/managers/Manager.ts#L42)
