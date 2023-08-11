# Class: ZoneManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`Zone`](../wiki/ResourceType#zone)\>

  ↳ **`ZoneManager`**

## Table of contents

### Constructors

- [constructor](../wiki/ZoneManager#constructor)

### Properties

- [cache](../wiki/ZoneManager#cache)
- [holds](../wiki/ZoneManager#holds)
- [hue](../wiki/ZoneManager#hue)
- [type](../wiki/ZoneManager#type)

### Methods

- [\_add](../wiki/ZoneManager#_add)
- [\_delete](../wiki/ZoneManager#_delete)
- [\_get](../wiki/ZoneManager#_get)
- [\_post](../wiki/ZoneManager#_post)
- [\_put](../wiki/ZoneManager#_put)
- [create](../wiki/ZoneManager#create)
- [delete](../wiki/ZoneManager#delete)
- [edit](../wiki/ZoneManager#edit)

## Constructors

### constructor

• **new ZoneManager**(`hue`)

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

• `Readonly` **cache**: `Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`Zone`](../wiki/Zone) = `Zone`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/ZoneManager.ts:8](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/ZoneManager.ts#L8)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Zone`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/ZoneManager.ts:7](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/ZoneManager.ts#L7)

## Methods

### \_add

▸ **_add**(`data`): [`Zone`](../wiki/Zone)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`Zone`](../wiki/Zone)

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

▸ **_get**(`id`): `Promise`<`ZoneGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`ZoneGet`\>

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
| `data` | `ZonePost` |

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
| `data` | `ZonePut` |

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
| `options` | `Required`<[`ZoneEditOptions`](../wiki/ZoneEditOptions)\> |

#### Returns

`Promise`<`undefined` \| `string`\>

#### Defined in

[src/managers/ZoneManager.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/ZoneManager.ts#L10)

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

[src/managers/ZoneManager.ts:26](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/ZoneManager.ts#L26)

___

### edit

▸ **edit**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | [`ZoneEditOptions`](../wiki/ZoneEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/ZoneManager.ts:19](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/ZoneManager.ts#L19)
