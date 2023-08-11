# Class: SceneManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`Scene`](../wiki/ResourceType#scene)\>

  ↳ **`SceneManager`**

## Table of contents

### Constructors

- [constructor](../wiki/SceneManager#constructor)

### Properties

- [cache](../wiki/SceneManager#cache)
- [holds](../wiki/SceneManager#holds)
- [hue](../wiki/SceneManager#hue)
- [type](../wiki/SceneManager#type)

### Methods

- [\_add](../wiki/SceneManager#_add)
- [\_delete](../wiki/SceneManager#_delete)
- [\_get](../wiki/SceneManager#_get)
- [\_post](../wiki/SceneManager#_post)
- [\_put](../wiki/SceneManager#_put)
- [create](../wiki/SceneManager#create)
- [delete](../wiki/SceneManager#delete)
- [edit](../wiki/SceneManager#edit)

## Constructors

### constructor

• **new SceneManager**(`hue`)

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

• `Readonly` **cache**: `Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`Scene`](../wiki/Scene) = `Scene`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/SceneManager.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/SceneManager.ts#L10)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Scene`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/SceneManager.ts:9](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/SceneManager.ts#L9)

## Methods

### \_add

▸ **_add**(`data`): [`Scene`](../wiki/Scene)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Scene`](../wiki/Scene)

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

▸ **_get**(`id`): `Promise`<`SceneGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`SceneGet`\>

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
| `data` | `ScenePost` |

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
| `data` | `ScenePut` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_put](../wiki/Manager#_put)

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L37)

___

### create

▸ **create**(`groupId`, `options`): `Promise`<`undefined` \| `string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `groupId` | `string` |
| `options` | [`SceneCreateOptions`](../wiki/Exports#scenecreateoptions) |

#### Returns

`Promise`<`undefined` \| `string`\>

#### Defined in

[src/managers/SceneManager.ts:12](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/SceneManager.ts#L12)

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

[src/managers/SceneManager.ts:33](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/SceneManager.ts#L33)

___

### edit

▸ **edit**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | [`SceneEditOptions`](../wiki/SceneEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/SceneManager.ts:24](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/SceneManager.ts#L24)
