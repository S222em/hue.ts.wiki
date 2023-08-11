# Class: GroupedLightManager

## Hierarchy

- [`Manager`](../wiki/Manager)<[`GroupedLight`](../wiki/ResourceType#groupedlight)\>

  ↳ **`GroupedLightManager`**

## Table of contents

### Constructors

- [constructor](../wiki/GroupedLightManager#constructor)

### Properties

- [cache](../wiki/GroupedLightManager#cache)
- [holds](../wiki/GroupedLightManager#holds)
- [hue](../wiki/GroupedLightManager#hue)
- [type](../wiki/GroupedLightManager#type)

### Methods

- [\_add](../wiki/GroupedLightManager#_add)
- [\_delete](../wiki/GroupedLightManager#_delete)
- [\_get](../wiki/GroupedLightManager#_get)
- [\_post](../wiki/GroupedLightManager#_post)
- [\_put](../wiki/GroupedLightManager#_put)
- [edit](../wiki/GroupedLightManager#edit)

## Constructors

### constructor

• **new GroupedLightManager**(`hue`)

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

• `Readonly` **cache**: `Collection`<`string`, [`GroupedLight`](../wiki/GroupedLight)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L17)

___

### holds

• **holds**: typeof [`GroupedLight`](../wiki/GroupedLight) = `GroupedLight`

#### Overrides

[Manager](../wiki/Manager).[holds](../wiki/Manager#holds)

#### Defined in

[src/managers/GroupedLightManager.ts:8](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/GroupedLightManager.ts#L8)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Manager](../wiki/Manager).[hue](../wiki/Manager#hue)

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L16)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.GroupedLight`

#### Overrides

[Manager](../wiki/Manager).[type](../wiki/Manager#type)

#### Defined in

[src/managers/GroupedLightManager.ts:7](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/GroupedLightManager.ts#L7)

## Methods

### \_add

▸ **_add**(`data`): [`GroupedLight`](../wiki/GroupedLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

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

▸ **_get**(`id`): `Promise`<`GroupedLightGet`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`Promise`<`GroupedLightGet`\>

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
| `data` | `GroupedLightPut` |

#### Returns

`Promise`<[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>[]\>

#### Inherited from

[Manager](../wiki/Manager).[_put](../wiki/Manager#_put)

#### Defined in

[src/managers/Manager.ts:37](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/Manager.ts#L37)

___

### edit

▸ **edit**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | [`GroupedLightEditOptions`](../wiki/GroupedLightEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/managers/GroupedLightManager.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/managers/GroupedLightManager.ts#L10)
