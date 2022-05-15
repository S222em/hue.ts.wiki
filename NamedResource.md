# Class: NamedResource<R\>

Base for all named resources

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `object` & { `id?`: `string` ; `metadata?`: { `name?`: `string`  }  } |

## Hierarchy

- [`Resource`](../wiki/Resource)<`R`\>

  ↳ **`NamedResource`**

  ↳↳ [`Device`](../wiki/Device)

  ↳↳ [`Light`](../wiki/Light)

  ↳↳ [`Group`](../wiki/Group)

  ↳↳ [`Scene`](../wiki/Scene)

## Table of contents

### Constructors

- [constructor](../wiki/NamedResource#constructor-1)

### Properties

- [bridge](../wiki/NamedResource#bridge-1)
- [data](../wiki/NamedResource#data-1)
- [type](../wiki/NamedResource#type-1)

### Accessors

- [id](../wiki/NamedResource#id-1)
- [name](../wiki/NamedResource#name-1)

### Methods

- [\_clone](../wiki/NamedResource#_clone-1)
- [\_edit](../wiki/NamedResource#_edit-1)
- [\_patch](../wiki/NamedResource#_patch-1)
- [\_update](../wiki/NamedResource#_update-1)
- [edit](../wiki/NamedResource#edit-1)
- [fetch](../wiki/NamedResource#fetch-1)
- [setName](../wiki/NamedResource#setname-1)

## Constructors

### constructor

• **new NamedResource**<`R`\>(`bridge`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `object` & { `id?`: `string` ; `metadata?`: { `name?`: `string`  }  } |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Resource](../wiki/Resource).[bridge](../wiki/Resource#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Base.ts#L11)

___

### data

• **data**: `R`

Raw data received from the API

#### Inherited from

[Resource](../wiki/Resource).[data](../wiki/Resource#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Base.ts#L15)

___

### type

• `Abstract` **type**: [`ApiResourceType`](../wiki/ApiResourceType)

The type of this resource

#### Inherited from

[Resource](../wiki/Resource).[type](../wiki/Resource#type-1)

#### Defined in

[src/structures/Resource.ts:11](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Resource.ts#L11)

## Accessors

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

Resource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/NamedResource.ts#L12)

## Methods

### \_clone

▸ **_clone**(): [`NamedResource`](../wiki/NamedResource)<`R`\>

Clones this Base

**`internal`**

#### Returns

[`NamedResource`](../wiki/NamedResource)<`R`\>

#### Inherited from

[Resource](../wiki/Resource).[_clone](../wiki/Resource#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` `Abstract` **_edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `R` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Resource](../wiki/Resource).[_edit](../wiki/Resource#_edit-1)

#### Defined in

[src/structures/Resource.ts:21](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Resource.ts#L21)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `R` | Data to patch |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`NamedResource`](../wiki/NamedResource)<`R`\>

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`NamedResource`](../wiki/NamedResource)<`R`\>

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Base.ts#L43)

___

### edit

▸ `Abstract` **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Record`<`string`, `any`\> & { `name?`: `string`  } |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/NamedResource.ts:23](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/NamedResource.ts#L23)

___

### fetch

▸ `Abstract` **fetch**(): `Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Returns

`Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Inherited from

[Resource](../wiki/Resource).[fetch](../wiki/Resource#fetch-1)

#### Defined in

[src/structures/Resource.ts:20](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/Resource.ts#L20)

___

### setName

▸ **setName**(`name`): `Promise`<`void`\>

Edits the name of this resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/NamedResource.ts#L19)
