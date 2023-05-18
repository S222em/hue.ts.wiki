# Class: DimmableLight

## Hierarchy

- [`Light`](../wiki/Light)

  ↳ **`DimmableLight`**

  ↳↳ [`MirekLight`](../wiki/MirekLight)

## Table of contents

### Constructors

- [constructor](../wiki/DimmableLight#constructor)

### Properties

- [bridge](../wiki/DimmableLight#bridge)
- [capabilities](../wiki/DimmableLight#capabilities)
- [data](../wiki/DimmableLight#data)
- [type](../wiki/DimmableLight#type)

### Accessors

- [brightness](../wiki/DimmableLight#brightness)
- [id](../wiki/DimmableLight#id)
- [identifier](../wiki/DimmableLight#identifier)
- [minBrightnessLevel](../wiki/DimmableLight#minbrightnesslevel)
- [mode](../wiki/DimmableLight#mode)
- [name](../wiki/DimmableLight#name)

### Methods

- [\_clone](../wiki/DimmableLight#_clone)
- [\_patch](../wiki/DimmableLight#_patch)
- [\_put](../wiki/DimmableLight#_put)
- [\_update](../wiki/DimmableLight#_update)
- [edit](../wiki/DimmableLight#edit)
- [effect](../wiki/DimmableLight#effect)
- [isCapableOf](../wiki/DimmableLight#iscapableof)
- [isCapableOfDimming](../wiki/DimmableLight#iscapableofdimming)
- [isCapableOfMirek](../wiki/DimmableLight#iscapableofmirek)
- [isCapableOfXy](../wiki/DimmableLight#iscapableofxy)
- [isCapableOfXys](../wiki/DimmableLight#iscapableofxys)
- [isOn](../wiki/DimmableLight#ison)
- [isType](../wiki/DimmableLight#istype)
- [off](../wiki/DimmableLight#off)
- [on](../wiki/DimmableLight#on)
- [setBrightness](../wiki/DimmableLight#setbrightness)
- [setName](../wiki/DimmableLight#setname)
- [timedEffect](../wiki/DimmableLight#timedeffect)
- [toggle](../wiki/DimmableLight#toggle)

## Constructors

### constructor

• **new DimmableLight**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[Light](../wiki/Light).[constructor](../wiki/Light#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[Light](../wiki/Light).[bridge](../wiki/Light#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L48)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities) = `LightCapabilities.Dimming`

#### Overrides

[Light](../wiki/Light).[capabilities](../wiki/Light#capabilities)

#### Defined in

[src/structures/DimmableLight.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/structures/DimmableLight.ts#L9)

___

### data

• **data**: [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[Light](../wiki/Light).[data](../wiki/Light#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

#### Inherited from

[Light](../wiki/Light).[type](../wiki/Light#type)

#### Defined in

[src/structures/Light.ts:55](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L55)

## Accessors

### brightness

• `get` **brightness**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/DimmableLight.ts:11](https://github.com/S222em/hue.ts/blob/112f554/src/structures/DimmableLight.ts#L11)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

Light.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

Light.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L56)

___

### minBrightnessLevel

• `get` **minBrightnessLevel**(): `undefined` \| `number`

#### Returns

`undefined` \| `number`

#### Defined in

[src/structures/DimmableLight.ts:15](https://github.com/S222em/hue.ts/blob/112f554/src/structures/DimmableLight.ts#L15)

___

### mode

• `get` **mode**(): ``"normal"`` \| ``"streaming"``

#### Returns

``"normal"`` \| ``"streaming"``

#### Inherited from

Light.mode

#### Defined in

[src/structures/Light.ts:61](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L61)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

Light.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L13)

## Methods

### \_clone

▸ **_clone**(): [`DimmableLight`](../wiki/DimmableLight)

#### Returns

[`DimmableLight`](../wiki/DimmableLight)

#### Inherited from

[Light](../wiki/Light).[_clone](../wiki/Light#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L73)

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

[Light](../wiki/Light).[_patch](../wiki/Light#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L69)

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

[Light](../wiki/Light).[_put](../wiki/Light#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`DimmableLight`](../wiki/DimmableLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiLightGet`](../wiki/ApiLightGet)\> |

#### Returns

[`DimmableLight`](../wiki/DimmableLight)

#### Inherited from

[Light](../wiki/Light).[_update](../wiki/Light#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`, `_inject?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`DimmableLightEditOptions`](../wiki/DimmableLightEditOptions) |
| `_inject?` | [`ApiLightPut`](../wiki/ApiLightPut) |

#### Returns

`Promise`<`void`\>

#### Overrides

[Light](../wiki/Light).[edit](../wiki/Light#edit)

#### Defined in

[src/structures/DimmableLight.ts:23](https://github.com/S222em/hue.ts/blob/112f554/src/structures/DimmableLight.ts#L23)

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

[Light](../wiki/Light).[effect](../wiki/Light#effect)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L102)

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

[Light](../wiki/Light).[isCapableOf](../wiki/Light#iscapableof)

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L65)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Returns

this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfDimming](../wiki/Light#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:74](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L74)

___

### isCapableOfMirek

▸ **isCapableOfMirek**(): this is MirekLight \| XyLight \| XysLight

#### Returns

this is MirekLight \| XyLight \| XysLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfMirek](../wiki/Light#iscapableofmirek)

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L78)

___

### isCapableOfXy

▸ **isCapableOfXy**(): this is XyLight \| XysLight

#### Returns

this is XyLight \| XysLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfXy](../wiki/Light#iscapableofxy)

#### Defined in

[src/structures/Light.ts:82](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L82)

___

### isCapableOfXys

▸ **isCapableOfXys**(): this is XysLight

#### Returns

this is XysLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfXys](../wiki/Light#iscapableofxys)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L86)

___

### isOn

▸ **isOn**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[Light](../wiki/Light).[isOn](../wiki/Light#ison)

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L57)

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

[Light](../wiki/Light).[isType](../wiki/Light#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L65)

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

[Light](../wiki/Light).[off](../wiki/Light#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L94)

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

[Light](../wiki/Light).[on](../wiki/Light#on)

#### Defined in

[src/structures/Light.ts:90](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L90)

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

[src/structures/DimmableLight.ts:19](https://github.com/S222em/hue.ts/blob/112f554/src/structures/DimmableLight.ts#L19)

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

[Light](../wiki/Light).[setName](../wiki/Light#setname)

#### Defined in

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L17)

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

[Light](../wiki/Light).[timedEffect](../wiki/Light#timedeffect)

#### Defined in

[src/structures/Light.ts:106](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L106)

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

[Light](../wiki/Light).[toggle](../wiki/Light#toggle)

#### Defined in

[src/structures/Light.ts:98](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L98)
