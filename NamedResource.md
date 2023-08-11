# Class: NamedResource<T\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

## Hierarchy

- [`Resource`](../wiki/Resource)<`T`\>

  ↳ **`NamedResource`**

  ↳↳ [`Scene`](../wiki/Scene)

  ↳↳ [`Zone`](../wiki/Zone)

## Table of contents

### Constructors

- [constructor](../wiki/NamedResource#constructor)

### Properties

- [data](../wiki/NamedResource#data)
- [hue](../wiki/NamedResource#hue)
- [manager](../wiki/NamedResource#manager)
- [type](../wiki/NamedResource#type)

### Accessors

- [archeType](../wiki/NamedResource#archetype)
- [id](../wiki/NamedResource#id)
- [identifier](../wiki/NamedResource#identifier)
- [name](../wiki/NamedResource#name)

### Methods

- [\_clone](../wiki/NamedResource#_clone)
- [\_patch](../wiki/NamedResource#_patch)
- [\_update](../wiki/NamedResource#_update)
- [edit](../wiki/NamedResource#edit)
- [isType](../wiki/NamedResource#istype)
- [setArcheType](../wiki/NamedResource#setarchetype)
- [setName](../wiki/NamedResource#setname)

## Constructors

### constructor

• **new NamedResource**<`T`\>(`bridge`, `data`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Hue`](../wiki/Hue) |
| `data` | [`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\> & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  } |

#### Overrides

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor)

#### Defined in

[src/structures/NamedResource.ts:15](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L15)

## Properties

### data

• **data**: [`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\> & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  }

#### Overrides

[Resource](../wiki/Resource).[data](../wiki/Resource#data)

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L13)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Resource](../wiki/Resource).[hue](../wiki/Resource#hue)

#### Defined in

[src/structures/Resource.ts:51](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L51)

___

### manager

• `Readonly` `Abstract` **manager**: [`Manager`](../wiki/Manager)<`T`\>

#### Inherited from

[Resource](../wiki/Resource).[manager](../wiki/Resource#manager)

#### Defined in

[src/structures/Resource.ts:53](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L53)

___

### type

• `Readonly` `Abstract` **type**: [`ResourceType`](../wiki/ResourceType)

#### Inherited from

[Resource](../wiki/Resource).[type](../wiki/Resource#type)

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L52)

## Accessors

### archeType

• `get` **archeType**(): [`ArcheType`](../wiki/ArcheType)

#### Returns

[`ArcheType`](../wiki/ArcheType)

#### Defined in

[src/structures/NamedResource.ts:24](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L24)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

Resource.id

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L56)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Inherited from

Resource.identifier

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L60)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/NamedResource.ts:20](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L20)

## Methods

### \_clone

▸ **_clone**(): [`NamedResource`](../wiki/NamedResource)<`T`\>

#### Returns

[`NamedResource`](../wiki/NamedResource)<`T`\>

#### Inherited from

[Resource](../wiki/Resource).[_clone](../wiki/Resource#_clone)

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

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`NamedResource`](../wiki/NamedResource)<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ResourceTypeGet`](../wiki/Exports#resourcetypeget)<`T`\>\> |

#### Returns

[`NamedResource`](../wiki/NamedResource)<`T`\>

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update)

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L81)

___

### edit

▸ `Abstract` **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.archeType?` | [`ArcheType`](../wiki/ArcheType) |
| `options.name?` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/NamedResource.ts:36](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L36)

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

#### Inherited from

[Resource](../wiki/Resource).[isType](../wiki/Resource#istype)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L69)

___

### setArcheType

▸ **setArcheType**(`archeType`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `archeType` | [`ArcheType`](../wiki/ArcheType) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/NamedResource.ts:32](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L32)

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

[src/structures/NamedResource.ts:28](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L28)
