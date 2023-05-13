# Interface: ApiDeviceGet

## Table of contents

### Properties

- [id](../wiki/ApiDeviceGet#id)
- [metadata](../wiki/ApiDeviceGet#metadata)
- [product\_data](../wiki/ApiDeviceGet#product_data)
- [services](../wiki/ApiDeviceGet#services)
- [type](../wiki/ApiDeviceGet#type)

## Properties

### id

• **id**: `string`

#### Defined in

[src/api/device/get.ts:6](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/device/get.ts#L6)

___

### metadata

• **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `archetype` | `string` |
| `name` | `string` |

#### Defined in

[src/api/device/get.ts:16](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/device/get.ts#L16)

___

### product\_data

• **product\_data**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `certified` | `boolean` |
| `hardware_platform_type?` | `string` |
| `manufacturer_name` | `string` |
| `model_id` | `string` |
| `product_archetype` | `string` |
| `product_name` | `string` |
| `software_version` | `string` |

#### Defined in

[src/api/device/get.ts:7](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/device/get.ts#L7)

___

### services

• **services**: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/api/device/get.ts:20](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/device/get.ts#L20)

___

### type

• `Optional` **type**: [`Device`](../wiki/ApiResourceType#device)

#### Defined in

[src/api/device/get.ts:5](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/device/get.ts#L5)
