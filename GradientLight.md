# Class: GradientLight

Represents a Hue light capable of gradients

## Hierarchy

- [`ColorLight`](../wiki/ColorLight)

  ↳ **`GradientLight`**

## Table of contents

### Constructors

- [constructor](../wiki/GradientLight#constructor)

### Properties

- [bridge](../wiki/GradientLight#bridge)
- [capabilities](../wiki/GradientLight#capabilities)
- [colorResolver](../wiki/GradientLight#colorresolver)
- [data](../wiki/GradientLight#data)
- [extendedType](../wiki/GradientLight#extendedtype-1)
- [type](../wiki/GradientLight#type)

### Accessors

- [brightness](../wiki/GradientLight#brightness)
- [color](../wiki/GradientLight#color)
- [device](../wiki/GradientLight#device)
- [deviceId](../wiki/GradientLight#deviceid)
- [gradient](../wiki/GradientLight#gradient)
- [id](../wiki/GradientLight#id)
- [name](../wiki/GradientLight#name)
- [room](../wiki/GradientLight#room)
- [roomId](../wiki/GradientLight#roomid)
- [temperature](../wiki/GradientLight#temperature)
- [zones](../wiki/GradientLight#zones)

### Methods

- [\_clone](../wiki/GradientLight#_clone)
- [\_edit](../wiki/GradientLight#_edit)
- [\_patch](../wiki/GradientLight#_patch)
- [\_update](../wiki/GradientLight#_update)
- [addToGroup](../wiki/GradientLight#addtogroup)
- [edit](../wiki/GradientLight#edit)
- [fetch](../wiki/GradientLight#fetch)
- [isCapableOfColor](../wiki/GradientLight#iscapableofcolor)
- [isCapableOfDimming](../wiki/GradientLight#iscapableofdimming)
- [isCapableOfGradient](../wiki/GradientLight#iscapableofgradient)
- [isCapableOfTemperature](../wiki/GradientLight#iscapableoftemperature)
- [isColor](../wiki/GradientLight#iscolor)
- [isDimmable](../wiki/GradientLight#isdimmable)
- [isGradient](../wiki/GradientLight#isgradient)
- [isOn](../wiki/GradientLight#ison)
- [isTemperature](../wiki/GradientLight#istemperature)
- [off](../wiki/GradientLight#off)
- [on](../wiki/GradientLight#on)
- [removeFromGroup](../wiki/GradientLight#removefromgroup)
- [setBrightness](../wiki/GradientLight#setbrightness)
- [setColor](../wiki/GradientLight#setcolor)
- [setGradient](../wiki/GradientLight#setgradient)
- [setName](../wiki/GradientLight#setname)
- [setTemperature](../wiki/GradientLight#settemperature)
- [state](../wiki/GradientLight#state)
- [toggle](../wiki/GradientLight#toggle)
- [transform](../wiki/GradientLight#transform)
- [transformState](../wiki/GradientLight#transformstate)

## Constructors

### constructor

• **new GradientLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[ColorLight](../wiki/ColorLight).[constructor](../wiki/ColorLight#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[ColorLight](../wiki/ColorLight).[bridge](../wiki/ColorLight#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[ColorLight](../wiki/ColorLight).[capabilities](../wiki/ColorLight#capabilities)

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L30)

___

### colorResolver

• **colorResolver**: [`ColorResolver`](../wiki/ColorResolver)

Resolves colors between hex, rgb and xy format

#### Inherited from

[ColorLight](../wiki/ColorLight).[colorResolver](../wiki/ColorLight#colorresolver)

#### Defined in

[src/structures/ColorLight.ts:14](https://github.com/S222em/hue.ts/blob/5670834/src/structures/ColorLight.ts#L14)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[ColorLight](../wiki/ColorLight).[data](../wiki/ColorLight#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`ExtendedType`](../wiki/Light.ExtendedType) = `Light.ExtendedType.Gradient`

Extended type of the light e.g. color

#### Overrides

[ColorLight](../wiki/ColorLight).[extendedType](../wiki/ColorLight#extendedtype-1)

#### Defined in

[src/structures/GradientLight.ts:9](https://github.com/S222em/hue.ts/blob/5670834/src/structures/GradientLight.ts#L9)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[ColorLight](../wiki/ColorLight).[type](../wiki/ColorLight#type)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L22)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Inherited from

ColorLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/5670834/src/structures/DimmableLight.ts#L13)

___

### color

• `get` **color**(): `string`

Current color

#### Returns

`string`

#### Inherited from

ColorLight.color

#### Defined in

[src/structures/ColorLight.ts:19](https://github.com/S222em/hue.ts/blob/5670834/src/structures/ColorLight.ts#L19)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

ColorLight.device

#### Defined in

[src/structures/Light.ts:35](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L35)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

ColorLight.deviceId

#### Defined in

[src/structures/Light.ts:42](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L42)

___

### gradient

• `get` **gradient**(): `string`[]

Current gradient

#### Returns

`string`[]

#### Defined in

[src/structures/GradientLight.ts:14](https://github.com/S222em/hue.ts/blob/5670834/src/structures/GradientLight.ts#L14)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

ColorLight.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

ColorLight.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/5670834/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

ColorLight.room

#### Defined in

[src/structures/Light.ts:49](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L49)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

ColorLight.roomId

#### Defined in

[src/structures/Light.ts:58](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L58)

___

### temperature

• `get` **temperature**(): `number`

The current temperature

#### Returns

`number`

#### Inherited from

ColorLight.temperature

#### Defined in

[src/structures/TemperatureLight.ts:14](https://github.com/S222em/hue.ts/blob/5670834/src/structures/TemperatureLight.ts#L14)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

ColorLight.zones

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L65)

## Methods

### \_clone

▸ **_clone**(): [`GradientLight`](../wiki/GradientLight)

Clones this Base

**`internal`**

#### Returns

[`GradientLight`](../wiki/GradientLight)

#### Inherited from

[ColorLight](../wiki/ColorLight).[_clone](../wiki/ColorLight#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Base.ts#L34)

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

[ColorLight](../wiki/ColorLight).[_edit](../wiki/ColorLight#_edit)

#### Defined in

[src/structures/Light.ts:223](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L223)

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

[ColorLight](../wiki/ColorLight).[_patch](../wiki/ColorLight#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`GradientLight`](../wiki/GradientLight)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`GradientLight`](../wiki/GradientLight)

#### Inherited from

[ColorLight](../wiki/ColorLight).[_update](../wiki/ColorLight#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Base.ts#L43)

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

[ColorLight](../wiki/ColorLight).[addToGroup](../wiki/ColorLight#addtogroup)

#### Defined in

[src/structures/Light.ts:126](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L126)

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

[ColorLight](../wiki/ColorLight).[edit](../wiki/ColorLight#edit)

#### Defined in

[src/structures/Light.ts:118](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L118)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[ColorLight](../wiki/ColorLight).[fetch](../wiki/ColorLight#fetch)

#### Defined in

[src/structures/Light.ts:109](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L109)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is GradientLight \| ColorLight

Whether the light can display color

#### Returns

this is GradientLight \| ColorLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isCapableOfColor](../wiki/ColorLight#iscapableofcolor)

#### Defined in

[src/structures/Light.ts:205](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L205)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| GradientLight \| ColorLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| GradientLight \| ColorLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isCapableOfDimming](../wiki/ColorLight#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:182](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L182)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isCapableOfGradient](../wiki/ColorLight#iscapableofgradient)

#### Defined in

[src/structures/Light.ts:212](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L212)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| GradientLight \| ColorLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| GradientLight \| ColorLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isCapableOfTemperature](../wiki/ColorLight#iscapableoftemperature)

#### Defined in

[src/structures/Light.ts:196](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L196)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isColor](../wiki/ColorLight#iscolor)

#### Defined in

[src/structures/Light.ts:168](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L168)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isDimmable](../wiki/ColorLight#isdimmable)

#### Defined in

[src/structures/Light.ts:154](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L154)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isGradient](../wiki/ColorLight#isgradient)

#### Defined in

[src/structures/Light.ts:175](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L175)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[ColorLight](../wiki/ColorLight).[isOn](../wiki/ColorLight#ison)

#### Defined in

[src/structures/Light.ts:147](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L147)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[ColorLight](../wiki/ColorLight).[isTemperature](../wiki/ColorLight#istemperature)

#### Defined in

[src/structures/Light.ts:161](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L161)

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

[ColorLight](../wiki/ColorLight).[off](../wiki/ColorLight#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L94)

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

[ColorLight](../wiki/ColorLight).[on](../wiki/ColorLight#on)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L86)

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

[ColorLight](../wiki/ColorLight).[removeFromGroup](../wiki/ColorLight#removefromgroup)

#### Defined in

[src/structures/Light.ts:137](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L137)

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

[ColorLight](../wiki/ColorLight).[setBrightness](../wiki/ColorLight#setbrightness)

#### Defined in

[src/structures/DimmableLight.ts:35](https://github.com/S222em/hue.ts/blob/5670834/src/structures/DimmableLight.ts#L35)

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

#### Inherited from

[ColorLight](../wiki/ColorLight).[setColor](../wiki/ColorLight#setcolor)

#### Defined in

[src/structures/ColorLight.ts:47](https://github.com/S222em/hue.ts/blob/5670834/src/structures/ColorLight.ts#L47)

___

### setGradient

▸ **setGradient**(`gradient`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light with a new gradient

**`example`**
light.setGradient(['#58ff05','#1411bf']);

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `gradient` | `string`[] | Array of hex colors |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GradientLight.ts:44](https://github.com/S222em/hue.ts/blob/5670834/src/structures/GradientLight.ts#L44)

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

[ColorLight](../wiki/ColorLight).[setName](../wiki/ColorLight#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/5670834/src/structures/NamedResource.ts#L19)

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

[ColorLight](../wiki/ColorLight).[setTemperature](../wiki/ColorLight#settemperature)

#### Defined in

[src/structures/TemperatureLight.ts:36](https://github.com/S222em/hue.ts/blob/5670834/src/structures/TemperatureLight.ts#L36)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true, gradient: ['#58ff05','#1411bf'] });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`GradientLightStateOptions`](../wiki/GradientLightStateOptions) | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[ColorLight](../wiki/ColorLight).[state](../wiki/ColorLight#state)

#### Defined in

[src/structures/GradientLight.ts:33](https://github.com/S222em/hue.ts/blob/5670834/src/structures/GradientLight.ts#L33)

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

[ColorLight](../wiki/ColorLight).[toggle](../wiki/ColorLight#toggle)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L102)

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

[ColorLight](../wiki/ColorLight).[transform](../wiki/ColorLight#transform)

#### Defined in

[src/structures/Light.ts:230](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L230)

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

[ColorLight](../wiki/ColorLight).[transformState](../wiki/ColorLight#transformstate)

#### Defined in

[src/structures/Light.ts:236](https://github.com/S222em/hue.ts/blob/5670834/src/structures/Light.ts#L236)
