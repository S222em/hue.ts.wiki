# Class: MirekLight

## Hierarchy

- [`DimmableLight`](../wiki/DimmableLight)

  ↳ **`MirekLight`**

  ↳↳ [`XyLight`](../wiki/XyLight)

## Table of contents

### Constructors

- [constructor](../wiki/MirekLight#constructor)

### Properties

- [bridge](../wiki/MirekLight#bridge)
- [capabilities](../wiki/MirekLight#capabilities)
- [data](../wiki/MirekLight#data)
- [type](../wiki/MirekLight#type)

### Accessors

- [brightness](../wiki/MirekLight#brightness)
- [id](../wiki/MirekLight#id)
- [identifier](../wiki/MirekLight#identifier)
- [maxMirek](../wiki/MirekLight#maxmirek)
- [minBrightnessLevel](../wiki/MirekLight#minbrightnesslevel)
- [minMirek](../wiki/MirekLight#minmirek)
- [mirek](../wiki/MirekLight#mirek)
- [mode](../wiki/MirekLight#mode)
- [name](../wiki/MirekLight#name)

### Methods

- [\_clone](../wiki/MirekLight#_clone)
- [\_patch](../wiki/MirekLight#_patch)
- [\_put](../wiki/MirekLight#_put)
- [\_update](../wiki/MirekLight#_update)
- [edit](../wiki/MirekLight#edit)
- [effect](../wiki/MirekLight#effect)
- [isCapableOf](../wiki/MirekLight#iscapableof)
- [isCapableOfDimming](../wiki/MirekLight#iscapableofdimming)
- [isCapableOfMirek](../wiki/MirekLight#iscapableofmirek)
- [isCapableOfXy](../wiki/MirekLight#iscapableofxy)
- [isCapableOfXys](../wiki/MirekLight#iscapableofxys)
- [isOn](../wiki/MirekLight#ison)
- [isType](../wiki/MirekLight#istype)
- [off](../wiki/MirekLight#off)
- [on](../wiki/MirekLight#on)
- [setBrightness](../wiki/MirekLight#setbrightness)
- [setMirek](../wiki/MirekLight#setmirek)
- [setName](../wiki/MirekLight#setname)
- [timedEffect](../wiki/MirekLight#timedeffect)
- [toggle](../wiki/MirekLight#toggle)

## Constructors

### constructor

• **new MirekLight**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[constructor](../wiki/DimmableLight#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[bridge](../wiki/DimmableLight#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L48)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities) = `LightCapabilities.Mirek`

#### Overrides

[DimmableLight](../wiki/DimmableLight).[capabilities](../wiki/DimmableLight#capabilities)

#### Defined in

[src/structures/MirekLight.ts:10](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L10)

___

### data

• **data**: [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[data](../wiki/DimmableLight#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[type](../wiki/DimmableLight#type)

#### Defined in

[src/structures/Light.ts:55](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L55)

## Accessors

### brightness

• `get` **brightness**(): `number`

#### Returns

`number`

#### Inherited from

DimmableLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:11](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/DimmableLight.ts#L11)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

DimmableLight.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

DimmableLight.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L56)

___

### maxMirek

• `get` **maxMirek**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/MirekLight.ts:20](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L20)

___

### minBrightnessLevel

• `get` **minBrightnessLevel**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Inherited from

DimmableLight.minBrightnessLevel

#### Defined in

[src/structures/DimmableLight.ts:15](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/DimmableLight.ts#L15)

___

### minMirek

• `get` **minMirek**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/MirekLight.ts:16](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L16)

___

### mirek

• `get` **mirek**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/MirekLight.ts:12](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L12)

___

### mode

• `get` **mode**(): ``"normal"`` \| ``"streaming"``

#### Returns

``"normal"`` \| ``"streaming"``

#### Inherited from

DimmableLight.mode

#### Defined in

[src/structures/Light.ts:61](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L61)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

DimmableLight.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L13)

## Methods

### \_clone

▸ **_clone**(): [`MirekLight`](../wiki/MirekLight)

#### Returns

[`MirekLight`](../wiki/MirekLight)

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_clone](../wiki/DimmableLight#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiLightGet`](../wiki/ApiLightGet)\> |

#### Returns

`void`

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_patch](../wiki/DimmableLight#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiLightPut`](../wiki/ApiLightPut) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_put](../wiki/DimmableLight#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`MirekLight`](../wiki/MirekLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiLightGet`](../wiki/ApiLightGet)\> |

#### Returns

[`MirekLight`](../wiki/MirekLight)

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_update](../wiki/DimmableLight#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`, `_inject?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`MirekLightEditOptions`](../wiki/MirekLightEditOptions) |
| `_inject?` | [`ApiLightPut`](../wiki/ApiLightPut) |

#### Returns

`Promise`<`void`\>

#### Overrides

[DimmableLight](../wiki/DimmableLight).[edit](../wiki/DimmableLight#edit)

#### Defined in

[src/structures/MirekLight.ts:28](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L28)

___

### effect

▸ **effect**(`effect`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `effect` | `undefined` \| ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[effect](../wiki/DimmableLight#effect)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L102)

___

### isCapableOf

▸ **isCapableOf**<`T`\>(`capability`): this is NarrowLight<T\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`LightCapabilities`](../wiki/LightCapabilities) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `capability` | `T` |

#### Returns

this is NarrowLight<T\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOf](../wiki/DimmableLight#iscapableof)

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L65)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Returns

this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfDimming](../wiki/DimmableLight#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:74](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L74)

___

### isCapableOfMirek

▸ **isCapableOfMirek**(): this is MirekLight \| XyLight \| XysLight

#### Returns

this is MirekLight \| XyLight \| XysLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfMirek](../wiki/DimmableLight#iscapableofmirek)

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L78)

___

### isCapableOfXy

▸ **isCapableOfXy**(): this is XyLight \| XysLight

#### Returns

this is XyLight \| XysLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfXy](../wiki/DimmableLight#iscapableofxy)

#### Defined in

[src/structures/Light.ts:82](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L82)

___

### isCapableOfXys

▸ **isCapableOfXys**(): this is XysLight

#### Returns

this is XysLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfXys](../wiki/DimmableLight#iscapableofxys)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L86)

___

### isOn

▸ **isOn**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isOn](../wiki/DimmableLight#ison)

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L57)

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

[DimmableLight](../wiki/DimmableLight).[isType](../wiki/DimmableLight#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Resource.ts#L65)

___

### off

▸ **off**(`duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[off](../wiki/DimmableLight#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L94)

___

### on

▸ **on**(`duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[on](../wiki/DimmableLight#on)

#### Defined in

[src/structures/Light.ts:90](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L90)

___

### setBrightness

▸ **setBrightness**(`brightness`, `duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `brightness` | `undefined` \| `number` |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[setBrightness](../wiki/DimmableLight#setbrightness)

#### Defined in

[src/structures/DimmableLight.ts:19](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/DimmableLight.ts#L19)

___

### setMirek

▸ **setMirek**(`mirek`, `duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `mirek` | `undefined` \| `number` |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/MirekLight.ts:24](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L24)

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

[DimmableLight](../wiki/DimmableLight).[setName](../wiki/DimmableLight#setname)

#### Defined in

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/NamedResource.ts#L17)

___

### timedEffect

▸ **timedEffect**(`timedEffects`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `timedEffects` | `undefined` \| { `duration?`: `number` ; `effect?`: ``"no_effect"`` \| ``"sunrise"``  } |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[timedEffect](../wiki/DimmableLight#timedeffect)

#### Defined in

[src/structures/Light.ts:106](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L106)

___

### toggle

▸ **toggle**(`duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[toggle](../wiki/DimmableLight#toggle)

#### Defined in

[src/structures/Light.ts:98](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L98)
