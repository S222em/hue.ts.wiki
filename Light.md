# Class: Light

Represents a Hue light

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`ApiLight`](../wiki/ApiLight)\>

  ↳ **`Light`**

  ↳↳ [`DimmableLight`](../wiki/DimmableLight)

## Table of contents

### Constructors

- [constructor](../wiki/Light#constructor-1)

### Properties

- [bridge](../wiki/Light#bridge-1)
- [capabilities](../wiki/Light#capabilities-1)
- [data](../wiki/Light#data-1)
- [extendedType](../wiki/Light#extendedtype-1)
- [type](../wiki/Light#type-1)

### Accessors

- [device](../wiki/Light#device-1)
- [deviceId](../wiki/Light#deviceid-1)
- [id](../wiki/Light#id-1)
- [name](../wiki/Light#name-1)
- [room](../wiki/Light#room-1)
- [roomId](../wiki/Light#roomid-1)
- [zones](../wiki/Light#zones-1)

### Methods

- [\_clone](../wiki/Light#_clone-1)
- [\_edit](../wiki/Light#_edit-1)
- [\_patch](../wiki/Light#_patch-1)
- [\_update](../wiki/Light#_update-1)
- [addToGroup](../wiki/Light#addtogroup-1)
- [edit](../wiki/Light#edit-1)
- [fetch](../wiki/Light#fetch-1)
- [isCapableOfColor](../wiki/Light#iscapableofcolor-1)
- [isCapableOfDimming](../wiki/Light#iscapableofdimming-1)
- [isCapableOfGradient](../wiki/Light#iscapableofgradient-1)
- [isCapableOfTemperature](../wiki/Light#iscapableoftemperature-1)
- [isColor](../wiki/Light#iscolor-1)
- [isDimmable](../wiki/Light#isdimmable-1)
- [isGradient](../wiki/Light#isgradient-1)
- [isOn](../wiki/Light#ison-1)
- [isTemperature](../wiki/Light#istemperature-1)
- [off](../wiki/Light#off-1)
- [on](../wiki/Light#on-1)
- [removeFromGroup](../wiki/Light#removefromgroup-1)
- [setName](../wiki/Light#setname-1)
- [state](../wiki/Light#state-1)
- [toggle](../wiki/Light#toggle-1)
- [transform](../wiki/Light#transform-1)
- [transformState](../wiki/Light#transformstate-1)

## Constructors

### constructor

• **new Light**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Defined in

[src/structures/Light.ts:52](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L52)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`LightExtendedType`](../wiki/LightExtendedType) = `LightExtendedType.Normal`

Extended type of the light e.g. color

#### Defined in

[src/structures/Light.ts:48](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L48)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type-1)

#### Defined in

[src/structures/Light.ts:44](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L44)

## Accessors

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L57)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Defined in

[src/structures/Light.ts:64](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L64)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Defined in

[src/structures/Light.ts:71](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L71)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Defined in

[src/structures/Light.ts:80](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L80)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Defined in

[src/structures/Light.ts:87](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L87)

## Methods

### \_clone

▸ **_clone**(): [`Light`](../wiki/Light)

Clones this Base

**`internal`**

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` **_edit**(`data`, `transitionOptions?`): `Promise`<`void`\>

Edits this group with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiLight`](../wiki/ApiLight) |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit-1)

#### Defined in

[src/structures/Light.ts:245](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L245)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`ApiLight`](../wiki/ApiLight) | Data to patch |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`Light`](../wiki/Light)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L43)

___

### addToGroup

▸ **addToGroup**(`resolvable`): `Promise`<`void`\>

Adds this light to a group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Room`](../wiki/Room) \| [`Zone`](../wiki/Zone) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:148](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L148)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this light with new data e.g. new name

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightOptions`](../wiki/LightOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit-1)

#### Defined in

[src/structures/Light.ts:140](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L140)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Overrides

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch-1)

#### Defined in

[src/structures/Light.ts:131](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L131)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Defined in

[src/structures/Light.ts:227](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L227)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Defined in

[src/structures/Light.ts:204](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L204)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Defined in

[src/structures/Light.ts:234](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L234)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Defined in

[src/structures/Light.ts:218](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L218)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Defined in

[src/structures/Light.ts:190](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L190)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Defined in

[src/structures/Light.ts:176](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L176)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Defined in

[src/structures/Light.ts:197](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L197)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Defined in

[src/structures/Light.ts:169](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L169)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Defined in

[src/structures/Light.ts:183](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L183)

___

### off

▸ **off**(`transitionOptions?`): `Promise`<`void`\>

Edits the on state of all lights to false

#### Parameters

| Name | Type |
| :------ | :------ |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:116](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L116)

___

### on

▸ **on**(`transitionOptions?`): `Promise`<`void`\>

Edits the on state of all lights to true

#### Parameters

| Name | Type |
| :------ | :------ |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:108](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L108)

___

### removeFromGroup

▸ **removeFromGroup**(`resolvable`): `Promise`<`void`\>

Removes this light from a group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`Room`](../wiki/Room) \| [`Zone`](../wiki/Zone) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:159](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L159)

___

### setName

▸ **setName**(`name`): `Promise`<`void`\>

Edits the name of this resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname-1)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/NamedResource.ts#L19)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | `Pick`<[`LightStateOptions`](../wiki/LightStateOptions), ``"on"``\> | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:100](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L100)

___

### toggle

▸ **toggle**(`transitionOptions?`): `Promise`<`void`\>

Toggles the on state of all lights

#### Parameters

| Name | Type |
| :------ | :------ |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:124](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L124)

___

### transform

▸ `Static` **transform**(`options`): [`ApiLight`](../wiki/ApiLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightOptions`](../wiki/LightOptions) |

#### Returns

[`ApiLight`](../wiki/ApiLight)

#### Defined in

[src/structures/Light.ts:252](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L252)

___

### transformState

▸ `Static` **transformState**(`bridge`, `resolvable`, `options`): [`ApiLight`](../wiki/ApiLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `resolvable` | [`LightResolvable`](../wiki/Exports#lightresolvable-1) |
| `options` | [`LightStateOptions`](../wiki/LightStateOptions) |

#### Returns

[`ApiLight`](../wiki/ApiLight)

#### Defined in

[src/structures/Light.ts:258](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Light.ts#L258)
