# Class: Light

Represents a Hue light

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`ApiLight`](../wiki/ApiLight)\>

  ↳ **`Light`**

  ↳↳ [`DimmableLight`](../wiki/DimmableLight)

## Table of contents

### Constructors

- [constructor](../wiki/Light#constructor)

### Properties

- [bridge](../wiki/Light#bridge)
- [capabilities](../wiki/Light#capabilities)
- [data](../wiki/Light#data)
- [extendedType](../wiki/Light#extendedtype)
- [type](../wiki/Light#type)

### Accessors

- [device](../wiki/Light#device)
- [deviceId](../wiki/Light#deviceid)
- [id](../wiki/Light#id)
- [name](../wiki/Light#name)
- [room](../wiki/Light#room)
- [roomId](../wiki/Light#roomid)
- [zones](../wiki/Light#zones)

### Methods

- [\_clone](../wiki/Light#_clone)
- [\_edit](../wiki/Light#_edit)
- [\_patch](../wiki/Light#_patch)
- [\_update](../wiki/Light#_update)
- [addToGroup](../wiki/Light#addtogroup)
- [edit](../wiki/Light#edit)
- [fetch](../wiki/Light#fetch)
- [isCapableOfColor](../wiki/Light#iscapableofcolor)
- [isCapableOfDimming](../wiki/Light#iscapableofdimming)
- [isCapableOfGradient](../wiki/Light#iscapableofgradient)
- [isCapableOfTemperature](../wiki/Light#iscapableoftemperature)
- [isColor](../wiki/Light#iscolor)
- [isDimmable](../wiki/Light#isdimmable)
- [isGradient](../wiki/Light#isgradient)
- [isOn](../wiki/Light#ison)
- [isTemperature](../wiki/Light#istemperature)
- [off](../wiki/Light#off)
- [on](../wiki/Light#on)
- [removeFromGroup](../wiki/Light#removefromgroup)
- [setName](../wiki/Light#setname)
- [state](../wiki/Light#state)
- [toggle](../wiki/Light#toggle)
- [transform](../wiki/Light#transform)
- [transformState](../wiki/Light#transformstate)

## Constructors

### constructor

• **new Light**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L30)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`ExtendedType`](../wiki/Light.ExtendedType) = `LightExtendedType.Normal`

Extended type of the light e.g. color

#### Defined in

[src/structures/Light.ts:26](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L26)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L22)

## Accessors

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Defined in

[src/structures/Light.ts:35](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L35)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Defined in

[src/structures/Light.ts:42](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L42)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Defined in

[src/structures/Light.ts:49](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L49)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Defined in

[src/structures/Light.ts:58](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L58)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L65)

## Methods

### \_clone

▸ **_clone**(): [`Light`](../wiki/Light)

Clones this Base

**`internal`**

#### Returns

[`Light`](../wiki/Light)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L34)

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

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit)

#### Defined in

[src/structures/Light.ts:223](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L223)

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

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L26)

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

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L43)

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

[src/structures/Light.ts:126](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L126)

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

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Light.ts:118](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L118)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Overrides

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch)

#### Defined in

[src/structures/Light.ts:109](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L109)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Defined in

[src/structures/Light.ts:205](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L205)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Defined in

[src/structures/Light.ts:182](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L182)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Defined in

[src/structures/Light.ts:212](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L212)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Defined in

[src/structures/Light.ts:196](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L196)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Defined in

[src/structures/Light.ts:168](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L168)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Defined in

[src/structures/Light.ts:154](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L154)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Defined in

[src/structures/Light.ts:175](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L175)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Defined in

[src/structures/Light.ts:147](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L147)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Defined in

[src/structures/Light.ts:161](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L161)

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

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L94)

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

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L86)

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

[src/structures/Light.ts:137](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L137)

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

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/NamedResource.ts#L19)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`LightStateOptions`](../wiki/LightStateOptions) | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Light.ts:78](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L78)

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

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L102)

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

[src/structures/Light.ts:230](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L230)

___

### transformState

▸ `Static` **transformState**(`bridge`, `resolvable`, `options`): [`ApiLight`](../wiki/ApiLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `resolvable` | [`LightResolvable`](../wiki/Exports#lightresolvable) |
| `options` | [`GradientLightStateOptions`](../wiki/GradientLightStateOptions) |

#### Returns

[`ApiLight`](../wiki/ApiLight)

#### Defined in

[src/structures/Light.ts:236](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Light.ts#L236)
