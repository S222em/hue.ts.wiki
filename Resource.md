# Class: Resource<R\>

Base for all resources

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `object` & { `id?`: `string`  } |

## Hierarchy

- `Base`<`R`\>

  ↳ **`Resource`**

  ↳↳ [`NamedResource`](../wiki/NamedResource)

  ↳↳ [`GroupedLight`](../wiki/GroupedLight)

## Table of contents

### Constructors

- [constructor](../wiki/Resource#constructor-1)

### Properties

- [bridge](../wiki/Resource#bridge-1)
- [data](../wiki/Resource#data-1)
- [type](../wiki/Resource#type-1)

### Accessors

- [id](../wiki/Resource#id-1)

### Methods

- [\_clone](../wiki/Resource#_clone-1)
- [\_edit](../wiki/Resource#_edit-1)
- [\_patch](../wiki/Resource#_patch-1)
- [\_update](../wiki/Resource#_update-1)
- [fetch](../wiki/Resource#fetch-1)

## Constructors

### constructor

• **new Resource**<`R`\>(`bridge`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `object` & { `id?`: `string`  } |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

Base<R\>.constructor

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

Base.bridge

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L11)

___

### data

• **data**: `R`

Raw data received from the API

#### Inherited from

Base.data

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L15)

___

### type

• `Abstract` **type**: [`ApiResourceType`](../wiki/ApiResourceType)

The type of this resource

#### Defined in

[src/structures/Resource.ts:11](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Resource.ts#L11)

## Accessors

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Resource.ts#L16)

## Methods

### \_clone

▸ **_clone**(): [`Resource`](../wiki/Resource)<`R`\>

Clones this Base

**`internal`**

#### Returns

[`Resource`](../wiki/Resource)<`R`\>

#### Inherited from

Base.\_clone

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` `Abstract` **_edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `R` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Resource.ts:21](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Resource.ts#L21)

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

Base.\_patch

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`Resource`](../wiki/Resource)<`R`\>

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Resource`](../wiki/Resource)<`R`\>

#### Inherited from

Base.\_update

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L43)

___

### fetch

▸ `Abstract` **fetch**(): `Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Returns

`Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Defined in

[src/structures/Resource.ts:20](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Resource.ts#L20)
