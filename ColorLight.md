# Class: ColorLight

Represents a Hue light capable of displaying color

## Hierarchy

- [`TemperatureLight`](../wiki/TemperatureLight)

  ↳ **`ColorLight`**

  ↳↳ [`GradientLight`](../wiki/GradientLight)

## Table of contents

### Constructors

- [constructor](../wiki/ColorLight#constructor-1)

### Properties

- [bridge](../wiki/ColorLight#bridge-1)
- [capabilities](../wiki/ColorLight#capabilities-1)
- [colorResolver](../wiki/ColorLight#colorresolver-1)
- [data](../wiki/ColorLight#data-1)
- [extendedType](../wiki/ColorLight#extendedtype-1)
- [type](../wiki/ColorLight#type-1)

### Accessors

- [brightness](../wiki/ColorLight#brightness-1)
- [color](../wiki/ColorLight#color-1)
- [device](../wiki/ColorLight#device-1)
- [deviceId](../wiki/ColorLight#deviceid-1)
- [id](../wiki/ColorLight#id-1)
- [name](../wiki/ColorLight#name-1)
- [room](../wiki/ColorLight#room-1)
- [roomId](../wiki/ColorLight#roomid-1)
- [temperature](../wiki/ColorLight#temperature-1)
- [zones](../wiki/ColorLight#zones-1)

### Methods

- [\_clone](../wiki/ColorLight#_clone-1)
- [\_edit](../wiki/ColorLight#_edit-1)
- [\_patch](../wiki/ColorLight#_patch-1)
- [\_update](../wiki/ColorLight#_update-1)
- [addToGroup](../wiki/ColorLight#addtogroup-1)
- [edit](../wiki/ColorLight#edit-1)
- [fetch](../wiki/ColorLight#fetch-1)
- [isCapableOfColor](../wiki/ColorLight#iscapableofcolor-1)
- [isCapableOfDimming](../wiki/ColorLight#iscapableofdimming-1)
- [isCapableOfGradient](../wiki/ColorLight#iscapableofgradient-1)
- [isCapableOfTemperature](../wiki/ColorLight#iscapableoftemperature-1)
- [isColor](../wiki/ColorLight#iscolor-1)
- [isDimmable](../wiki/ColorLight#isdimmable-1)
- [isGradient](../wiki/ColorLight#isgradient-1)
- [isOn](../wiki/ColorLight#ison-1)
- [isTemperature](../wiki/ColorLight#istemperature-1)
- [off](../wiki/ColorLight#off-1)
- [on](../wiki/ColorLight#on-1)
- [removeFromGroup](../wiki/ColorLight#removefromgroup-1)
- [setBrightness](../wiki/ColorLight#setbrightness-1)
- [setColor](../wiki/ColorLight#setcolor-1)
- [setName](../wiki/ColorLight#setname-1)
- [setTemperature](../wiki/ColorLight#settemperature-1)
- [state](../wiki/ColorLight#state-1)
- [toggle](../wiki/ColorLight#toggle-1)
- [transform](../wiki/ColorLight#transform-1)
- [transformState](../wiki/ColorLight#transformstate-1)

## Constructors

### constructor

• **new ColorLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[constructor](../wiki/TemperatureLight#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[bridge](../wiki/TemperatureLight#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[capabilities](../wiki/TemperatureLight#capabilities-1)

#### Defined in

[src/structures/Light.ts:52](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L52)

___

### colorResolver

• **colorResolver**: [`ColorResolver`](../wiki/ColorResolver)

Resolves colors between hex, rgb and xy format

#### Defined in

[src/structures/ColorLight.ts:14](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/ColorLight.ts#L14)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[data](../wiki/TemperatureLight#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`LightExtendedType`](../wiki/LightExtendedType) = `LightExtendedType.Color`

Extended type of the light e.g. color

#### Overrides

[TemperatureLight](../wiki/TemperatureLight).[extendedType](../wiki/TemperatureLight#extendedtype-1)

#### Defined in

[src/structures/ColorLight.ts:10](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/ColorLight.ts#L10)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[type](../wiki/TemperatureLight#type-1)

#### Defined in

[src/structures/Light.ts:44](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L44)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Inherited from

TemperatureLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/DimmableLight.ts#L13)

___

### color

• `get` **color**(): `string`

Current color

#### Returns

`string`

#### Defined in

[src/structures/ColorLight.ts:19](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/ColorLight.ts#L19)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

TemperatureLight.device

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L57)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

TemperatureLight.deviceId

#### Defined in

[src/structures/Light.ts:64](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L64)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

TemperatureLight.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

TemperatureLight.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

TemperatureLight.room

#### Defined in

[src/structures/Light.ts:71](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L71)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

TemperatureLight.roomId

#### Defined in

[src/structures/Light.ts:80](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L80)

___

### temperature

• `get` **temperature**(): `number`

The current temperature

#### Returns

`number`

#### Inherited from

TemperatureLight.temperature

#### Defined in

[src/structures/TemperatureLight.ts:14](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/TemperatureLight.ts#L14)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

TemperatureLight.zones

#### Defined in

[src/structures/Light.ts:87](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L87)

## Methods

### \_clone

▸ **_clone**(): [`ColorLight`](../wiki/ColorLight)

Clones this Base

**`internal`**

#### Returns

[`ColorLight`](../wiki/ColorLight)

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[_clone](../wiki/TemperatureLight#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L34)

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

[TemperatureLight](../wiki/TemperatureLight).[_edit](../wiki/TemperatureLight#_edit-1)

#### Defined in

[src/structures/Light.ts:245](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L245)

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

[TemperatureLight](../wiki/TemperatureLight).[_patch](../wiki/TemperatureLight#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L26)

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

[TemperatureLight](../wiki/TemperatureLight).[_update](../wiki/TemperatureLight#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L43)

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

[TemperatureLight](../wiki/TemperatureLight).[addToGroup](../wiki/TemperatureLight#addtogroup-1)

#### Defined in

[src/structures/Light.ts:148](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L148)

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

[TemperatureLight](../wiki/TemperatureLight).[edit](../wiki/TemperatureLight#edit-1)

#### Defined in

[src/structures/Light.ts:140](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L140)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[fetch](../wiki/TemperatureLight#fetch-1)

#### Defined in

[src/structures/Light.ts:131](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L131)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfColor](../wiki/TemperatureLight#iscapableofcolor-1)

#### Defined in

[src/structures/Light.ts:227](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L227)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfDimming](../wiki/TemperatureLight#iscapableofdimming-1)

#### Defined in

[src/structures/Light.ts:204](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L204)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfGradient](../wiki/TemperatureLight#iscapableofgradient-1)

#### Defined in

[src/structures/Light.ts:234](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L234)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfTemperature](../wiki/TemperatureLight#iscapableoftemperature-1)

#### Defined in

[src/structures/Light.ts:218](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L218)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isColor](../wiki/TemperatureLight#iscolor-1)

#### Defined in

[src/structures/Light.ts:190](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L190)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isDimmable](../wiki/TemperatureLight#isdimmable-1)

#### Defined in

[src/structures/Light.ts:176](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L176)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isGradient](../wiki/TemperatureLight#isgradient-1)

#### Defined in

[src/structures/Light.ts:197](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L197)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isOn](../wiki/TemperatureLight#ison-1)

#### Defined in

[src/structures/Light.ts:169](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L169)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isTemperature](../wiki/TemperatureLight#istemperature-1)

#### Defined in

[src/structures/Light.ts:183](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L183)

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

[TemperatureLight](../wiki/TemperatureLight).[off](../wiki/TemperatureLight#off-1)

#### Defined in

[src/structures/Light.ts:116](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L116)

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

[TemperatureLight](../wiki/TemperatureLight).[on](../wiki/TemperatureLight#on-1)

#### Defined in

[src/structures/Light.ts:108](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L108)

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

[TemperatureLight](../wiki/TemperatureLight).[removeFromGroup](../wiki/TemperatureLight#removefromgroup-1)

#### Defined in

[src/structures/Light.ts:159](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L159)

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

[TemperatureLight](../wiki/TemperatureLight).[setBrightness](../wiki/TemperatureLight#setbrightness-1)

#### Defined in

[src/structures/DimmableLight.ts:38](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/DimmableLight.ts#L38)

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

[src/structures/ColorLight.ts:50](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/ColorLight.ts#L50)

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

[TemperatureLight](../wiki/TemperatureLight).[setName](../wiki/TemperatureLight#setname-1)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/NamedResource.ts#L19)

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

[TemperatureLight](../wiki/TemperatureLight).[setTemperature](../wiki/TemperatureLight#settemperature-1)

#### Defined in

[src/structures/TemperatureLight.ts:39](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/TemperatureLight.ts#L39)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true, color: '#58ff05' });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | `Pick`<[`LightStateOptions`](../wiki/LightStateOptions), ``"on"`` \| ``"brightness"`` \| ``"temperature"`` \| ``"color"``\> | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[TemperatureLight](../wiki/TemperatureLight).[state](../wiki/TemperatureLight#state-1)

#### Defined in

[src/structures/ColorLight.ts:36](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/ColorLight.ts#L36)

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

[TemperatureLight](../wiki/TemperatureLight).[toggle](../wiki/TemperatureLight#toggle-1)

#### Defined in

[src/structures/Light.ts:124](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L124)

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

[TemperatureLight](../wiki/TemperatureLight).[transform](../wiki/TemperatureLight#transform-1)

#### Defined in

[src/structures/Light.ts:252](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L252)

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

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[transformState](../wiki/TemperatureLight#transformstate-1)

#### Defined in

[src/structures/Light.ts:258](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L258)
