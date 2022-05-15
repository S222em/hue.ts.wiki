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

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[bridge](../wiki/TemperatureLight#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[capabilities](../wiki/TemperatureLight#capabilities-1)

#### Defined in

[src/structures/Light.ts:41](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L41)

___

### colorResolver

• **colorResolver**: [`ColorResolver`](../wiki/ColorResolver)

Resolves colors between hex, rgb and xy format

#### Defined in

[src/structures/ColorLight.ts:15](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/ColorLight.ts#L15)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[data](../wiki/TemperatureLight#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`LightExtendedType`](../wiki/LightExtendedType) = `LightExtendedType.Color`

Extended type of the light e.g. color

#### Overrides

[TemperatureLight](../wiki/TemperatureLight).[extendedType](../wiki/TemperatureLight#extendedtype-1)

#### Defined in

[src/structures/ColorLight.ts:11](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/ColorLight.ts#L11)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[type](../wiki/TemperatureLight#type-1)

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L33)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Inherited from

TemperatureLight.brightness

#### Defined in

[src/structures/DimmableLight.ts:14](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/DimmableLight.ts#L14)

___

### color

• `get` **color**(): `string`

Current color

#### Returns

`string`

#### Defined in

[src/structures/ColorLight.ts:20](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/ColorLight.ts#L20)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

TemperatureLight.device

#### Defined in

[src/structures/Light.ts:46](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L46)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

TemperatureLight.deviceId

#### Defined in

[src/structures/Light.ts:53](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L53)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

TemperatureLight.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

TemperatureLight.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

TemperatureLight.room

#### Defined in

[src/structures/Light.ts:60](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L60)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

TemperatureLight.roomId

#### Defined in

[src/structures/Light.ts:69](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L69)

___

### temperature

• `get` **temperature**(): `number`

The current temperature

#### Returns

`number`

#### Inherited from

TemperatureLight.temperature

#### Defined in

[src/structures/TemperatureLight.ts:15](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/TemperatureLight.ts#L15)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

TemperatureLight.zones

#### Defined in

[src/structures/Light.ts:76](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L76)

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

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L34)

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

[src/structures/Light.ts:234](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L234)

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

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L26)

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

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L43)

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

[src/structures/Light.ts:137](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L137)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this light with new data e.g. new name

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightEditOptions`](../wiki/LightEditOptions) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[edit](../wiki/TemperatureLight#edit-1)

#### Defined in

[src/structures/Light.ts:129](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L129)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[fetch](../wiki/TemperatureLight#fetch-1)

#### Defined in

[src/structures/Light.ts:120](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L120)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfColor](../wiki/TemperatureLight#iscapableofcolor-1)

#### Defined in

[src/structures/Light.ts:216](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L216)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfDimming](../wiki/TemperatureLight#iscapableofdimming-1)

#### Defined in

[src/structures/Light.ts:193](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L193)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfGradient](../wiki/TemperatureLight#iscapableofgradient-1)

#### Defined in

[src/structures/Light.ts:223](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L223)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isCapableOfTemperature](../wiki/TemperatureLight#iscapableoftemperature-1)

#### Defined in

[src/structures/Light.ts:207](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L207)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isColor](../wiki/TemperatureLight#iscolor-1)

#### Defined in

[src/structures/Light.ts:179](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L179)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isDimmable](../wiki/TemperatureLight#isdimmable-1)

#### Defined in

[src/structures/Light.ts:165](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L165)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isGradient](../wiki/TemperatureLight#isgradient-1)

#### Defined in

[src/structures/Light.ts:186](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L186)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isOn](../wiki/TemperatureLight#ison-1)

#### Defined in

[src/structures/Light.ts:158](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L158)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[TemperatureLight](../wiki/TemperatureLight).[isTemperature](../wiki/TemperatureLight#istemperature-1)

#### Defined in

[src/structures/Light.ts:172](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L172)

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

[src/structures/Light.ts:105](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L105)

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

[src/structures/Light.ts:97](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L97)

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

[src/structures/Light.ts:148](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L148)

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

[src/structures/DimmableLight.ts:39](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/DimmableLight.ts#L39)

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

[src/structures/ColorLight.ts:51](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/ColorLight.ts#L51)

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

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/NamedResource.ts#L19)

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

[src/structures/TemperatureLight.ts:40](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/TemperatureLight.ts#L40)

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

[src/structures/ColorLight.ts:37](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/ColorLight.ts#L37)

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

[src/structures/Light.ts:113](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L113)
