# Class: GroupedLight

## Hierarchy

- [`Resource`](../wiki/Resource)<[`GroupedLight`](../wiki/ResourceType#groupedlight)\>

  ↳ **`GroupedLight`**

## Table of contents

### Constructors

- [constructor](../wiki/GroupedLight#constructor)

### Properties

- [data](../wiki/GroupedLight#data)
- [hue](../wiki/GroupedLight#hue)
- [type](../wiki/GroupedLight#type)

### Accessors

- [brightness](../wiki/GroupedLight#brightness)
- [id](../wiki/GroupedLight#id)
- [identifier](../wiki/GroupedLight#identifier)
- [manager](../wiki/GroupedLight#manager)
- [ownerId](../wiki/GroupedLight#ownerid)

### Methods

- [\_clone](../wiki/GroupedLight#_clone)
- [\_patch](../wiki/GroupedLight#_patch)
- [\_update](../wiki/GroupedLight#_update)
- [edit](../wiki/GroupedLight#edit)
- [isOn](../wiki/GroupedLight#ison)
- [isType](../wiki/GroupedLight#istype)
- [off](../wiki/GroupedLight#off)
- [on](../wiki/GroupedLight#on)
- [setBrightness](../wiki/GroupedLight#setbrightness)
- [setColor](../wiki/GroupedLight#setcolor)
- [setMirek](../wiki/GroupedLight#setmirek)
- [toggle](../wiki/GroupedLight#toggle)

## Constructors

### constructor

• **new GroupedLight**(`hue`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hue` | [`Hue`](../wiki/Hue) |
| `data` | `GroupedLightGet` |

#### Inherited from

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor)

#### Defined in

[src/structures/Resource.ts:64](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L64)

## Properties

### data

• **data**: `GroupedLightGet`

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

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.GroupedLight`

#### Overrides

[Resource](../wiki/Resource).[type](../wiki/Resource#type)

#### Defined in

[src/structures/GroupedLight.ts:14](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L14)

## Accessors

### brightness

• `get` **brightness**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/GroupedLight.ts:28](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L28)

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

• `get` **manager**(): [`GroupedLightManager`](../wiki/GroupedLightManager)

#### Returns

[`GroupedLightManager`](../wiki/GroupedLightManager)

#### Overrides

Resource.manager

#### Defined in

[src/structures/GroupedLight.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L16)

___

### ownerId

• `get` **ownerId**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/GroupedLight.ts:20](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L20)

## Methods

### \_clone

▸ **_clone**(): [`GroupedLight`](../wiki/GroupedLight)

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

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
| `data` | `Partial`<`GroupedLightGet`\> |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`GroupedLight`](../wiki/GroupedLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`GroupedLightGet`\> |

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update)

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L81)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupedLightEditOptions`](../wiki/GroupedLightEditOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:56](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L56)

___

### isOn

▸ **isOn**(): `undefined` \| `boolean`

#### Returns

`undefined` \| `boolean`

#### Defined in

[src/structures/GroupedLight.ts:24](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L24)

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

### off

▸ **off**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:36](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L36)

___

### on

▸ **on**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:32](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L32)

___

### setBrightness

▸ **setBrightness**(`brightness`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `brightness` | `undefined` \| `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:44](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L44)

___

### setColor

▸ **setColor**(`color`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `color` | `undefined` \| [`XyPoint`](../wiki/XyPoint) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:52](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L52)

___

### setMirek

▸ **setMirek**(`mirek`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `mirek` | `undefined` \| `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:48](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L48)

___

### toggle

▸ **toggle**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:40](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/GroupedLight.ts#L40)
