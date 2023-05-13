# Class: DimmableLight

Represents a Hue light capable of dimming

## Hierarchy

- [`Light`](../wiki/Light)

  ↳ **`DimmableLight`**

  ↳↳ [`TemperatureLight`](../wiki/TemperatureLight)

## Table of contents

### Constructors

- [constructor](../wiki/DimmableLight#constructor)

### Properties

- [bridge](../wiki/DimmableLight#bridge)
- [capabilities](../wiki/DimmableLight#capabilities)
- [data](../wiki/DimmableLight#data)
- [extendedType](../wiki/DimmableLight#extendedtype-1)
- [type](../wiki/DimmableLight#type)

### Accessors

- [brightness](../wiki/DimmableLight#brightness)
- [device](../wiki/DimmableLight#device)
- [deviceId](../wiki/DimmableLight#deviceid)
- [id](../wiki/DimmableLight#id)
- [name](../wiki/DimmableLight#name)
- [room](../wiki/DimmableLight#room)
- [roomId](../wiki/DimmableLight#roomid)
- [zones](../wiki/DimmableLight#zones)

### Methods

- [\_clone](../wiki/DimmableLight#_clone)
- [\_edit](../wiki/DimmableLight#_edit)
- [\_patch](../wiki/DimmableLight#_patch)
- [\_update](../wiki/DimmableLight#_update)
- [addToGroup](../wiki/DimmableLight#addtogroup)
- [edit](../wiki/DimmableLight#edit)
- [fetch](../wiki/DimmableLight#fetch)
- [isCapableOfColor](../wiki/DimmableLight#iscapableofcolor)
- [isCapableOfDimming](../wiki/DimmableLight#iscapableofdimming)
- [isCapableOfGradient](../wiki/DimmableLight#iscapableofgradient)
- [isCapableOfTemperature](../wiki/DimmableLight#iscapableoftemperature)
- [isColor](../wiki/DimmableLight#iscolor)
- [isDimmable](../wiki/DimmableLight#isdimmable)
- [isGradient](../wiki/DimmableLight#isgradient)
- [isOn](../wiki/DimmableLight#ison)
- [isTemperature](../wiki/DimmableLight#istemperature)
- [off](../wiki/DimmableLight#off)
- [on](../wiki/DimmableLight#on)
- [removeFromGroup](../wiki/DimmableLight#removefromgroup)
- [setBrightness](../wiki/DimmableLight#setbrightness)
- [setName](../wiki/DimmableLight#setname)
- [state](../wiki/DimmableLight#state)
- [toggle](../wiki/DimmableLight#toggle)
- [transform](../wiki/DimmableLight#transform)
- [transformState](../wiki/DimmableLight#transformstate)

## Constructors

### constructor

• **new DimmableLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Light](../wiki/Light).[constructor](../wiki/Light#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Light](../wiki/Light).[bridge](../wiki/Light#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[Light](../wiki/Light).[capabilities](../wiki/Light#capabilities)

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L30)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[Light](../wiki/Light).[data](../wiki/Light#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`ExtendedType`](../wiki/Light.ExtendedType) = `Light.ExtendedType.Dimmable`

Extended type of the light e.g. color

#### Overrides

[Light](../wiki/Light).[extendedType](../wiki/Light#extendedtype)

#### Defined in

[src/structures/DimmableLight.ts:8](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/DimmableLight.ts#L8)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[Light](../wiki/Light).[type](../wiki/Light#type)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L22)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/DimmableLight.ts#L13)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

Light.device

#### Defined in

[src/structures/Light.ts:35](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L35)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

Light.deviceId

#### Defined in

[src/structures/Light.ts:42](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L42)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

Light.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

Light.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

Light.room

#### Defined in

[src/structures/Light.ts:49](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L49)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

Light.roomId

#### Defined in

[src/structures/Light.ts:58](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L58)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

Light.zones

#### Defined in

[src/structures/Light.ts:65](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L65)

## Methods

### \_clone

▸ **_clone**(): [`DimmableLight`](../wiki/DimmableLight)

Clones this Base

**`internal`**

#### Returns

[`DimmableLight`](../wiki/DimmableLight)

#### Inherited from

[Light](../wiki/Light).[_clone](../wiki/Light#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Base.ts#L34)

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

[Light](../wiki/Light).[_edit](../wiki/Light#_edit)

#### Defined in

[src/structures/Light.ts:223](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L223)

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

[Light](../wiki/Light).[_patch](../wiki/Light#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`DimmableLight`](../wiki/DimmableLight)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`DimmableLight`](../wiki/DimmableLight)

#### Inherited from

[Light](../wiki/Light).[_update](../wiki/Light#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Base.ts#L43)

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

[Light](../wiki/Light).[addToGroup](../wiki/Light#addtogroup)

#### Defined in

[src/structures/Light.ts:126](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L126)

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

[Light](../wiki/Light).[edit](../wiki/Light#edit)

#### Defined in

[src/structures/Light.ts:118](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L118)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[Light](../wiki/Light).[fetch](../wiki/Light#fetch)

#### Defined in

[src/structures/Light.ts:109](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L109)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is GradientLight \| ColorLight

Whether the light can display color

#### Returns

this is GradientLight \| ColorLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfColor](../wiki/Light#iscapableofcolor)

#### Defined in

[src/structures/Light.ts:205](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L205)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| GradientLight \| ColorLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| GradientLight \| ColorLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfDimming](../wiki/Light#iscapableofdimming)

#### Defined in

[src/structures/Light.ts:182](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L182)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfGradient](../wiki/Light#iscapableofgradient)

#### Defined in

[src/structures/Light.ts:212](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L212)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| GradientLight \| ColorLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| GradientLight \| ColorLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfTemperature](../wiki/Light#iscapableoftemperature)

#### Defined in

[src/structures/Light.ts:196](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L196)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[Light](../wiki/Light).[isColor](../wiki/Light#iscolor)

#### Defined in

[src/structures/Light.ts:168](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L168)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[Light](../wiki/Light).[isDimmable](../wiki/Light#isdimmable)

#### Defined in

[src/structures/Light.ts:154](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L154)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[Light](../wiki/Light).[isGradient](../wiki/Light#isgradient)

#### Defined in

[src/structures/Light.ts:175](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L175)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[Light](../wiki/Light).[isOn](../wiki/Light#ison)

#### Defined in

[src/structures/Light.ts:147](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L147)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[Light](../wiki/Light).[isTemperature](../wiki/Light#istemperature)

#### Defined in

[src/structures/Light.ts:161](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L161)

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

[Light](../wiki/Light).[off](../wiki/Light#off)

#### Defined in

[src/structures/Light.ts:94](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L94)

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

[Light](../wiki/Light).[on](../wiki/Light#on)

#### Defined in

[src/structures/Light.ts:86](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L86)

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

[Light](../wiki/Light).[removeFromGroup](../wiki/Light#removefromgroup)

#### Defined in

[src/structures/Light.ts:137](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L137)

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

#### Defined in

[src/structures/DimmableLight.ts:35](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/DimmableLight.ts#L35)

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

[Light](../wiki/Light).[setName](../wiki/Light#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/NamedResource.ts#L19)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true, brightness: 100 });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | [`DimmableLightStateOptions`](../wiki/DimmableLightStateOptions) | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[Light](../wiki/Light).[state](../wiki/Light#state)

#### Defined in

[src/structures/DimmableLight.ts:24](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/DimmableLight.ts#L24)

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

[Light](../wiki/Light).[toggle](../wiki/Light#toggle)

#### Defined in

[src/structures/Light.ts:102](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L102)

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

[Light](../wiki/Light).[transform](../wiki/Light#transform)

#### Defined in

[src/structures/Light.ts:230](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L230)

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

[Light](../wiki/Light).[transformState](../wiki/Light#transformstate)

#### Defined in

[src/structures/Light.ts:236](https://github.com/S222em/hue.ts/blob/cfd6554/src/structures/Light.ts#L236)
