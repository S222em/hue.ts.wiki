# Class: Resource<T\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

## Hierarchy

- **`Resource`**

  ↳ [`GroupedLight`](../wiki/GroupedLight)

  ↳ [`NamedResource`](../wiki/NamedResource)

## Table of contents

### Constructors

- [constructor](../wiki/Resource#constructor)

### Properties

- [bridge](../wiki/Resource#bridge)
- [data](../wiki/Resource#data)
- [type](../wiki/Resource#type)

### Accessors

- [id](../wiki/Resource#id)
- [identifier](../wiki/Resource#identifier)

### Methods

- [\_clone](../wiki/Resource#_clone)
- [\_patch](../wiki/Resource#_patch)
- [\_put](../wiki/Resource#_put)
- [\_update](../wiki/Resource#_update)
- [edit](../wiki/Resource#edit)
- [isType](../wiki/Resource#istype)

## Constructors

### constructor

• **new Resource**<`T`\>(`bridge`, `data`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\> |

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L60)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L48)

___

### data

• **data**: [`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\>

#### Defined in

[src/structures/Resource.ts:50](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L50)

___

### type

• `Readonly` `Abstract` **type**: [`ApiResourceType`](../wiki/ApiResourceType)

#### Defined in

[src/structures/Resource.ts:49](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L49)

## Accessors

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L56)

## Methods

### \_clone

▸ **_clone**(): [`Resource`](../wiki/Resource)<`T`\>

#### Returns

[`Resource`](../wiki/Resource)<`T`\>

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\>\> |

#### Returns

`void`

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiResourceTypePut`](../wiki/Exports#apiresourcetypeput)<`T`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`Resource`](../wiki/Resource)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\>\> |

#### Returns

[`Resource`](../wiki/Resource)<`T`\>

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L77)

___

### edit

▸ `Abstract` **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Record`<`string`, `any`\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Resource.ts:87](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L87)

___

### isType

▸ **isType**<`T`\>(`type`): this is NarrowResource<T\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |

#### Returns

this is NarrowResource<T\>

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/b1c3250/src/structures/Resource.ts#L65)
