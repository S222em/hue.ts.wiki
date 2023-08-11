# Class: Motion

## Hierarchy

- [`Resource`](../wiki/Resource)<[`Motion`](../wiki/ResourceType#motion)\>

  ↳ **`Motion`**

## Table of contents

### Constructors

- [constructor](../wiki/Motion#constructor)

### Properties

- [data](../wiki/Motion#data)
- [hue](../wiki/Motion#hue)
- [type](../wiki/Motion#type)

### Accessors

- [enabled](../wiki/Motion#enabled)
- [id](../wiki/Motion#id)
- [identifier](../wiki/Motion#identifier)
- [manager](../wiki/Motion#manager)
- [motionDetected](../wiki/Motion#motiondetected)
- [motionValid](../wiki/Motion#motionvalid)

### Methods

- [\_clone](../wiki/Motion#_clone)
- [\_patch](../wiki/Motion#_patch)
- [\_update](../wiki/Motion#_update)
- [disable](../wiki/Motion#disable)
- [edit](../wiki/Motion#edit)
- [enable](../wiki/Motion#enable)
- [isType](../wiki/Motion#istype)

## Constructors

### constructor

• **new Motion**(`hue`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |
| `data` | `MotionGet` |

#### Inherited from

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor)

#### Defined in

[src/structures/Resource.ts:64](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L64)

## Properties

### data

• **data**: `MotionGet`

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

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Motion`

#### Overrides

[Resource](../wiki/Resource).[type](../wiki/Resource#type)

#### Defined in

[src/structures/Motion.ts:10](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L10)

## Accessors

### enabled

• `get` **enabled**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/structures/Motion.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L16)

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

• `get` **manager**(): [`MotionManager`](../wiki/MotionManager)

#### Returns

[`MotionManager`](../wiki/MotionManager)

#### Overrides

Resource.manager

#### Defined in

[src/structures/Motion.ts:12](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L12)

___

### motionDetected

• `get` **motionDetected**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/structures/Motion.ts:20](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L20)

___

### motionValid

• `get` **motionValid**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/structures/Motion.ts:24](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L24)

## Methods

### \_clone

▸ **_clone**(): [`Motion`](../wiki/Motion)

#### Returns

[`Motion`](../wiki/Motion)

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
| `data` | `Partial`<`MotionGet`\> |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`Motion`](../wiki/Motion)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`MotionGet`\> |

#### Returns

[`Motion`](../wiki/Motion)

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update)

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L81)

___

### disable

▸ **disable**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Motion.ts:28](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L28)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`MotionEditOptions`](../wiki/MotionEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Motion.ts:36](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L36)

___

### enable

▸ **enable**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Motion.ts:32](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Motion.ts#L32)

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
