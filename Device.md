# Class: Device

## Hierarchy

- `ArcheTypeResource`<[`Device`](../wiki/ResourceType#device)\>

  ↳ **`Device`**

## Table of contents

### Constructors

- [constructor](../wiki/Device#constructor)

### Properties

- [data](../wiki/Device#data)
- [hue](../wiki/Device#hue)
- [type](../wiki/Device#type)

### Accessors

- [archeType](../wiki/Device#archetype)
- [certified](../wiki/Device#certified)
- [hardwarePlatformType](../wiki/Device#hardwareplatformtype)
- [id](../wiki/Device#id)
- [identifier](../wiki/Device#identifier)
- [manager](../wiki/Device#manager)
- [manufacturerName](../wiki/Device#manufacturername)
- [modelId](../wiki/Device#modelid)
- [name](../wiki/Device#name)
- [productName](../wiki/Device#productname)
- [serviceIds](../wiki/Device#serviceids)
- [softwareVersion](../wiki/Device#softwareversion)

### Methods

- [\_clone](../wiki/Device#_clone)
- [\_patch](../wiki/Device#_patch)
- [\_update](../wiki/Device#_update)
- [delete](../wiki/Device#delete)
- [edit](../wiki/Device#edit)
- [identify](../wiki/Device#identify)
- [isType](../wiki/Device#istype)
- [setArcheType](../wiki/Device#setarchetype)
- [setName](../wiki/Device#setname)

## Constructors

### constructor

• **new Device**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Hue`](../wiki/Hue) |
| `data` | `DeviceGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  } |

#### Inherited from

ArcheTypeResource<ResourceType.Device\>.constructor

#### Defined in

[src/structures/ArcheTypeResource.ts:15](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/ArcheTypeResource.ts#L15)

## Properties

### data

• **data**: `DeviceGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  }

#### Inherited from

ArcheTypeResource.data

#### Defined in

[src/structures/ArcheTypeResource.ts:13](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/ArcheTypeResource.ts#L13)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

ArcheTypeResource.hue

#### Defined in

[src/structures/Resource.ts:51](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L51)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Device`

#### Overrides

ArcheTypeResource.type

#### Defined in

[src/structures/Device.ts:8](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L8)

## Accessors

### archeType

• `get` **archeType**(): [`ArcheType`](../wiki/ArcheType)

#### Returns

[`ArcheType`](../wiki/ArcheType)

#### Inherited from

ArcheTypeResource.archeType

#### Defined in

[src/structures/ArcheTypeResource.ts:20](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/ArcheTypeResource.ts#L20)

___

### certified

• `get` **certified**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/structures/Device.ts:26](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L26)

___

### hardwarePlatformType

• `get` **hardwarePlatformType**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

#### Defined in

[src/structures/Device.ts:34](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L34)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

ArcheTypeResource.id

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L56)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Inherited from

ArcheTypeResource.identifier

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L60)

___

### manager

• `get` **manager**(): [`DeviceManager`](../wiki/DeviceManager)

#### Returns

[`DeviceManager`](../wiki/DeviceManager)

#### Overrides

ArcheTypeResource.manager

#### Defined in

[src/structures/Device.ts:10](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L10)

___

### manufacturerName

• `get` **manufacturerName**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:18](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L18)

___

### modelId

• `get` **modelId**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:14](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L14)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

ArcheTypeResource.name

#### Defined in

[src/structures/NamedResource.ts:20](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L20)

___

### productName

• `get` **productName**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:22](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L22)

___

### serviceIds

• `get` **serviceIds**(): `string`[]

#### Returns

`string`[]

#### Defined in

[src/structures/Device.ts:38](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L38)

___

### softwareVersion

• `get` **softwareVersion**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:30](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L30)

## Methods

### \_clone

▸ **_clone**(): [`Device`](../wiki/Device)

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

ArcheTypeResource.\_clone

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L77)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`DeviceGet`\> |

#### Returns

`void`

#### Inherited from

ArcheTypeResource.\_patch

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`Device`](../wiki/Device)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`DeviceGet`\> |

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

ArcheTypeResource.\_update

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L81)

___

### delete

▸ **delete**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Device.ts:50](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L50)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `ArcheTypeResourceEditOptions` |

#### Returns

`Promise`<`void`\>

#### Overrides

ArcheTypeResource.edit

#### Defined in

[src/structures/Device.ts:46](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L46)

___

### identify

▸ **identify**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Device.ts:42](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L42)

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

ArcheTypeResource.isType

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L69)

___

### setArcheType

▸ **setArcheType**(`archeType`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `archeType` | [`ArcheType`](../wiki/ArcheType) |

#### Returns

`Promise`<`void`\>

#### Inherited from

ArcheTypeResource.setArcheType

#### Defined in

[src/structures/ArcheTypeResource.ts:24](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/ArcheTypeResource.ts#L24)

___

### setName

▸ **setName**(`name`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

ArcheTypeResource.setName

#### Defined in

[src/structures/NamedResource.ts:28](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L28)
