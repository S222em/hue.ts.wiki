# Class: Light

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`Light`](../wiki/ApiResourceType#light)\>

  ↳ **`Light`**

  ↳↳ [`DimmableLight`](../wiki/DimmableLight)

## Table of contents

### Constructors

- [constructor](../wiki/Light#constructor)

### Properties

- [bridge](../wiki/Light#bridge)
- [capabilities](../wiki/Light#capabilities)
- [data](../wiki/Light#data)
- [type](../wiki/Light#type)

### Accessors

- [id](../wiki/Light#id)
- [identifier](../wiki/Light#identifier)
- [mode](../wiki/Light#mode)
- [name](../wiki/Light#name)

### Methods

- [\_clone](../wiki/Light#_clone)
- [\_patch](../wiki/Light#_patch)
- [\_put](../wiki/Light#_put)
- [\_update](../wiki/Light#_update)
- [edit](../wiki/Light#edit)
- [effect](../wiki/Light#effect)
- [isCapableOf](../wiki/Light#iscapableof)
- [isCapableOfDimming](../wiki/Light#iscapableofdimming)
- [isCapableOfMirek](../wiki/Light#iscapableofmirek)
- [isCapableOfXy](../wiki/Light#iscapableofxy)
- [isCapableOfXys](../wiki/Light#iscapableofxys)
- [isOn](../wiki/Light#ison)
- [isType](../wiki/Light#istype)
- [off](../wiki/Light#off)
- [on](../wiki/Light#on)
- [setName](../wiki/Light#setname)
- [timedEffect](../wiki/Light#timedeffect)
- [toggle](../wiki/Light#toggle)

## Constructors

### constructor

• **new Light**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L48)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities) = `LightCapabilities.None`

#### Defined in

[src/structures/Light.ts:54](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L54)

___

### data

• **data**: [`ApiLightGet`](../wiki/ApiLightGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Light.ts:55](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L55)

## Accessors

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

NamedResource.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L56)

___

### mode

• `get` **mode**(): ``"normal"`` \| ``"streaming"``

#### Returns

``"normal"`` \| ``"streaming"``

#### Defined in

[src/structures/Light.ts:61](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L61)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/112f554/src/structures/NamedResource.ts#L13)

## Methods

### \_clone

▸ **_clone**(): [`Light`](../wiki/Light)

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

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

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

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

[NamedResource](../wiki/NamedResource).[_put](../wiki/NamedResource#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`Light`](../wiki/Light)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiLightGet`](../wiki/ApiLightGet)\> |

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L77)

___

### edit

▸ **edit**(`options`, `_inject?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightEditOptions`](../wiki/LightEditOptions) |
| `_inject?` | [`ApiLightPut`](../wiki/ApiLightPut) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Light.ts:110](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L110)

___

### effect

▸ **effect**(`effect`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `effect` | `undefined` \| ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` |

#### Returns

`Promise`<`void`\>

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

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L65)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Returns

this is DimmableLight \| MirekLight \| XyLight \| XysLight

#### Defined in

[src/structures/Light.ts:74](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L74)

___

### isCapableOfMirek

▸ **isCapableOfMirek**(): this is MirekLight \| XyLight \| XysLight

#### Returns

this is MirekLight \| XyLight \| XysLight

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L78)

___

### isCapableOfXy

▸ **isCapableOfXy**(): this is XyLight \| XysLight

#### Returns

this is XyLight \| XysLight

#### Defined in

[src/structures/Light.ts:82](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L82)

___

### isCapableOfXys

▸ **isCapableOfXys**(): this is XysLight

#### Returns

this is XysLight

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L86)

___

### isOn

▸ **isOn**(): `boolean`

#### Returns

`boolean`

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

[NamedResource](../wiki/NamedResource).[isType](../wiki/NamedResource#istype)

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

#### Defined in

[src/structures/Light.ts:90](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L90)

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

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname)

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

#### Defined in

[src/structures/Light.ts:98](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L98)
