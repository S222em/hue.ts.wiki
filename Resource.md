# Class: Resource<T\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

## Hierarchy

- **`Resource`**

  ↳ [`DevicePower`](../wiki/DevicePower)

  ↳ [`GroupedLight`](../wiki/GroupedLight)

  ↳ [`NamedResource`](../wiki/NamedResource)

  ↳ [`Motion`](../wiki/Motion)

## Table of contents

### Constructors

- [constructor](../wiki/Resource#constructor)

### Properties

- [data](../wiki/Resource#data)
- [hue](../wiki/Resource#hue)
- [manager](../wiki/Resource#manager)
- [type](../wiki/Resource#type)

### Accessors

- [id](../wiki/Resource#id)
- [identifier](../wiki/Resource#identifier)

### Methods

- [\_clone](../wiki/Resource#_clone)
- [\_patch](../wiki/Resource#_patch)
- [\_update](../wiki/Resource#_update)
- [isType](../wiki/Resource#istype)

## Constructors

### constructor

• **new Resource**<`T`\>(`hue`, `data`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |
| `data` | [`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\> |

#### Defined in

[src/structures/Resource.ts:64](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L64)

## Properties

### data

• **data**: [`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\>

#### Defined in

[src/structures/Resource.ts:54](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L54)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Defined in

[src/structures/Resource.ts:51](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L51)

___

### manager

• `Readonly` `Abstract` **manager**: [`Manager`](../wiki/Manager)<`T`\>

#### Defined in

[src/structures/Resource.ts:53](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L53)

___

### type

• `Readonly` `Abstract` **type**: [`ResourceType`](../wiki/ResourceType)

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L52)

## Accessors

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L56)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L60)

## Methods

### \_clone

▸ **_clone**(): [`Resource`](../wiki/Resource)<`T`\>

#### Returns

[`Resource`](../wiki/Resource)<`T`\>

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L77)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\>\> |

#### Returns

`void`

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`Resource`](../wiki/Resource)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\>\> |

#### Returns

[`Resource`](../wiki/Resource)<`T`\>

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L81)

___

### isType

▸ **isType**<`T`\>(`type`): this is NarrowResource<T\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |

#### Returns

this is NarrowResource<T\>

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L69)
