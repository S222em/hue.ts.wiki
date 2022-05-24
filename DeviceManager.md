# Class: DeviceManager

Manager for Hue devices

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`Device`](../wiki/Device), `ApiDevice`\>

  ↳ **`DeviceManager`**

## Table of contents

### Constructors

- [constructor](../wiki/DeviceManager#constructor)

### Properties

- [bridge](../wiki/DeviceManager#bridge)
- [cache](../wiki/DeviceManager#cache)
- [makeCache](../wiki/DeviceManager#makecache)
- [resolveId](../wiki/DeviceManager#resolveid)
- [route](../wiki/DeviceManager#route)

### Methods

- [\_add](../wiki/DeviceManager#_add)
- [fetch](../wiki/DeviceManager#fetch)
- [resolve](../wiki/DeviceManager#resolve)

## Constructors

### constructor

• **new DeviceManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor)

#### Defined in

[src/managers/DeviceManager.ts:11](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/DeviceManager.ts#L11)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`Device`](../wiki/Device)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`Device`](../wiki/Device), `ApiDevice`\>, `data`: `ApiDevice`) => [`Device`](../wiki/Device)

#### Type declaration

▸ (`this`, `data`): [`Device`](../wiki/Device)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Device`](../wiki/Device), `ApiDevice`\> |
| `data` | `ApiDevice` |

##### Returns

[`Device`](../wiki/Device)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`Device`](../wiki/Device), `ApiDevice`\>, `data`: `ApiDevice`) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`Device`](../wiki/Device), `ApiDevice`\> |
| `data` | `ApiDevice` |

##### Returns

`string`

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/ResourceManager.ts#L19)

## Methods

### \_add

▸ **_add**(`data`): [`Device`](../wiki/Device)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `ApiDevice` |

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/Manager.ts#L28)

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

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/ResourceManager.ts#L32)

___

### resolve

▸ **resolve**(`resolvable`): [`Device`](../wiki/Device)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Device`](../wiki/Device) |

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/b383aa3/src/managers/Manager.ts#L42)
