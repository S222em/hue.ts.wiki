# Class: DeviceManager

Manager for Hue devices

## Hierarchy

- [`ResourceManager`](../wiki/ResourceManager)<[`Device`](../wiki/Device), `ApiDevice`\>

  ↳ **`DeviceManager`**

## Table of contents

### Constructors

- [constructor](../wiki/DeviceManager#constructor-1)

### Properties

- [bridge](../wiki/DeviceManager#bridge-1)
- [cache](../wiki/DeviceManager#cache-1)
- [makeCache](../wiki/DeviceManager#makecache-1)
- [resolveId](../wiki/DeviceManager#resolveid-1)
- [route](../wiki/DeviceManager#route-1)

### Methods

- [\_add](../wiki/DeviceManager#_add-1)
- [fetch](../wiki/DeviceManager#fetch-1)
- [resolve](../wiki/DeviceManager#resolve-1)

## Constructors

### constructor

• **new DeviceManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Overrides

[ResourceManager](../wiki/ResourceManager).[constructor](../wiki/ResourceManager#constructor-1)

#### Defined in

[src/managers/DeviceManager.ts:11](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/DeviceManager.ts#L11)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this manager belongs to

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[bridge](../wiki/ResourceManager#bridge-1)

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/ResourceManager.ts#L17)

___

### cache

• **cache**: `Collection`<`string`, [`Device`](../wiki/Device)\>

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[cache](../wiki/ResourceManager#cache-1)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/Manager.ts#L12)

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

[ResourceManager](../wiki/ResourceManager).[makeCache](../wiki/ResourceManager#makecache-1)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/Manager.ts#L13)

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

[ResourceManager](../wiki/ResourceManager).[resolveId](../wiki/ResourceManager#resolveid-1)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/Manager.ts#L14)

___

### route

• `Protected` **route**: [`Route`](../wiki/Route)

#### Inherited from

[ResourceManager](../wiki/ResourceManager).[route](../wiki/ResourceManager#route-1)

#### Defined in

[src/managers/ResourceManager.ts:19](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/ResourceManager.ts#L19)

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

[ResourceManager](../wiki/ResourceManager).[_add](../wiki/ResourceManager#_add-1)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/Manager.ts#L28)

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

[src/managers/ResourceManager.ts:32](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/ResourceManager.ts#L32)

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

[ResourceManager](../wiki/ResourceManager).[resolve](../wiki/ResourceManager#resolve-1)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/e65317a/src/managers/Manager.ts#L42)
