# Class: Light

## Hierarchy

- `ArcheTypeResource`<[`Light`](../wiki/ResourceType#light)\>

  ↳ **`Light`**

## Table of contents

### Constructors

- [constructor](../wiki/Light#constructor)

### Properties

- [data](../wiki/Light#data)
- [hue](../wiki/Light#hue)
- [type](../wiki/Light#type)

### Accessors

- [archeType](../wiki/Light#archetype)
- [brightness](../wiki/Light#brightness)
- [color](../wiki/Light#color)
- [colorTemperature](../wiki/Light#colortemperature)
- [gamut](../wiki/Light#gamut)
- [gradient](../wiki/Light#gradient)
- [id](../wiki/Light#id)
- [identifier](../wiki/Light#identifier)
- [manager](../wiki/Light#manager)
- [maxColorTemperature](../wiki/Light#maxcolortemperature)
- [maxGamutBlue](../wiki/Light#maxgamutblue)
- [maxGamutGreen](../wiki/Light#maxgamutgreen)
- [maxGamutRed](../wiki/Light#maxgamutred)
- [minBrightnessLevel](../wiki/Light#minbrightnesslevel)
- [minColorTemperature](../wiki/Light#mincolortemperature)
- [mode](../wiki/Light#mode)
- [name](../wiki/Light#name)

### Methods

- [\_clone](../wiki/Light#_clone)
- [\_patch](../wiki/Light#_patch)
- [\_update](../wiki/Light#_update)
- [colorInRange](../wiki/Light#colorinrange)
- [colorToRange](../wiki/Light#colortorange)
- [edit](../wiki/Light#edit)
- [effect](../wiki/Light#effect)
- [isCapableOfColor](../wiki/Light#iscapableofcolor)
- [isCapableOfColorTemperature](../wiki/Light#iscapableofcolortemperature)
- [isCapableOfDimming](../wiki/Light#iscapableofdimming)
- [isCapableOfGradient](../wiki/Light#iscapableofgradient)
- [isOn](../wiki/Light#ison)
- [isType](../wiki/Light#istype)
- [off](../wiki/Light#off)
- [on](../wiki/Light#on)
- [setArcheType](../wiki/Light#setarchetype)
- [setBrightness](../wiki/Light#setbrightness)
- [setColor](../wiki/Light#setcolor)
- [setGradient](../wiki/Light#setgradient)
- [setMirek](../wiki/Light#setmirek)
- [setName](../wiki/Light#setname)
- [timedEffect](../wiki/Light#timedeffect)
- [toggle](../wiki/Light#toggle)

## Constructors

### constructor

• **new Light**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Hue`](../wiki/Hue) |
| `data` | `LightGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  } |

#### Inherited from

ArcheTypeResource<ResourceType.Light\>.constructor

#### Defined in

[src/structures/ArcheTypeResource.ts:15](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/ArcheTypeResource.ts#L15)

## Properties

### data

• **data**: `LightGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  }

#### Inherited from

ArcheTypeResource.data

#### Defined in

[src/structures/ArcheTypeResource.ts:13](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/ArcheTypeResource.ts#L13)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

ArcheTypeResource.hue

#### Defined in

[src/structures/Resource.ts:51](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L51)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Light`

#### Overrides

ArcheTypeResource.type

#### Defined in

[src/structures/Light.ts:76](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L76)

## Accessors

### archeType

• `get` **archeType**(): [`ArcheType`](../wiki/ArcheType)

#### Returns

[`ArcheType`](../wiki/ArcheType)

#### Inherited from

ArcheTypeResource.archeType

#### Defined in

[src/structures/ArcheTypeResource.ts:20](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/ArcheTypeResource.ts#L20)

___

### brightness

• `get` **brightness**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L86)

___

### color

• `get` **color**(): `undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Returns

`undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/Light.ts:106](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L106)

___

### colorTemperature

• `get` **colorTemperature**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L94)

___

### gamut

• `get` **gamut**(): `undefined` \| [`Gamut`](../wiki/Gamut)

#### Returns

`undefined` \| [`Gamut`](../wiki/Gamut)

#### Defined in

[src/structures/Light.ts:130](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L130)

___

### gradient

• `get` **gradient**(): `undefined` \| [`XyPoint`](../wiki/XyPoint)[]

#### Returns

`undefined` \| [`XyPoint`](../wiki/XyPoint)[]

#### Defined in

[src/structures/Light.ts:136](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L136)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

ArcheTypeResource.id

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L56)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Inherited from

ArcheTypeResource.identifier

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L60)

___

### manager

• `get` **manager**(): [`LightManager`](../wiki/LightManager)

#### Returns

[`LightManager`](../wiki/LightManager)

#### Overrides

ArcheTypeResource.manager

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L78)

___

### maxColorTemperature

• `get` **maxColorTemperature**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L102)

___

### maxGamutBlue

• `get` **maxGamutBlue**(): `undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Returns

`undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/Light.ts:124](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L124)

___

### maxGamutGreen

• `get` **maxGamutGreen**(): `undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Returns

`undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/Light.ts:118](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L118)

___

### maxGamutRed

• `get` **maxGamutRed**(): `undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Returns

`undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/Light.ts:112](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L112)

___

### minBrightnessLevel

• `get` **minBrightnessLevel**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/Light.ts:90](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L90)

___

### minColorTemperature

• `get` **minColorTemperature**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/Light.ts:98](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L98)

___

### mode

• `get` **mode**(): [`LightMode`](../wiki/LightMode)

#### Returns

[`LightMode`](../wiki/LightMode)

#### Defined in

[src/structures/Light.ts:140](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L140)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

ArcheTypeResource.name

#### Defined in

[src/structures/NamedResource.ts:20](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L20)

## Methods

### \_clone

▸ **_clone**(): [`Light`](../wiki/Light)

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

ArcheTypeResource.\_clone

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L77)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`LightGet`\> |

#### Returns

`void`

#### Inherited from

ArcheTypeResource.\_patch

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`Light`](../wiki/Light)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`LightGet`\> |

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

ArcheTypeResource.\_update

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L81)

___

### colorInRange

▸ **colorInRange**(`color`): `undefined` \| `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `color` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`undefined` \| `boolean`

#### Defined in

[src/structures/Light.ts:172](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L172)

___

### colorToRange

▸ **colorToRange**(`color`): `undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `color` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`undefined` \| [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/Light.ts:176](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L176)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightEditOptions`](../wiki/LightEditOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

ArcheTypeResource.edit

#### Defined in

[src/structures/Light.ts:188](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L188)

___

### effect

▸ **effect**(`effect`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `effect` | `undefined` \| [`LightEffect`](../wiki/LightEffect) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:156](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L156)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is Light & LightIsCapableOfColor

#### Returns

this is Light & LightIsCapableOfColor

#### Defined in

[src/structures/Light.ts:200](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L200)

___

### isCapableOfColorTemperature

▸ **isCapableOfColorTemperature**(): this is Light & LightIsCapableOfColorTemperature

#### Returns

this is Light & LightIsCapableOfColorTemperature

#### Defined in

[src/structures/Light.ts:196](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L196)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is Light & LightIsCapableOfDimming

#### Returns

this is Light & LightIsCapableOfDimming

#### Defined in

[src/structures/Light.ts:192](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L192)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is Light & LightIsCapableOfGradient

#### Returns

this is Light & LightIsCapableOfGradient

#### Defined in

[src/structures/Light.ts:204](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L204)

___

### isOn

▸ **isOn**(): `boolean`

#### Returns

`boolean`

#### Defined in

[src/structures/Light.ts:82](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L82)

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

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Resource.ts#L69)

___

### off

▸ **off**(`duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:148](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L148)

___

### on

▸ **on**(`duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:144](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L144)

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

[src/structures/ArcheTypeResource.ts:24](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/ArcheTypeResource.ts#L24)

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

#### Defined in

[src/structures/Light.ts:164](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L164)

___

### setColor

▸ **setColor**(`color`, `duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `color` | `undefined` \| [`XyPoint`](../wiki/XyPoint) |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:180](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L180)

___

### setGradient

▸ **setGradient**(`gradient`, `duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `gradient` | `undefined` \| [`XyPoint`](../wiki/XyPoint)[] |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:184](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L184)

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

[src/structures/Light.ts:168](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L168)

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

[src/structures/NamedResource.ts:28](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/NamedResource.ts#L28)

___

### timedEffect

▸ **timedEffect**(`timedEffects`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `timedEffects` | `undefined` \| { `duration?`: `number` ; `effect?`: [`LightTimedEffect`](../wiki/LightTimedEffect)  } |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:160](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L160)

___

### toggle

▸ **toggle**(`duration?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:152](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L152)
