# Class: TemperatureLight

Represents a Hue light capable of displaying temperature

## Hierarchy

- [`DimmableLight`](../wiki/DimmableLight)

  ↳ **`TemperatureLight`**

  ↳↳ [`ColorLight`](../wiki/ColorLight)

## Table of contents

### Constructors

- [constructor](../wiki/TemperatureLight#constructor)

### Properties

- [bridge](../wiki/TemperatureLight#bridge)
- [capabilities](../wiki/TemperatureLight#capabilities)
- [data](../wiki/TemperatureLight#data)
- [extendedType](../wiki/TemperatureLight#extendedtype-1)
- [type](../wiki/TemperatureLight#type)

### Accessors

- [brightness](../wiki/TemperatureLight#brightness)
- [device](../wiki/TemperatureLight#device)
- [deviceId](../wiki/TemperatureLight#deviceid)
- [id](../wiki/TemperatureLight#id)
- [name](../wiki/TemperatureLight#name)
- [room](../wiki/TemperatureLight#room)
- [roomId](../wiki/TemperatureLight#roomid)
- [temperature](../wiki/TemperatureLight#temperature)
- [zones](../wiki/TemperatureLight#zones)

### Methods

- [\_clone](../wiki/TemperatureLight#_clone)
- [\_edit](../wiki/TemperatureLight#_edit)
- [\_patch](../wiki/TemperatureLight#_patch)
- [\_update](../wiki/TemperatureLight#_update)
- [addToGroup](../wiki/TemperatureLight#addtogroup)
- [edit](../wiki/TemperatureLight#edit)
- [fetch](../wiki/TemperatureLight#fetch)
- [isCapableOfColor](../wiki/TemperatureLight#iscapableofcolor)
- [isCapableOfDimming](../wiki/TemperatureLight#iscapableofdimming)
- [isCapableOfGradient](../wiki/TemperatureLight#iscapableofgradient)
- [isCapableOfTemperature](../wiki/TemperatureLight#iscapableoftemperature)
- [isColor](../wiki/TemperatureLight#iscolor)
- [isDimmable](../wiki/TemperatureLight#isdimmable)
- [isGradient](../wiki/TemperatureLight#isgradient)
- [isOn](../wiki/TemperatureLight#ison)
- [isTemperature](../wiki/TemperatureLight#istemperature)
- [off](../wiki/TemperatureLight#off)
- [on](../wiki/TemperatureLight#on)
- [removeFromGroup](../wiki/TemperatureLight#removefromgroup)
- [setBrightness](../wiki/TemperatureLight#setbrightness)
- [setName](../wiki/TemperatureLight#setname)
- [setTemperature](../wiki/TemperatureLight#settemperature)
- [state](../wiki/TemperatureLight#state)
- [toggle](../wiki/TemperatureLight#toggle)
- [transform](../wiki/TemperatureLight#transform)
- [transformState](../wiki/TemperatureLight#transformstate)

## Constructors

### constructor

• **new TemperatureLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[constructor](../wiki/DimmableLight#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[bridge](../wiki/DimmableLight#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[capabilities](../wiki/DimmableLight#capabilities)

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L30)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[data](../wiki/DimmableLight#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`ExtendedType`](../wiki/Light.ExtendedType) = `Light.ExtendedType.Temperature`

Extended type of the light e.g. color

#### Overrides

[DimmableLight](../wiki/DimmableLight).[extendedType](../wiki/DimmableLight#extendedtype-1)

#### Defined in

[src/structures/TemperatureLight.ts:9](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/TemperatureLight.ts#L9)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[type](../wiki/DimmableLight#type)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L22)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Inherited from

DimmableLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/DimmableLight.ts#L13)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

DimmableLight.device

#### Defined in

[src/structures/Light.ts:35](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L35)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

DimmableLight.deviceId

#### Defined in

[src/structures/Light.ts:42](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L42)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

DimmableLight.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

DimmableLight.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

DimmableLight.room

#### Defined in

[src/structures/Light.ts:49](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L49)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

DimmableLight.roomId

#### Defined in

[src/structures/Light.ts:58](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L58)

___

### temperature

• `get` **temperature**(): `number`

The current temperature

#### Returns

`number`

#### Defined in

[src/structures/TemperatureLight.ts:14](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/TemperatureLight.ts#L14)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

DimmableLight.zones

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L65)

## Methods

### \_clone

▸ **_clone**(): [`TemperatureLight`](../wiki/TemperatureLight)

Clones this Base

**`internal`**

#### Returns

[`TemperatureLight`](../wiki/TemperatureLight)

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[_clone](../wiki/DimmableLight#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L34)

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

[DimmableLight](../wiki/DimmableLight).[_edit](../wiki/DimmableLight#_edit)

#### Defined in

[src/structures/Light.ts:223](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L223)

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

[DimmableLight](../wiki/DimmableLight).[_patch](../wiki/DimmableLight#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L26)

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

[DimmableLight](../wiki/DimmableLight).[_update](../wiki/DimmableLight#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L43)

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

[DimmableLight](../wiki/DimmableLight).[addToGroup](../wiki/DimmableLight#addtogroup)

#### Defined in

[src/structures/Light.ts:126](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L126)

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

[DimmableLight](../wiki/DimmableLight).[edit](../wiki/DimmableLight#edit)

#### Defined in

[src/structures/Light.ts:118](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L118)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[fetch](../wiki/DimmableLight#fetch)

#### Defined in

[src/structures/Light.ts:109](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L109)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfColor](../wiki/DimmableLight#iscapableofcolor)

#### Defined in

[src/structures/Light.ts:205](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L205)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfDimming](../wiki/DimmableLight#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:182](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L182)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfGradient](../wiki/DimmableLight#iscapableofgradient)

#### Defined in

[src/structures/Light.ts:212](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L212)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isCapableOfTemperature](../wiki/DimmableLight#iscapableoftemperature)

#### Defined in

[src/structures/Light.ts:196](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L196)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isColor](../wiki/DimmableLight#iscolor)

#### Defined in

[src/structures/Light.ts:168](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L168)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isDimmable](../wiki/DimmableLight#isdimmable)

#### Defined in

[src/structures/Light.ts:154](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L154)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isGradient](../wiki/DimmableLight#isgradient)

#### Defined in

[src/structures/Light.ts:175](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L175)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isOn](../wiki/DimmableLight#ison)

#### Defined in

[src/structures/Light.ts:147](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L147)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[DimmableLight](../wiki/DimmableLight).[isTemperature](../wiki/DimmableLight#istemperature)

#### Defined in

[src/structures/Light.ts:161](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L161)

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

[DimmableLight](../wiki/DimmableLight).[off](../wiki/DimmableLight#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L94)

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

[DimmableLight](../wiki/DimmableLight).[on](../wiki/DimmableLight#on)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L86)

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

[DimmableLight](../wiki/DimmableLight).[removeFromGroup](../wiki/DimmableLight#removefromgroup)

#### Defined in

[src/structures/Light.ts:137](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L137)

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

[DimmableLight](../wiki/DimmableLight).[setBrightness](../wiki/DimmableLight#setbrightness)

#### Defined in

[src/structures/DimmableLight.ts:35](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/DimmableLight.ts#L35)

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

[DimmableLight](../wiki/DimmableLight).[setName](../wiki/DimmableLight#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/NamedResource.ts#L19)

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

[src/structures/TemperatureLight.ts:36](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/TemperatureLight.ts#L36)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`TemperatureLightStateOptions`](../wiki/TemperatureLightStateOptions) | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[DimmableLight](../wiki/DimmableLight).[state](../wiki/DimmableLight#state)

#### Defined in

[src/structures/TemperatureLight.ts:25](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/TemperatureLight.ts#L25)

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

[DimmableLight](../wiki/DimmableLight).[toggle](../wiki/DimmableLight#toggle)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L102)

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

[DimmableLight](../wiki/DimmableLight).[transform](../wiki/DimmableLight#transform)

#### Defined in

[src/structures/Light.ts:230](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L230)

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

[DimmableLight](../wiki/DimmableLight).[transformState](../wiki/DimmableLight#transformstate)

#### Defined in

[src/structures/Light.ts:236](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Light.ts#L236)
