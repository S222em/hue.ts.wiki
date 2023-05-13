# Class: NamedResource<T\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

## Hierarchy

- [`Resource`](../wiki/Resource)<`T`\>

  ↳ **`NamedResource`**

  ↳↳ [`Device`](../wiki/Device)

  ↳↳ [`Light`](../wiki/Light)

  ↳↳ [`Room`](../wiki/Room)

  ↳↳ [`Scene`](../wiki/Scene)

  ↳↳ [`Zone`](../wiki/Zone)

## Table of contents

### Constructors

- [constructor](../wiki/NamedResource#constructor)

### Properties

- [bridge](../wiki/NamedResource#bridge)
- [data](../wiki/NamedResource#data)
- [type](../wiki/NamedResource#type)

### Accessors

- [id](../wiki/NamedResource#id)
- [identifier](../wiki/NamedResource#identifier)
- [name](../wiki/NamedResource#name)

### Methods

- [\_clone](../wiki/NamedResource#_clone)
- [\_patch](../wiki/NamedResource#_patch)
- [\_put](../wiki/NamedResource#_put)
- [\_update](../wiki/NamedResource#_update)
- [edit](../wiki/NamedResource#edit)
- [isType](../wiki/NamedResource#istype)
- [setName](../wiki/NamedResource#setname)

## Constructors

### constructor

• **new NamedResource**<`T`\>(`bridge`, `data`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\> & { `metadata`: { `name`: `string`  }  } |

#### Overrides

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[Resource](../wiki/Resource).[bridge](../wiki/Resource#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L48)

___

### data

• **data**: [`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\> & { `metadata`: { `name`: `string`  }  }

#### Overrides

[Resource](../wiki/Resource).[data](../wiki/Resource#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L6)

___

### type

• `Readonly` `Abstract` **type**: [`ApiResourceType`](../wiki/ApiResourceType)

#### Inherited from

[Resource](../wiki/Resource).[type](../wiki/Resource#type)

#### Defined in

[src/structures/Resource.ts:49](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L49)

## Accessors

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

Resource.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

Resource.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L56)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L13)

## Methods

### \_clone

▸ **_clone**(): [`NamedResource`](../wiki/NamedResource)<`T`\>

#### Returns

[`NamedResource`](../wiki/NamedResource)<`T`\>

#### Inherited from

[Resource](../wiki/Resource).[_clone](../wiki/Resource#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\>\> |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiResourceTypePut`](../wiki/Exports#apiresourcetypeput)<`T`\> |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Resource](../wiki/Resource).[_put](../wiki/Resource#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`NamedResource`](../wiki/NamedResource)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\>\> |

#### Returns

[`NamedResource`](../wiki/NamedResource)<`T`\>

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L77)

___

### edit

▸ `Abstract` **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.name?` | `string` |

#### Returns

`Promise`<`void`\>

#### Overrides

[Resource](../wiki/Resource).[edit](../wiki/Resource#edit)

#### Defined in

[src/structures/NamedResource.ts:21](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L21)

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

#### Inherited from

[Resource](../wiki/Resource).[isType](../wiki/Resource#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L65)

___

### setName

▸ **setName**(`name`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L17)
