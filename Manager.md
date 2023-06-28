# Class: Manager<T\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

## Hierarchy

- **`Manager`**

  ↳ [`LightManager`](../wiki/LightManager)

  ↳ [`DeviceManager`](../wiki/DeviceManager)

  ↳ [`RoomManager`](../wiki/RoomManager)

  ↳ [`ZoneManager`](../wiki/ZoneManager)

  ↳ [`GroupedLightManager`](../wiki/GroupedLightManager)

  ↳ [`DevicePowerManager`](../wiki/DevicePowerManager)

  ↳ [`MotionManager`](../wiki/MotionManager)

  ↳ [`SceneManager`](../wiki/SceneManager)

## Table of contents

### Constructors

- [constructor](../wiki/Manager#constructor)

### Properties

- [cache](../wiki/Manager#cache)
- [holds](../wiki/Manager#holds)
- [hue](../wiki/Manager#hue)
- [type](../wiki/Manager#type)

### Methods

- [\_add](../wiki/Manager#_add)
- [\_delete](../wiki/Manager#_delete)
- [\_get](../wiki/Manager#_get)
- [\_post](../wiki/Manager#_post)
- [\_put](../wiki/Manager#_put)

## Constructors

### constructor

• **new Manager**<`T`\>(`hue`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |

#### Defined in

[src/managers/Manager.ts:21](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L21)

## Properties

### cache

• `Readonly` **cache**: `Collection`<`string`, [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>\>

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L17)

___

### holds

• `Abstract` **holds**: [`ResourceConstructorSignature`](../wiki/Exports#resourceconstructorsignature)<`T`\>

#### Defined in

[src/managers/Manager.ts:19](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L19)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L16)

___

### type

• `Abstract` **type**: [`ResourceType`](../wiki/ResourceType)

#### Defined in

[src/managers/Manager.ts:18](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L18)

## Methods

### \_add

▸ **_add**(`data`): [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Defined in

[src/managers/Manager.ts:25](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L25)

___

### \_delete

▸ **_delete**(`id`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Defined in

[src/managers/Manager.ts:45](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L45)

___

### \_get

▸ **_get**(`id`): `Promise`<[`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<[`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\>\>

#### Defined in

[src/managers/Manager.ts:33](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L33)

___

### \_post

▸ **_post**(`data`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ResourceTypePost`](../wiki/Exports#resourcetypepost)<`T`\> |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Defined in

[src/managers/Manager.ts:41](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L41)

___

### \_put

▸ **_put**(`id`, `data`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `data` | [`ResourceTypePut`](../wiki/Exports#resourcetypeput)<`T`\> |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L37)
