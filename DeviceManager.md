# Class: DeviceManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`Device`](../wiki/ResourceType#device)\>

  ↳ **`DeviceManager`**

## Table of contents

### Constructors

- [constructor](../wiki/DeviceManager#constructor)

### Properties

- [cache](../wiki/DeviceManager#cache)
- [holds](../wiki/DeviceManager#holds)
- [hue](../wiki/DeviceManager#hue)
- [type](../wiki/DeviceManager#type)

### Methods

- [\_add](../wiki/DeviceManager#_add)
- [\_delete](../wiki/DeviceManager#_delete)
- [\_get](../wiki/DeviceManager#_get)
- [\_post](../wiki/DeviceManager#_post)
- [\_put](../wiki/DeviceManager#_put)
- [delete](../wiki/DeviceManager#delete)
- [edit](../wiki/DeviceManager#edit)
- [identify](../wiki/DeviceManager#identify)

## Constructors

### constructor

• **new DeviceManager**(`hue`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |

#### Inherited from

[Manager](../wiki/Manager).[constructor](../wiki/Manager#constructor)

#### Defined in

[src/managers/Manager.ts:21](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L21)

## Properties

### cache

• `Readonly` **cache**: `Collection`<`string`, [`Device`](../wiki/Device)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`Device`](../wiki/Device) = `Device`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/DeviceManager.ts:8](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/DeviceManager.ts#L8)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Device`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/DeviceManager.ts:7](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/DeviceManager.ts#L7)

## Methods

### \_add

▸ **_add**(`data`): [`Device`](../wiki/Device)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[Manager](../wiki/Manager).[_add](../wiki/Manager#_add)

#### Defined in

[src/managers/Manager.ts:25](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L25)

___

### \_delete

▸ **_delete**(`id`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_delete](../wiki/Manager#_delete)

#### Defined in

[src/managers/Manager.ts:45](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L45)

___

### \_get

▸ **_get**(`id`): `Promise`<`DeviceGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`DeviceGet`\>

#### Inherited from

[Manager](../wiki/Manager).[_get](../wiki/Manager#_get)

#### Defined in

[src/managers/Manager.ts:33](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L33)

___

### \_post

▸ **_post**(`data`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `never` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_post](../wiki/Manager#_post)

#### Defined in

[src/managers/Manager.ts:41](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L41)

___

### \_put

▸ **_put**(`id`, `data`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `data` | `DevicePut` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_put](../wiki/Manager#_put)

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L37)

___

### delete

▸ **delete**(`id`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/DeviceManager.ts:20](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/DeviceManager.ts#L20)

___

### edit

▸ **edit**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | `ArcheTypeResourceEditOptions` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/DeviceManager.ts:14](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/DeviceManager.ts#L14)

___

### identify

▸ **identify**(`id`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/DeviceManager.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/DeviceManager.ts#L10)
