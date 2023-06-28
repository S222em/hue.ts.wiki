# Class: DevicePowerManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`DevicePower`](../wiki/ResourceType#devicepower)\>

  ↳ **`DevicePowerManager`**

## Table of contents

### Constructors

- [constructor](../wiki/DevicePowerManager#constructor)

### Properties

- [cache](../wiki/DevicePowerManager#cache)
- [holds](../wiki/DevicePowerManager#holds)
- [hue](../wiki/DevicePowerManager#hue)
- [type](../wiki/DevicePowerManager#type)

### Methods

- [\_add](../wiki/DevicePowerManager#_add)
- [\_delete](../wiki/DevicePowerManager#_delete)
- [\_get](../wiki/DevicePowerManager#_get)
- [\_post](../wiki/DevicePowerManager#_post)
- [\_put](../wiki/DevicePowerManager#_put)

## Constructors

### constructor

• **new DevicePowerManager**(`hue`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |

#### Inherited from

[Manager](../wiki/Manager).[constructor](../wiki/Manager#constructor)

#### Defined in

[src/managers/Manager.ts:21](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L21)

## Properties

### cache

• `Readonly` **cache**: `Collection`<`string`, [`DevicePower`](../wiki/DevicePower)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`DevicePower`](../wiki/DevicePower) = `DevicePower`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/DevicePowerManager.ts:7](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/DevicePowerManager.ts#L7)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.DevicePower`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/DevicePowerManager.ts:6](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/DevicePowerManager.ts#L6)

## Methods

### \_add

▸ **_add**(`data`): [`DevicePower`](../wiki/DevicePower)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`DevicePower`](../wiki/DevicePower)

#### Inherited from

[Manager](../wiki/Manager).[_add](../wiki/Manager#_add)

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

#### Inherited from

[Manager](../wiki/Manager).[_delete](../wiki/Manager#_delete)

#### Defined in

[src/managers/Manager.ts:45](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L45)

___

### \_get

▸ **_get**(`id`): `Promise`<`DevicePowerGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`DevicePowerGet`\>

#### Inherited from

[Manager](../wiki/Manager).[_get](../wiki/Manager#_get)

#### Defined in

[src/managers/Manager.ts:33](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L33)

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

[src/managers/Manager.ts:41](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L41)

___

### \_put

▸ **_put**(`id`, `data`): `Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `data` | `never` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_put](../wiki/Manager#_put)

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L37)
