# Class: XyLight

## Hierarchy

- [`MirekLight`](../wiki/MirekLight)

  ↳ **`XyLight`**

  ↳↳ [`XysLight`](../wiki/XysLight)

## Table of contents

### Constructors

- [constructor](../wiki/XyLight#constructor)

### Properties

- [bridge](../wiki/XyLight#bridge)
- [capabilities](../wiki/XyLight#capabilities)
- [data](../wiki/XyLight#data)
- [type](../wiki/XyLight#type)

### Accessors

- [brightness](../wiki/XyLight#brightness)
- [gamut](../wiki/XyLight#gamut)
- [id](../wiki/XyLight#id)
- [identifier](../wiki/XyLight#identifier)
- [maxGamutBlue](../wiki/XyLight#maxgamutblue)
- [maxGamutGreen](../wiki/XyLight#maxgamutgreen)
- [maxGamutRed](../wiki/XyLight#maxgamutred)
- [maxMirek](../wiki/XyLight#maxmirek)
- [minBrightnessLevel](../wiki/XyLight#minbrightnesslevel)
- [minMirek](../wiki/XyLight#minmirek)
- [mirek](../wiki/XyLight#mirek)
- [mode](../wiki/XyLight#mode)
- [name](../wiki/XyLight#name)
- [xy](../wiki/XyLight#xy)

### Methods

- [\_clone](../wiki/XyLight#_clone)
- [\_patch](../wiki/XyLight#_patch)
- [\_put](../wiki/XyLight#_put)
- [\_update](../wiki/XyLight#_update)
- [edit](../wiki/XyLight#edit)
- [effect](../wiki/XyLight#effect)
- [isCapableOf](../wiki/XyLight#iscapableof)
- [isCapableOfDimming](../wiki/XyLight#iscapableofdimming)
- [isCapableOfMirek](../wiki/XyLight#iscapableofmirek)
- [isCapableOfXy](../wiki/XyLight#iscapableofxy)
- [isCapableOfXys](../wiki/XyLight#iscapableofxys)
- [isOn](../wiki/XyLight#ison)
- [isType](../wiki/XyLight#istype)
- [off](../wiki/XyLight#off)
- [on](../wiki/XyLight#on)
- [setBrightness](../wiki/XyLight#setbrightness)
- [setMirek](../wiki/XyLight#setmirek)
- [setName](../wiki/XyLight#setname)
- [setXy](../wiki/XyLight#setxy)
- [timedEffect](../wiki/XyLight#timedeffect)
- [toggle](../wiki/XyLight#toggle)
- [xyInRange](../wiki/XyLight#xyinrange)
- [xyToRange](../wiki/XyLight#xytorange)

## Constructors

### constructor

• **new XyLight**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[MirekLight](../wiki/MirekLight).[constructor](../wiki/MirekLight#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[MirekLight](../wiki/MirekLight).[bridge](../wiki/MirekLight#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L48)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities) = `LightCapabilities.Xy`

#### Overrides

[MirekLight](../wiki/MirekLight).[capabilities](../wiki/MirekLight#capabilities)

#### Defined in

[src/structures/XyLight.ts:12](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L12)

___

### data

• **data**: [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[MirekLight](../wiki/MirekLight).[data](../wiki/MirekLight#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

#### Inherited from

[MirekLight](../wiki/MirekLight).[type](../wiki/MirekLight#type)

#### Defined in

[src/structures/Light.ts:55](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L55)

## Accessors

### brightness

• `get` **brightness**(): `number`

#### Returns

`number`

#### Inherited from

MirekLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:11](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/DimmableLight.ts#L11)

___

### gamut

• `get` **gamut**(): [`Gamut`](../wiki/Gamut)

#### Returns

[`Gamut`](../wiki/Gamut)

#### Defined in

[src/structures/XyLight.ts:30](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L30)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

MirekLight.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

MirekLight.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L56)

___

### maxGamutBlue

• `get` **maxGamutBlue**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/XyLight.ts:26](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L26)

___

### maxGamutGreen

• `get` **maxGamutGreen**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/XyLight.ts:22](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L22)

___

### maxGamutRed

• `get` **maxGamutRed**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/XyLight.ts:18](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L18)

___

### maxMirek

• `get` **maxMirek**(): `number`

#### Returns

`number`

#### Inherited from

MirekLight.maxMirek

#### Defined in

[src/structures/MirekLight.ts:20](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/MirekLight.ts#L20)

___

### minBrightnessLevel

• `get` **minBrightnessLevel**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Inherited from

MirekLight.minBrightnessLevel

#### Defined in

[src/structures/DimmableLight.ts:15](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/DimmableLight.ts#L15)

___

### minMirek

• `get` **minMirek**(): `number`

#### Returns

`number`

#### Inherited from

MirekLight.minMirek

#### Defined in

[src/structures/MirekLight.ts:16](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/MirekLight.ts#L16)

___

### mirek

• `get` **mirek**(): `number`

#### Returns

`number`

#### Inherited from

MirekLight.mirek

#### Defined in

[src/structures/MirekLight.ts:12](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/MirekLight.ts#L12)

___

### mode

• `get` **mode**(): ``"normal"`` \| ``"streaming"``

#### Returns

``"normal"`` \| ``"streaming"``

#### Inherited from

MirekLight.mode

#### Defined in

[src/structures/Light.ts:61](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L61)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

MirekLight.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L13)

___

### xy

• `get` **xy**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/XyLight.ts:14](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L14)

## Methods

### \_clone

▸ **_clone**(): [`XyLight`](../wiki/XyLight)

#### Returns

[`XyLight`](../wiki/XyLight)

#### Inherited from

[MirekLight](../wiki/MirekLight).[_clone](../wiki/MirekLight#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L73)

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

[MirekLight](../wiki/MirekLight).[_patch](../wiki/MirekLight#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L69)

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

[MirekLight](../wiki/MirekLight).[_put](../wiki/MirekLight#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`XyLight`](../wiki/XyLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiLightGet`](../wiki/ApiLightGet)\> |

#### Returns

[`XyLight`](../wiki/XyLight)

#### Inherited from

[MirekLight](../wiki/MirekLight).[_update](../wiki/MirekLight#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`, `_inject?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`XyLightEditOptions`](../wiki/XyLightEditOptions) |
| `_inject?` | [`ApiLightPut`](../wiki/ApiLightPut) |

#### Returns

`Promise`<`void`\>

#### Overrides

[MirekLight](../wiki/MirekLight).[edit](../wiki/MirekLight#edit)

#### Defined in

[src/structures/XyLight.ts:46](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L46)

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

[MirekLight](../wiki/MirekLight).[effect](../wiki/MirekLight#effect)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L102)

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

[MirekLight](../wiki/MirekLight).[isCapableOf](../wiki/MirekLight#iscapableof)

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L65)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Returns

this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Inherited from

[MirekLight](../wiki/MirekLight).[isCapableOfDimming](../wiki/MirekLight#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:74](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L74)

___

### isCapableOfMirek

▸ **isCapableOfMirek**(): this is MirekLight \| XyLight \| XysLight

#### Returns

this is MirekLight \| XyLight \| XysLight

#### Inherited from

[MirekLight](../wiki/MirekLight).[isCapableOfMirek](../wiki/MirekLight#iscapableofmirek)

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L78)

___

### isCapableOfXy

▸ **isCapableOfXy**(): this is XyLight \| XysLight

#### Returns

this is XyLight \| XysLight

#### Inherited from

[MirekLight](../wiki/MirekLight).[isCapableOfXy](../wiki/MirekLight#iscapableofxy)

#### Defined in

[src/structures/Light.ts:82](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L82)

___

### isCapableOfXys

▸ **isCapableOfXys**(): this is XysLight

#### Returns

this is XysLight

#### Inherited from

[MirekLight](../wiki/MirekLight).[isCapableOfXys](../wiki/MirekLight#iscapableofxys)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L86)

___

### isOn

▸ **isOn**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[MirekLight](../wiki/MirekLight).[isOn](../wiki/MirekLight#ison)

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L57)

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

[MirekLight](../wiki/MirekLight).[isType](../wiki/MirekLight#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L65)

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

[MirekLight](../wiki/MirekLight).[off](../wiki/MirekLight#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L94)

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

[MirekLight](../wiki/MirekLight).[on](../wiki/MirekLight#on)

#### Defined in

[src/structures/Light.ts:90](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L90)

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

[MirekLight](../wiki/MirekLight).[setBrightness](../wiki/MirekLight#setbrightness)

#### Defined in

[src/structures/DimmableLight.ts:19](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/DimmableLight.ts#L19)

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

#### Inherited from

[MirekLight](../wiki/MirekLight).[setMirek](../wiki/MirekLight#setmirek)

#### Defined in

[src/structures/MirekLight.ts:24](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/MirekLight.ts#L24)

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

[MirekLight](../wiki/MirekLight).[setName](../wiki/MirekLight#setname)

#### Defined in

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L17)

___

### setXy

▸ **setXy**(`xy`, `duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | `undefined` \| [`XyPoint`](../wiki/XyPoint) |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/XyLight.ts:42](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L42)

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

[MirekLight](../wiki/MirekLight).[timedEffect](../wiki/MirekLight#timedeffect)

#### Defined in

[src/structures/Light.ts:106](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L106)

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

[MirekLight](../wiki/MirekLight).[toggle](../wiki/MirekLight#toggle)

#### Defined in

[src/structures/Light.ts:98](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Light.ts#L98)

___

### xyInRange

▸ **xyInRange**(`xy`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`boolean`

#### Defined in

[src/structures/XyLight.ts:34](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L34)

___

### xyToRange

▸ **xyToRange**(`xy`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/XyLight.ts:38](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/XyLight.ts#L38)
