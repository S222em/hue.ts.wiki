# Class: DevicePower

## Hierarchy

- [`Resource`](../wiki/Resource)<[`DevicePower`](../wiki/ResourceType#devicepower)\>

  ↳ **`DevicePower`**

## Table of contents

### Constructors

- [constructor](../wiki/DevicePower#constructor)

### Properties

- [data](../wiki/DevicePower#data)
- [hue](../wiki/DevicePower#hue)
- [type](../wiki/DevicePower#type)

### Accessors

- [batteryLevel](../wiki/DevicePower#batterylevel)
- [batteryState](../wiki/DevicePower#batterystate)
- [id](../wiki/DevicePower#id)
- [identifier](../wiki/DevicePower#identifier)
- [manager](../wiki/DevicePower#manager)
- [ownerId](../wiki/DevicePower#ownerid)

### Methods

- [\_clone](../wiki/DevicePower#_clone)
- [\_patch](../wiki/DevicePower#_patch)
- [\_update](../wiki/DevicePower#_update)
- [isType](../wiki/DevicePower#istype)

## Constructors

### constructor

• **new DevicePower**(`hue`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |
| `data` | `DevicePowerGet` |

#### Inherited from

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor)

#### Defined in

[src/structures/Resource.ts:64](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L64)

## Properties

### data

• **data**: `DevicePowerGet`

#### Inherited from

[Resource](../wiki/Resource).[data](../wiki/Resource#data)

#### Defined in

[src/structures/Resource.ts:54](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L54)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[Resource](../wiki/Resource).[hue](../wiki/Resource#hue)

#### Defined in

[src/structures/Resource.ts:51](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L51)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.DevicePower`

#### Overrides

[Resource](../wiki/Resource).[type](../wiki/Resource#type)

#### Defined in

[src/structures/DevicePower.ts:12](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/DevicePower.ts#L12)

## Accessors

### batteryLevel

• `get` **batteryLevel**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/DevicePower.ts:25](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/DevicePower.ts#L25)

___

### batteryState

• `get` **batteryState**(): [`DevicePowerBatteryState`](../wiki/DevicePowerBatteryState)

#### Returns

[`DevicePowerBatteryState`](../wiki/DevicePowerBatteryState)

#### Defined in

[src/structures/DevicePower.ts:21](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/DevicePower.ts#L21)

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

### manager

• `get` **manager**(): [`DevicePowerManager`](../wiki/DevicePowerManager)

#### Returns

[`DevicePowerManager`](../wiki/DevicePowerManager)

#### Overrides

Resource.manager

#### Defined in

[src/structures/DevicePower.ts:14](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/DevicePower.ts#L14)

___

### ownerId

• `get` **ownerId**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/DevicePower.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/DevicePower.ts#L17)

## Methods

### \_clone

▸ **_clone**(): [`DevicePower`](../wiki/DevicePower)

#### Returns

[`DevicePower`](../wiki/DevicePower)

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
| `data` | `Partial`<`DevicePowerGet`\> |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`DevicePower`](../wiki/DevicePower)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`DevicePowerGet`\> |

#### Returns

[`DevicePower`](../wiki/DevicePower)

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update)

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L81)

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
