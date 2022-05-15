# Class: Device

Represents a Hue device

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<`ApiDevice`\>

  ↳ **`Device`**

## Table of contents

### Constructors

- [constructor](../wiki/Device#constructor-1)

### Properties

- [bridge](../wiki/Device#bridge-1)
- [data](../wiki/Device#data-1)
- [product](../wiki/Device#product-1)
- [type](../wiki/Device#type-1)

### Accessors

- [addedAt](../wiki/Device#addedat-1)
- [id](../wiki/Device#id-1)
- [light](../wiki/Device#light-1)
- [lightId](../wiki/Device#lightid-1)
- [name](../wiki/Device#name-1)

### Methods

- [\_clone](../wiki/Device#_clone-1)
- [\_edit](../wiki/Device#_edit-1)
- [\_patch](../wiki/Device#_patch-1)
- [\_update](../wiki/Device#_update-1)
- [edit](../wiki/Device#edit-1)
- [fetch](../wiki/Device#fetch-1)
- [isLight](../wiki/Device#islight-1)
- [setName](../wiki/Device#setname-1)
- [transform](../wiki/Device#transform-1)

## Constructors

### constructor

• **new Device**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L11)

___

### data

• **data**: `ApiDevice`

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L15)

___

### product

• `Readonly` **product**: [`Product`](../wiki/Product)

Device specifications e.g. manufacturer

#### Defined in

[src/structures/Device.ts:20](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L20)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Device`

The type of this resource

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type-1)

#### Defined in

[src/structures/Device.ts:16](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L16)

## Accessors

### addedAt

• `get` **addedAt**(): `Date`

Date the device was added to the hue bridge

#### Returns

`Date`

#### Defined in

[src/structures/Device.ts:39](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L39)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Resource.ts#L16)

___

### light

• `get` **light**(): [`Light`](../wiki/Light)

Connected light if any

#### Returns

[`Light`](../wiki/Light)

#### Defined in

[src/structures/Device.ts:25](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L25)

___

### lightId

• `get` **lightId**(): `string`

Connected light ID if any

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:32](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L32)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/NamedResource.ts#L12)

## Methods

### \_clone

▸ **_clone**(): [`Device`](../wiki/Device)

Clones this Base

**`internal`**

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` **_edit**(`data`): `Promise`<`void`\>

Edits this device with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `ApiDevice` |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit-1)

#### Defined in

[src/structures/Device.ts:72](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L72)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `ApiDevice` | Data to patch |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`Device`](../wiki/Device)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L43)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this device with new data e.g. new name

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`DeviceOptions`](../wiki/DeviceOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit-1)

#### Defined in

[src/structures/Device.ts:47](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L47)

___

### fetch

▸ **fetch**(): `Promise`<[`Device`](../wiki/Device)\>

Fetch this device from the bridge

#### Returns

`Promise`<[`Device`](../wiki/Device)\>

#### Overrides

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch-1)

#### Defined in

[src/structures/Device.ts:54](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L54)

___

### isLight

▸ **isLight**(): this is Device & Object

Whether this device is connected to a light

#### Returns

this is Device & Object

#### Defined in

[src/structures/Device.ts:62](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L62)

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

#### Inherited from

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname-1)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/NamedResource.ts#L19)

___

### transform

▸ `Static` **transform**(`options`): `ApiDevice`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`DeviceOptions`](../wiki/DeviceOptions) |

#### Returns

`ApiDevice`

#### Defined in

[src/structures/Device.ts:76](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Device.ts#L76)
