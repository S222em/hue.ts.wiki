# Class: TemperatureLight

Represents a Hue light capable of displaying temperature

## Hierarchy

- [`DimmableLight`](../wiki/DimmableLight)

  ↳ **`TemperatureLight`**

  ↳↳ [`ColorLight`](../wiki/ColorLight)

## Table of contents

### Constructors

- [constructor](../wiki/TemperatureLight#constructor-1)

### Properties

- [bridge](../wiki/TemperatureLight#bridge-1)
- [capabilities](../wiki/TemperatureLight#capabilities-1)
- [data](../wiki/TemperatureLight#data-1)
- [extendedType](../wiki/TemperatureLight#extendedtype-1)
- [type](../wiki/TemperatureLight#type-1)

### Accessors

- [brightness](../wiki/TemperatureLight#brightness-1)
- [device](../wiki/TemperatureLight#device-1)
- [deviceId](../wiki/TemperatureLight#deviceid-1)
- [id](../wiki/TemperatureLight#id-1)
- [name](../wiki/TemperatureLight#name-1)
- [room](../wiki/TemperatureLight#room-1)
- [roomId](../wiki/TemperatureLight#roomid-1)
- [temperature](../wiki/TemperatureLight#temperature-1)
- [zones](../wiki/TemperatureLight#zones-1)

### Methods

- [\_clone](../wiki/TemperatureLight#_clone-1)
- [\_edit](../wiki/TemperatureLight#_edit-1)
- [\_patch](../wiki/TemperatureLight#_patch-1)
- [\_update](../wiki/TemperatureLight#_update-1)
- [addToGroup](../wiki/TemperatureLight#addtogroup-1)
- [edit](../wiki/TemperatureLight#edit-1)
- [fetch](../wiki/TemperatureLight#fetch-1)
- [isCapableOfColor](../wiki/TemperatureLight#iscapableofcolor-1)
- [isCapableOfDimming](../wiki/TemperatureLight#iscapableofdimming-1)
- [isCapableOfGradient](../wiki/TemperatureLight#iscapableofgradient-1)
- [isCapableOfTemperature](../wiki/TemperatureLight#iscapableoftemperature-1)
- [isColor](../wiki/TemperatureLight#iscolor-1)
- [isDimmable](../wiki/TemperatureLight#isdimmable-1)
- [isGradient](../wiki/TemperatureLight#isgradient-1)
- [isOn](../wiki/TemperatureLight#ison-1)
- [isTemperature](../wiki/TemperatureLight#istemperature-1)
- [off](../wiki/TemperatureLight#off-1)
- [on](../wiki/TemperatureLight#on-1)
- [removeFromGroup](../wiki/TemperatureLight#removefromgroup-1)
- [setBrightness](../wiki/TemperatureLight#setbrightness-1)
- [setName](../wiki/TemperatureLight#setname-1)
- [setTemperature](../wiki/TemperatureLight#settemperature-1)
- [state](../wiki/TemperatureLight#state-1)
- [toggle](../wiki/TemperatureLight#toggle-1)
- [transform](../wiki/TemperatureLight#transform-1)
- [transformState](../wiki/TemperatureLight#transformstate-1)

## Constructors

### constructor

• **new TemperatureLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[constructor](../wiki/DimmableLight#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[bridge](../wiki/DimmableLight#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[capabilities](../wiki/DimmableLight#capabilities-1)

#### Defined in

[src/structures/Light.ts:52](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L52)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[data](../wiki/DimmableLight#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`LightExtendedType`](../wiki/LightExtendedType) = `LightExtendedType.Temperature`

Extended type of the light e.g. color

#### Overrides

[DimmableLight](../wiki/DimmableLight).[extendedType](../wiki/DimmableLight#extendedtype-1)

#### Defined in

[src/structures/TemperatureLight.ts:9](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/TemperatureLight.ts#L9)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[type](../wiki/DimmableLight#type-1)

#### Defined in

[src/structures/Light.ts:44](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L44)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Inherited from

DimmableLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/DimmableLight.ts#L13)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

DimmableLight.device

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L57)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

DimmableLight.deviceId

#### Defined in

[src/structures/Light.ts:64](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L64)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

DimmableLight.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

DimmableLight.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

DimmableLight.room

#### Defined in

[src/structures/Light.ts:71](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L71)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

DimmableLight.roomId

#### Defined in

[src/structures/Light.ts:80](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L80)

___

### temperature

• `get` **temperature**(): `number`

The current temperature

#### Returns

`number`

#### Defined in

[src/structures/TemperatureLight.ts:14](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/TemperatureLight.ts#L14)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

DimmableLight.zones

#### Defined in

[src/structures/Light.ts:87](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L87)

## Methods

### \_clone

▸ **_clone**(): [`TemperatureLight`](../wiki/TemperatureLight)

Clones this Base

**`internal`**

#### Returns

[`TemperatureLight`](../wiki/TemperatureLight)

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_clone](../wiki/DimmableLight#_clone-1)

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

[DimmableLight](../wiki/DimmableLight).[_edit](../wiki/DimmableLight#_edit-1)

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

[DimmableLight](../wiki/DimmableLight).[_patch](../wiki/DimmableLight#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`TemperatureLight`](../wiki/TemperatureLight)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`TemperatureLight`](../wiki/TemperatureLight)

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_update](../wiki/DimmableLight#_update-1)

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

[DimmableLight](../wiki/DimmableLight).[addToGroup](../wiki/DimmableLight#addtogroup-1)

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

[DimmableLight](../wiki/DimmableLight).[edit](../wiki/DimmableLight#edit-1)

#### Defined in

[src/structures/Light.ts:140](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L140)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[fetch](../wiki/DimmableLight#fetch-1)

#### Defined in

[src/structures/Light.ts:131](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L131)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfColor](../wiki/DimmableLight#iscapableofcolor-1)

#### Defined in

[src/structures/Light.ts:227](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L227)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfDimming](../wiki/DimmableLight#iscapableofdimming-1)

#### Defined in

[src/structures/Light.ts:204](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L204)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfGradient](../wiki/DimmableLight#iscapableofgradient-1)

#### Defined in

[src/structures/Light.ts:234](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L234)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfTemperature](../wiki/DimmableLight#iscapableoftemperature-1)

#### Defined in

[src/structures/Light.ts:218](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L218)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isColor](../wiki/DimmableLight#iscolor-1)

#### Defined in

[src/structures/Light.ts:190](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L190)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isDimmable](../wiki/DimmableLight#isdimmable-1)

#### Defined in

[src/structures/Light.ts:176](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L176)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isGradient](../wiki/DimmableLight#isgradient-1)

#### Defined in

[src/structures/Light.ts:197](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L197)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isOn](../wiki/DimmableLight#ison-1)

#### Defined in

[src/structures/Light.ts:169](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L169)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isTemperature](../wiki/DimmableLight#istemperature-1)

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

[DimmableLight](../wiki/DimmableLight).[off](../wiki/DimmableLight#off-1)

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

[DimmableLight](../wiki/DimmableLight).[on](../wiki/DimmableLight#on-1)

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

[DimmableLight](../wiki/DimmableLight).[removeFromGroup](../wiki/DimmableLight#removefromgroup-1)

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

[DimmableLight](../wiki/DimmableLight).[setBrightness](../wiki/DimmableLight#setbrightness-1)

#### Defined in

[src/structures/DimmableLight.ts:38](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/DimmableLight.ts#L38)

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

[DimmableLight](../wiki/DimmableLight).[setName](../wiki/DimmableLight#setname-1)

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

#### Defined in

[src/structures/TemperatureLight.ts:39](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/TemperatureLight.ts#L39)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | `Pick`<[`LightStateOptions`](../wiki/LightStateOptions), ``"on"`` \| ``"brightness"`` \| ``"temperature"``\> | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[DimmableLight](../wiki/DimmableLight).[state](../wiki/DimmableLight#state-1)

#### Defined in

[src/structures/TemperatureLight.ts:25](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/TemperatureLight.ts#L25)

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

[DimmableLight](../wiki/DimmableLight).[toggle](../wiki/DimmableLight#toggle-1)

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

[DimmableLight](../wiki/DimmableLight).[transform](../wiki/DimmableLight#transform-1)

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

[DimmableLight](../wiki/DimmableLight).[transformState](../wiki/DimmableLight#transformstate-1)

#### Defined in

[src/structures/Light.ts:258](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Light.ts#L258)
