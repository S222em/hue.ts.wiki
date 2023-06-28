# Class: MotionManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`Motion`](../wiki/ResourceType#motion)\>

  ↳ **`MotionManager`**

## Table of contents

### Constructors

- [constructor](../wiki/MotionManager#constructor)

### Properties

- [cache](../wiki/MotionManager#cache)
- [holds](../wiki/MotionManager#holds)
- [hue](../wiki/MotionManager#hue)
- [type](../wiki/MotionManager#type)

### Methods

- [\_add](../wiki/MotionManager#_add)
- [\_delete](../wiki/MotionManager#_delete)
- [\_get](../wiki/MotionManager#_get)
- [\_post](../wiki/MotionManager#_post)
- [\_put](../wiki/MotionManager#_put)
- [edit](../wiki/MotionManager#edit)

## Constructors

### constructor

• **new MotionManager**(`hue`)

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

• `Readonly` **cache**: `Collection`<`string`, [`Motion`](../wiki/Motion)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`Motion`](../wiki/Motion) = `Motion`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/MotionManager.ts:7](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/MotionManager.ts#L7)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Motion`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/MotionManager.ts:6](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/MotionManager.ts#L6)

## Methods

### \_add

▸ **_add**(`data`): [`Motion`](../wiki/Motion)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Motion`](../wiki/Motion)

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

▸ **_get**(`id`): `Promise`<`MotionGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`MotionGet`\>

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
| `data` | `MotionPut` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_put](../wiki/Manager#_put)

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L37)

___

### edit

▸ **edit**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | [`MotionEditOptions`](../wiki/MotionEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/MotionManager.ts:9](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/MotionManager.ts#L9)
