# Class: Device

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`Device`](../wiki/ApiResourceType#device)\>

  ↳ **`Device`**

## Table of contents

### Constructors

- [constructor](../wiki/Device#constructor)

### Properties

- [bridge](../wiki/Device#bridge)
- [data](../wiki/Device#data)
- [type](../wiki/Device#type)

### Accessors

- [certified](../wiki/Device#certified)
- [hardwarePlatformType](../wiki/Device#hardwareplatformtype)
- [id](../wiki/Device#id)
- [identifier](../wiki/Device#identifier)
- [manufacturerName](../wiki/Device#manufacturername)
- [modelId](../wiki/Device#modelid)
- [name](../wiki/Device#name)
- [productName](../wiki/Device#productname)
- [serviceIdentifiers](../wiki/Device#serviceidentifiers)
- [services](../wiki/Device#services)
- [softwareVersion](../wiki/Device#softwareversion)

### Methods

- [\_clone](../wiki/Device#_clone)
- [\_patch](../wiki/Device#_patch)
- [\_put](../wiki/Device#_put)
- [\_update](../wiki/Device#_update)
- [edit](../wiki/Device#edit)
- [identify](../wiki/Device#identify)
- [isType](../wiki/Device#istype)
- [setName](../wiki/Device#setname)

## Constructors

### constructor

• **new Device**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiDeviceGet`](../wiki/ApiDeviceGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L48)

___

### data

• **data**: [`ApiDeviceGet`](../wiki/ApiDeviceGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Device`

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Device.ts:11](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L11)

## Accessors

### certified

• `get` **certified**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/structures/Device.ts:25](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L25)

___

### hardwarePlatformType

• `get` **hardwarePlatformType**(): `undefined` \| `string`

#### Returns

`undefined` \| `string`

#### Defined in

[src/structures/Device.ts:33](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L33)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

NamedResource.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L56)

___

### manufacturerName

• `get` **manufacturerName**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:17](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L17)

___

### modelId

• `get` **modelId**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:13](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L13)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L13)

___

### productName

• `get` **productName**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:21](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L21)

___

### serviceIdentifiers

• `get` **serviceIdentifiers**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/structures/Device.ts:41](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L41)

___

### services

• `get` **services**(): [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/structures/Device.ts:37](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L37)

___

### softwareVersion

• `get` **softwareVersion**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Device.ts:29](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L29)

## Methods

### \_clone

▸ **_clone**(): [`Device`](../wiki/Device)

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiDeviceGet`](../wiki/ApiDeviceGet)\> |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiDevicePut`](../wiki/ApiDevicePut) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[_put](../wiki/NamedResource#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`Device`](../wiki/Device)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiDeviceGet`](../wiki/ApiDeviceGet)\> |

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`DeviceEditOptions`](../wiki/DeviceEditOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Device.ts:49](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L49)

___

### identify

▸ **identify**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Device.ts:45](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Device.ts#L45)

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

[NamedResource](../wiki/NamedResource).[isType](../wiki/NamedResource#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L65)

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

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname)

#### Defined in

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L17)
