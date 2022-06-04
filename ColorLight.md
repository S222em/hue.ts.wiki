# Class: ColorLight

Represents a Hue light capable of displaying color

## Hierarchy

- [`TemperatureLight`](../wiki/TemperatureLight)

  ↳ **`ColorLight`**

  ↳↳ [`GradientLight`](../wiki/GradientLight)

## Table of contents

### Constructors

- [constructor](../wiki/ColorLight#constructor)

### Properties

- [bridge](../wiki/ColorLight#bridge)
- [capabilities](../wiki/ColorLight#capabilities)
- [colorResolver](../wiki/ColorLight#colorresolver)
- [data](../wiki/ColorLight#data)
- [extendedType](../wiki/ColorLight#extendedtype-1)
- [type](../wiki/ColorLight#type)

### Accessors

- [brightness](../wiki/ColorLight#brightness)
- [color](../wiki/ColorLight#color)
- [device](../wiki/ColorLight#device)
- [deviceId](../wiki/ColorLight#deviceid)
- [id](../wiki/ColorLight#id)
- [name](../wiki/ColorLight#name)
- [room](../wiki/ColorLight#room)
- [roomId](../wiki/ColorLight#roomid)
- [temperature](../wiki/ColorLight#temperature)
- [zones](../wiki/ColorLight#zones)

### Methods

- [\_clone](../wiki/ColorLight#_clone)
- [\_edit](../wiki/ColorLight#_edit)
- [\_patch](../wiki/ColorLight#_patch)
- [\_update](../wiki/ColorLight#_update)
- [addToGroup](../wiki/ColorLight#addtogroup)
- [edit](../wiki/ColorLight#edit)
- [fetch](../wiki/ColorLight#fetch)
- [isCapableOfColor](../wiki/ColorLight#iscapableofcolor)
- [isCapableOfDimming](../wiki/ColorLight#iscapableofdimming)
- [isCapableOfGradient](../wiki/ColorLight#iscapableofgradient)
- [isCapableOfTemperature](../wiki/ColorLight#iscapableoftemperature)
- [isColor](../wiki/ColorLight#iscolor)
- [isDimmable](../wiki/ColorLight#isdimmable)
- [isGradient](../wiki/ColorLight#isgradient)
- [isOn](../wiki/ColorLight#ison)
- [isTemperature](../wiki/ColorLight#istemperature)
- [off](../wiki/ColorLight#off)
- [on](../wiki/ColorLight#on)
- [removeFromGroup](../wiki/ColorLight#removefromgroup)
- [setBrightness](../wiki/ColorLight#setbrightness)
- [setColor](../wiki/ColorLight#setcolor)
- [setName](../wiki/ColorLight#setname)
- [setTemperature](../wiki/ColorLight#settemperature)
- [state](../wiki/ColorLight#state)
- [toggle](../wiki/ColorLight#toggle)
- [transform](../wiki/ColorLight#transform)
- [transformState](../wiki/ColorLight#transformstate)

## Constructors

### constructor

• **new ColorLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[constructor](../wiki/TemperatureLight#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[bridge](../wiki/TemperatureLight#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[capabilities](../wiki/TemperatureLight#capabilities)

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L30)

___

### colorResolver

• **colorResolver**: [`ColorResolver`](../wiki/ColorResolver)

Resolves colors between hex, rgb and xy format

#### Defined in

[src/structures/ColorLight.ts:14](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/ColorLight.ts#L14)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[data](../wiki/TemperatureLight#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`ExtendedType`](../wiki/Light.ExtendedType) = `Light.ExtendedType.Color`

Extended type of the light e.g. color

#### Overrides

[TemperatureLight](../wiki/TemperatureLight).[extendedType](../wiki/TemperatureLight#extendedtype-1)

#### Defined in

[src/structures/ColorLight.ts:10](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/ColorLight.ts#L10)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[type](../wiki/TemperatureLight#type)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L22)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Inherited from

TemperatureLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/DimmableLight.ts#L13)

___

### color

• `get` **color**(): `string`

Current color

#### Returns

`string`

#### Defined in

[src/structures/ColorLight.ts:19](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/ColorLight.ts#L19)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

TemperatureLight.device

#### Defined in

[src/structures/Light.ts:35](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L35)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

TemperatureLight.deviceId

#### Defined in

[src/structures/Light.ts:42](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L42)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

TemperatureLight.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

TemperatureLight.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

TemperatureLight.room

#### Defined in

[src/structures/Light.ts:49](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L49)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

TemperatureLight.roomId

#### Defined in

[src/structures/Light.ts:58](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L58)

___

### temperature

• `get` **temperature**(): `number`

The current temperature

#### Returns

`number`

#### Inherited from

TemperatureLight.temperature

#### Defined in

[src/structures/TemperatureLight.ts:14](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/TemperatureLight.ts#L14)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

TemperatureLight.zones

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L65)

## Methods

### \_clone

▸ **_clone**(): [`ColorLight`](../wiki/ColorLight)

Clones this Base

**`internal`**

#### Returns

[`ColorLight`](../wiki/ColorLight)

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[_clone](../wiki/TemperatureLight#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Base.ts#L34)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[_edit](../wiki/TemperatureLight#_edit)

#### Defined in

[src/structures/Light.ts:223](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L223)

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

[TemperatureLight](../wiki/TemperatureLight).[_patch](../wiki/TemperatureLight#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`ColorLight`](../wiki/ColorLight)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`ColorLight`](../wiki/ColorLight)

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[_update](../wiki/TemperatureLight#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Base.ts#L43)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[addToGroup](../wiki/TemperatureLight#addtogroup)

#### Defined in

[src/structures/Light.ts:126](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L126)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[edit](../wiki/TemperatureLight#edit)

#### Defined in

[src/structures/Light.ts:118](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L118)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[fetch](../wiki/TemperatureLight#fetch)

#### Defined in

[src/structures/Light.ts:109](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L109)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is GradientLight \| ColorLight

Whether the light can display color

#### Returns

this is GradientLight \| ColorLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfColor](../wiki/TemperatureLight#iscapableofcolor)

#### Defined in

[src/structures/Light.ts:205](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L205)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| GradientLight \| ColorLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| GradientLight \| ColorLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfDimming](../wiki/TemperatureLight#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:182](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L182)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfGradient](../wiki/TemperatureLight#iscapableofgradient)

#### Defined in

[src/structures/Light.ts:212](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L212)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| GradientLight \| ColorLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| GradientLight \| ColorLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfTemperature](../wiki/TemperatureLight#iscapableoftemperature)

#### Defined in

[src/structures/Light.ts:196](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L196)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isColor](../wiki/TemperatureLight#iscolor)

#### Defined in

[src/structures/Light.ts:168](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L168)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isDimmable](../wiki/TemperatureLight#isdimmable)

#### Defined in

[src/structures/Light.ts:154](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L154)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isGradient](../wiki/TemperatureLight#isgradient)

#### Defined in

[src/structures/Light.ts:175](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L175)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isOn](../wiki/TemperatureLight#ison)

#### Defined in

[src/structures/Light.ts:147](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L147)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isTemperature](../wiki/TemperatureLight#istemperature)

#### Defined in

[src/structures/Light.ts:161](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L161)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[off](../wiki/TemperatureLight#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L94)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[on](../wiki/TemperatureLight#on)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L86)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[removeFromGroup](../wiki/TemperatureLight#removefromgroup)

#### Defined in

[src/structures/Light.ts:137](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L137)

___

### setBrightness

▸ **setBrightness**(`brightness`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light with a new brightness

**`example`**
light.setBrightness(100);

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `brightness` | `number` | Brightness between 0-100% |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[setBrightness](../wiki/TemperatureLight#setbrightness)

#### Defined in

[src/structures/DimmableLight.ts:35](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/DimmableLight.ts#L35)

___

### setColor

▸ **setColor**(`color`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light with a new color

**`example`**
light.setColor('#58ff05');

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `color` | `string` | Hex color |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/ColorLight.ts:47](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/ColorLight.ts#L47)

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

[TemperatureLight](../wiki/TemperatureLight).[setName](../wiki/TemperatureLight#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/NamedResource.ts#L19)

___

### setTemperature

▸ **setTemperature**(`temperature`, `transitionOptions`): `Promise`<`void`\>

Edits the state of the light with a new temperature

**`example`**
light.setTemperature(light.capabilities.maxTemperature);

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `temperature` | `number` | Temperature in mirek |
| `transitionOptions` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[setTemperature](../wiki/TemperatureLight#settemperature)

#### Defined in

[src/structures/TemperatureLight.ts:36](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/TemperatureLight.ts#L36)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true, color: '#58ff05' });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`ColorLightStateOptions`](../wiki/ColorLightStateOptions) | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[TemperatureLight](../wiki/TemperatureLight).[state](../wiki/TemperatureLight#state)

#### Defined in

[src/structures/ColorLight.ts:36](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/ColorLight.ts#L36)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[toggle](../wiki/TemperatureLight#toggle)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L102)

___

### transform

▸ `Static` **transform**(`options`): [`ApiLight`](../wiki/ApiLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightOptions`](../wiki/LightOptions) |

#### Returns

[`ApiLight`](../wiki/ApiLight)

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[transform](../wiki/TemperatureLight#transform)

#### Defined in

[src/structures/Light.ts:230](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L230)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[transformState](../wiki/TemperatureLight#transformstate)

#### Defined in

[src/structures/Light.ts:236](https://github.com/S222em/hue.ts/blob/6fd9593/src/structures/Light.ts#L236)
