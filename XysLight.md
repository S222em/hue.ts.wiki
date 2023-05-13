# Class: XysLight

## Hierarchy

- [`XyLight`](../wiki/XyLight)

  ↳ **`XysLight`**

## Table of contents

### Constructors

- [constructor](../wiki/XysLight#constructor)

### Properties

- [bridge](../wiki/XysLight#bridge)
- [capabilities](../wiki/XysLight#capabilities)
- [data](../wiki/XysLight#data)
- [type](../wiki/XysLight#type)

### Accessors

- [brightness](../wiki/XysLight#brightness)
- [gamut](../wiki/XysLight#gamut)
- [id](../wiki/XysLight#id)
- [identifier](../wiki/XysLight#identifier)
- [maxGamutBlue](../wiki/XysLight#maxgamutblue)
- [maxGamutGreen](../wiki/XysLight#maxgamutgreen)
- [maxGamutRed](../wiki/XysLight#maxgamutred)
- [maxMirek](../wiki/XysLight#maxmirek)
- [minBrightnessLevel](../wiki/XysLight#minbrightnesslevel)
- [minMirek](../wiki/XysLight#minmirek)
- [mirek](../wiki/XysLight#mirek)
- [mode](../wiki/XysLight#mode)
- [name](../wiki/XysLight#name)
- [xy](../wiki/XysLight#xy)
- [xys](../wiki/XysLight#xys)

### Methods

- [\_clone](../wiki/XysLight#_clone)
- [\_patch](../wiki/XysLight#_patch)
- [\_put](../wiki/XysLight#_put)
- [\_update](../wiki/XysLight#_update)
- [edit](../wiki/XysLight#edit)
- [effect](../wiki/XysLight#effect)
- [isCapableOf](../wiki/XysLight#iscapableof)
- [isCapableOfDimming](../wiki/XysLight#iscapableofdimming)
- [isCapableOfMirek](../wiki/XysLight#iscapableofmirek)
- [isCapableOfXy](../wiki/XysLight#iscapableofxy)
- [isCapableOfXys](../wiki/XysLight#iscapableofxys)
- [isOn](../wiki/XysLight#ison)
- [isType](../wiki/XysLight#istype)
- [off](../wiki/XysLight#off)
- [on](../wiki/XysLight#on)
- [setBrightness](../wiki/XysLight#setbrightness)
- [setMirek](../wiki/XysLight#setmirek)
- [setName](../wiki/XysLight#setname)
- [setXy](../wiki/XysLight#setxy)
- [setXys](../wiki/XysLight#setxys)
- [timedEffect](../wiki/XysLight#timedeffect)
- [toggle](../wiki/XysLight#toggle)
- [xyInRange](../wiki/XysLight#xyinrange)
- [xyToRange](../wiki/XysLight#xytorange)

## Constructors

### constructor

• **new XysLight**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[XyLight](../wiki/XyLight).[constructor](../wiki/XyLight#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[XyLight](../wiki/XyLight).[bridge](../wiki/XyLight#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L48)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities) = `LightCapabilities.Xys`

#### Overrides

[XyLight](../wiki/XyLight).[capabilities](../wiki/XyLight#capabilities)

#### Defined in

[src/structures/XysLight.ts:11](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XysLight.ts#L11)

___

### data

• **data**: [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[XyLight](../wiki/XyLight).[data](../wiki/XyLight#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

#### Inherited from

[XyLight](../wiki/XyLight).[type](../wiki/XyLight#type)

#### Defined in

[src/structures/Light.ts:55](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L55)

## Accessors

### brightness

• `get` **brightness**(): `number`

#### Returns

`number`

#### Inherited from

XyLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:11](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/DimmableLight.ts#L11)

___

### gamut

• `get` **gamut**(): [`Gamut`](../wiki/Gamut)

#### Returns

[`Gamut`](../wiki/Gamut)

#### Inherited from

XyLight.gamut

#### Defined in

[src/structures/XyLight.ts:30](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L30)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

XyLight.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

XyLight.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L56)

___

### maxGamutBlue

• `get` **maxGamutBlue**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Inherited from

XyLight.maxGamutBlue

#### Defined in

[src/structures/XyLight.ts:26](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L26)

___

### maxGamutGreen

• `get` **maxGamutGreen**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Inherited from

XyLight.maxGamutGreen

#### Defined in

[src/structures/XyLight.ts:22](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L22)

___

### maxGamutRed

• `get` **maxGamutRed**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Inherited from

XyLight.maxGamutRed

#### Defined in

[src/structures/XyLight.ts:18](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L18)

___

### maxMirek

• `get` **maxMirek**(): `number`

#### Returns

`number`

#### Inherited from

XyLight.maxMirek

#### Defined in

[src/structures/MirekLight.ts:20](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/MirekLight.ts#L20)

___

### minBrightnessLevel

• `get` **minBrightnessLevel**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Inherited from

XyLight.minBrightnessLevel

#### Defined in

[src/structures/DimmableLight.ts:15](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/DimmableLight.ts#L15)

___

### minMirek

• `get` **minMirek**(): `number`

#### Returns

`number`

#### Inherited from

XyLight.minMirek

#### Defined in

[src/structures/MirekLight.ts:16](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/MirekLight.ts#L16)

___

### mirek

• `get` **mirek**(): `number`

#### Returns

`number`

#### Inherited from

XyLight.mirek

#### Defined in

[src/structures/MirekLight.ts:12](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/MirekLight.ts#L12)

___

### mode

• `get` **mode**(): ``"normal"`` \| ``"streaming"``

#### Returns

``"normal"`` \| ``"streaming"``

#### Inherited from

XyLight.mode

#### Defined in

[src/structures/Light.ts:61](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L61)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

XyLight.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/NamedResource.ts#L13)

___

### xy

• `get` **xy**(): [`XyPoint`](../wiki/XyPoint)

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Inherited from

XyLight.xy

#### Defined in

[src/structures/XyLight.ts:14](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L14)

___

### xys

• `get` **xys**(): [`XyPoint`](../wiki/XyPoint)[]

#### Returns

[`XyPoint`](../wiki/XyPoint)[]

#### Defined in

[src/structures/XysLight.ts:13](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XysLight.ts#L13)

## Methods

### \_clone

▸ **_clone**(): [`XysLight`](../wiki/XysLight)

#### Returns

[`XysLight`](../wiki/XysLight)

#### Inherited from

[XyLight](../wiki/XyLight).[_clone](../wiki/XyLight#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L73)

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

[XyLight](../wiki/XyLight).[_patch](../wiki/XyLight#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L69)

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

[XyLight](../wiki/XyLight).[_put](../wiki/XyLight#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`XysLight`](../wiki/XysLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiLightGet`](../wiki/ApiLightGet)\> |

#### Returns

[`XysLight`](../wiki/XysLight)

#### Inherited from

[XyLight](../wiki/XyLight).[_update](../wiki/XyLight#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`, `_inject?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`XysLightEditOptions`](../wiki/XysLightEditOptions) |
| `_inject?` | [`ApiLightPut`](../wiki/ApiLightPut) |

#### Returns

`Promise`<`void`\>

#### Overrides

[XyLight](../wiki/XyLight).[edit](../wiki/XyLight#edit)

#### Defined in

[src/structures/XysLight.ts:21](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XysLight.ts#L21)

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

[XyLight](../wiki/XyLight).[effect](../wiki/XyLight#effect)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L102)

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

[XyLight](../wiki/XyLight).[isCapableOf](../wiki/XyLight#iscapableof)

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L65)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Returns

this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Inherited from

[XyLight](../wiki/XyLight).[isCapableOfDimming](../wiki/XyLight#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:74](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L74)

___

### isCapableOfMirek

▸ **isCapableOfMirek**(): this is MirekLight \| XyLight \| XysLight

#### Returns

this is MirekLight \| XyLight \| XysLight

#### Inherited from

[XyLight](../wiki/XyLight).[isCapableOfMirek](../wiki/XyLight#iscapableofmirek)

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L78)

___

### isCapableOfXy

▸ **isCapableOfXy**(): this is XyLight \| XysLight

#### Returns

this is XyLight \| XysLight

#### Inherited from

[XyLight](../wiki/XyLight).[isCapableOfXy](../wiki/XyLight#iscapableofxy)

#### Defined in

[src/structures/Light.ts:82](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L82)

___

### isCapableOfXys

▸ **isCapableOfXys**(): this is XysLight

#### Returns

this is XysLight

#### Inherited from

[XyLight](../wiki/XyLight).[isCapableOfXys](../wiki/XyLight#iscapableofxys)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L86)

___

### isOn

▸ **isOn**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[XyLight](../wiki/XyLight).[isOn](../wiki/XyLight#ison)

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L57)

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

[XyLight](../wiki/XyLight).[isType](../wiki/XyLight#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Resource.ts#L65)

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

[XyLight](../wiki/XyLight).[off](../wiki/XyLight#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L94)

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

[XyLight](../wiki/XyLight).[on](../wiki/XyLight#on)

#### Defined in

[src/structures/Light.ts:90](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L90)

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

[XyLight](../wiki/XyLight).[setBrightness](../wiki/XyLight#setbrightness)

#### Defined in

[src/structures/DimmableLight.ts:19](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/DimmableLight.ts#L19)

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

[XyLight](../wiki/XyLight).[setMirek](../wiki/XyLight#setmirek)

#### Defined in

[src/structures/MirekLight.ts:24](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/MirekLight.ts#L24)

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

[XyLight](../wiki/XyLight).[setName](../wiki/XyLight#setname)

#### Defined in

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/NamedResource.ts#L17)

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

#### Inherited from

[XyLight](../wiki/XyLight).[setXy](../wiki/XyLight#setxy)

#### Defined in

[src/structures/XyLight.ts:42](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L42)

___

### setXys

▸ **setXys**(`xys`, `duration`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `xys` | [`XyPoint`](../wiki/XyPoint)[] |
| `duration` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/XysLight.ts:17](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XysLight.ts#L17)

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

[XyLight](../wiki/XyLight).[timedEffect](../wiki/XyLight#timedeffect)

#### Defined in

[src/structures/Light.ts:106](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L106)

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

[XyLight](../wiki/XyLight).[toggle](../wiki/XyLight#toggle)

#### Defined in

[src/structures/Light.ts:98](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L98)

___

### xyInRange

▸ **xyInRange**(`xy`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`boolean`

#### Inherited from

[XyLight](../wiki/XyLight).[xyInRange](../wiki/XyLight#xyinrange)

#### Defined in

[src/structures/XyLight.ts:34](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L34)

___

### xyToRange

▸ **xyToRange**(`xy`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Inherited from

[XyLight](../wiki/XyLight).[xyToRange](../wiki/XyLight#xytorange)

#### Defined in

[src/structures/XyLight.ts:38](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/XyLight.ts#L38)
