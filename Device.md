# Class: Device

Represents a Hue device

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<`ApiDevice`\>

  ↳ **`Device`**

## Table of contents

### Constructors

- [constructor](../wiki/Device#constructor)

### Properties

- [bridge](../wiki/Device#bridge)
- [data](../wiki/Device#data)
- [product](../wiki/Device#product)
- [type](../wiki/Device#type)

### Accessors

- [addedAt](../wiki/Device#addedat)
- [id](../wiki/Device#id)
- [light](../wiki/Device#light)
- [lightId](../wiki/Device#lightid)
- [name](../wiki/Device#name)

### Methods

- [\_clone](../wiki/Device#_clone)
- [\_edit](../wiki/Device#_edit)
- [\_patch](../wiki/Device#_patch)
- [\_update](../wiki/Device#_update)
- [edit](../wiki/Device#edit)
- [fetch](../wiki/Device#fetch)
- [isLight](../wiki/Device#islight)
- [setName](../wiki/Device#setname)
- [transform](../wiki/Device#transform)

## Constructors

### constructor

• **new Device**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Base.ts#L11)

___

### data

• **data**: `ApiDevice`

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Base.ts#L15)

___

### product

• `Readonly` **product**: [`Product`](../wiki/Product)

Device specifications e.g. manufacturer

#### Defined in

[src/structures/Device.ts:20](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L20)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Device`

The type of this resource

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Device.ts:16](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L16)

## Accessors

### addedAt

• `get` **addedAt**(): `Date`

Date the device was added to the hue bridge

#### Returns

`Date`

#### Defined in

[src/structures/Device.ts:39](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L39)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Resource.ts#L16)

___

### light

• `get` **light**(): [`Light`](../wiki/Light)

Connected light if any

#### Returns

[`Light`](../wiki/Light)

#### Defined in

[src/structures/Device.ts:25](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L25)

___

### lightId

• `get` **lightId**(): `string`

Connected light ID if any

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:32](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L32)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/NamedResource.ts#L12)

## Methods

### \_clone

▸ **_clone**(): [`Device`](../wiki/Device)

Clones this Base

**`internal`**

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Base.ts#L34)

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

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit)

#### Defined in

[src/structures/Device.ts:72](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L72)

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

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Base.ts#L26)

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

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Base.ts#L43)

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

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Device.ts:47](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L47)

___

### fetch

▸ **fetch**(): `Promise`<[`Device`](../wiki/Device)\>

Fetch this device from the bridge

#### Returns

`Promise`<[`Device`](../wiki/Device)\>

#### Overrides

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch)

#### Defined in

[src/structures/Device.ts:54](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L54)

___

### isLight

▸ **isLight**(): this is Device & Object

Whether this device is connected to a light

#### Returns

this is Device & Object

#### Defined in

[src/structures/Device.ts:62](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L62)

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

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/NamedResource.ts#L19)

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

[src/structures/Device.ts:76](https://github.com/S222em/hue.ts/blob/50930e4/src/structures/Device.ts#L76)
