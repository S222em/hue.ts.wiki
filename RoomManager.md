# Class: RoomManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`Room`](../wiki/ResourceType#room)\>

  ↳ **`RoomManager`**

## Table of contents

### Constructors

- [constructor](../wiki/RoomManager#constructor)

### Properties

- [cache](../wiki/RoomManager#cache)
- [holds](../wiki/RoomManager#holds)
- [hue](../wiki/RoomManager#hue)
- [type](../wiki/RoomManager#type)

### Methods

- [\_add](../wiki/RoomManager#_add)
- [\_delete](../wiki/RoomManager#_delete)
- [\_get](../wiki/RoomManager#_get)
- [\_post](../wiki/RoomManager#_post)
- [\_put](../wiki/RoomManager#_put)
- [create](../wiki/RoomManager#create)
- [delete](../wiki/RoomManager#delete)
- [edit](../wiki/RoomManager#edit)

## Constructors

### constructor

• **new RoomManager**(`hue`)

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

• `Readonly` **cache**: `Collection`<`string`, [`Room`](../wiki/Room)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`Room`](../wiki/Room) = `Room`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/RoomManager.ts:8](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/RoomManager.ts#L8)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Room`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/RoomManager.ts:7](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/RoomManager.ts#L7)

## Methods

### \_add

▸ **_add**(`data`): [`Room`](../wiki/Room)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Room`](../wiki/Room)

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

▸ **_get**(`id`): `Promise`<`RoomGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`RoomGet`\>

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
| `data` | `RoomPost` |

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
| `data` | `RoomPut` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_put](../wiki/Manager#_put)

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L37)

___

### create

▸ **create**(`options`): `Promise`<`undefined` \| `string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Required`<[`RoomEditOptions`](../wiki/RoomEditOptions)\> |

#### Returns

`Promise`<`undefined` \| `string`\>

#### Defined in

[src/managers/RoomManager.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/RoomManager.ts#L10)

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

[src/managers/RoomManager.ts:26](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/RoomManager.ts#L26)

___

### edit

▸ **edit**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | [`RoomEditOptions`](../wiki/RoomEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/RoomManager.ts:19](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/RoomManager.ts#L19)
