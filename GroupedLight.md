# Class: GroupedLight

## Hierarchy

- [`Resource`](../wiki/Resource)<[`GroupedLight`](../wiki/ApiResourceType#groupedlight)\>

  ↳ **`GroupedLight`**

## Table of contents

### Constructors

- [constructor](../wiki/GroupedLight#constructor)

### Properties

- [bridge](../wiki/GroupedLight#bridge)
- [data](../wiki/GroupedLight#data)
- [type](../wiki/GroupedLight#type)

### Accessors

- [brightness](../wiki/GroupedLight#brightness)
- [id](../wiki/GroupedLight#id)
- [identifier](../wiki/GroupedLight#identifier)
- [owner](../wiki/GroupedLight#owner)
- [ownerIdentifier](../wiki/GroupedLight#owneridentifier)

### Methods

- [\_clone](../wiki/GroupedLight#_clone)
- [\_patch](../wiki/GroupedLight#_patch)
- [\_put](../wiki/GroupedLight#_put)
- [\_update](../wiki/GroupedLight#_update)
- [edit](../wiki/GroupedLight#edit)
- [isOn](../wiki/GroupedLight#ison)
- [isType](../wiki/GroupedLight#istype)
- [off](../wiki/GroupedLight#off)
- [on](../wiki/GroupedLight#on)
- [setBrightness](../wiki/GroupedLight#setbrightness)
- [setMirek](../wiki/GroupedLight#setmirek)
- [setXy](../wiki/GroupedLight#setxy)
- [toggle](../wiki/GroupedLight#toggle)

## Constructors

### constructor

• **new GroupedLight**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiGroupedLightGet`](../wiki/ApiGroupedLightGet) |

#### Inherited from

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor)

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L60)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[Resource](../wiki/Resource).[bridge](../wiki/Resource#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L48)

___

### data

• **data**: [`ApiGroupedLightGet`](../wiki/ApiGroupedLightGet)

#### Inherited from

[Resource](../wiki/Resource).[data](../wiki/Resource#data)

#### Defined in

[src/structures/Resource.ts:50](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L50)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.GroupedLight`

#### Overrides

[Resource](../wiki/Resource).[type](../wiki/Resource#type)

#### Defined in

[src/structures/GroupedLight.ts:14](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L14)

## Accessors

### brightness

• `get` **brightness**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/GroupedLight.ts:28](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L28)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

Resource.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

Resource.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L56)

___

### owner

• `get` **owner**(): [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/structures/GroupedLight.ts:16](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L16)

___

### ownerIdentifier

• `get` **ownerIdentifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/structures/GroupedLight.ts:20](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L20)

## Methods

### \_clone

▸ **_clone**(): [`GroupedLight`](../wiki/GroupedLight)

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[Resource](../wiki/Resource).[_clone](../wiki/Resource#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiGroupedLightGet`](../wiki/ApiGroupedLightGet)\> |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiGroupedLightPut`](../wiki/ApiGroupedLightPut) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Resource](../wiki/Resource).[_put](../wiki/Resource#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`GroupedLight`](../wiki/GroupedLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiGroupedLightGet`](../wiki/ApiGroupedLightGet)\> |

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupedLightEditOptions`](../wiki/GroupedLightEditOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[Resource](../wiki/Resource).[edit](../wiki/Resource#edit)

#### Defined in

[src/structures/GroupedLight.ts:56](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L56)

___

### isOn

▸ **isOn**(): `undefined` \| `boolean`

#### Returns

`undefined` \| `boolean`

#### Defined in

[src/structures/GroupedLight.ts:24](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L24)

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

[Resource](../wiki/Resource).[isType](../wiki/Resource#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L65)

___

### off

▸ **off**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:36](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L36)

___

### on

▸ **on**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:32](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L32)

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

[src/structures/GroupedLight.ts:44](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L44)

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

[src/structures/GroupedLight.ts:48](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L48)

___

### setXy

▸ **setXy**(`xy`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | `undefined` \| [`XyPoint`](../wiki/XyPoint) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:52](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L52)

___

### toggle

▸ **toggle**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:40](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/GroupedLight.ts#L40)
