# Class: DimmableLight

Represents a Hue light capable of dimming

## Hierarchy

- [`Light`](../wiki/Light)

  ↳ **`DimmableLight`**

  ↳↳ [`TemperatureLight`](../wiki/TemperatureLight)

## Table of contents

### Constructors

- [constructor](../wiki/DimmableLight#constructor-1)

### Properties

- [bridge](../wiki/DimmableLight#bridge-1)
- [capabilities](../wiki/DimmableLight#capabilities-1)
- [data](../wiki/DimmableLight#data-1)
- [extendedType](../wiki/DimmableLight#extendedtype-1)
- [type](../wiki/DimmableLight#type-1)

### Accessors

- [brightness](../wiki/DimmableLight#brightness-1)
- [device](../wiki/DimmableLight#device-1)
- [deviceId](../wiki/DimmableLight#deviceid-1)
- [id](../wiki/DimmableLight#id-1)
- [name](../wiki/DimmableLight#name-1)
- [room](../wiki/DimmableLight#room-1)
- [roomId](../wiki/DimmableLight#roomid-1)
- [zones](../wiki/DimmableLight#zones-1)

### Methods

- [\_clone](../wiki/DimmableLight#_clone-1)
- [\_edit](../wiki/DimmableLight#_edit-1)
- [\_patch](../wiki/DimmableLight#_patch-1)
- [\_update](../wiki/DimmableLight#_update-1)
- [addToGroup](../wiki/DimmableLight#addtogroup-1)
- [edit](../wiki/DimmableLight#edit-1)
- [fetch](../wiki/DimmableLight#fetch-1)
- [isCapableOfColor](../wiki/DimmableLight#iscapableofcolor-1)
- [isCapableOfDimming](../wiki/DimmableLight#iscapableofdimming-1)
- [isCapableOfGradient](../wiki/DimmableLight#iscapableofgradient-1)
- [isCapableOfTemperature](../wiki/DimmableLight#iscapableoftemperature-1)
- [isColor](../wiki/DimmableLight#iscolor-1)
- [isDimmable](../wiki/DimmableLight#isdimmable-1)
- [isGradient](../wiki/DimmableLight#isgradient-1)
- [isOn](../wiki/DimmableLight#ison-1)
- [isTemperature](../wiki/DimmableLight#istemperature-1)
- [off](../wiki/DimmableLight#off-1)
- [on](../wiki/DimmableLight#on-1)
- [removeFromGroup](../wiki/DimmableLight#removefromgroup-1)
- [setBrightness](../wiki/DimmableLight#setbrightness-1)
- [setName](../wiki/DimmableLight#setname-1)
- [state](../wiki/DimmableLight#state-1)
- [toggle](../wiki/DimmableLight#toggle-1)
- [transform](../wiki/DimmableLight#transform-1)
- [transformState](../wiki/DimmableLight#transformstate-1)

## Constructors

### constructor

• **new DimmableLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Light](../wiki/Light).[constructor](../wiki/Light#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Light](../wiki/Light).[bridge](../wiki/Light#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Base.ts#L11)

___

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

Capabilities e.g. color range

#### Inherited from

[Light](../wiki/Light).[capabilities](../wiki/Light#capabilities-1)

#### Defined in

[src/structures/Light.ts:52](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L52)

___

### data

• **data**: [`ApiLight`](../wiki/ApiLight)

Raw data received from the API

#### Inherited from

[Light](../wiki/Light).[data](../wiki/Light#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Base.ts#L15)

___

### extendedType

• **extendedType**: [`LightExtendedType`](../wiki/LightExtendedType) = `LightExtendedType.Dimmable`

Extended type of the light e.g. color

#### Overrides

[Light](../wiki/Light).[extendedType](../wiki/Light#extendedtype-1)

#### Defined in

[src/structures/DimmableLight.ts:8](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/DimmableLight.ts#L8)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Light`

The type of this resource

#### Inherited from

[Light](../wiki/Light).[type](../wiki/Light#type-1)

#### Defined in

[src/structures/Light.ts:44](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L44)

## Accessors

### brightness

• `get` **brightness**(): `number`

Current brightness

#### Returns

`number`

#### Defined in

[src/structures/DimmableLight.ts:13](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/DimmableLight.ts#L13)

___

### device

• `get` **device**(): [`Device`](../wiki/Device)

Connected device

#### Returns

[`Device`](../wiki/Device)

#### Inherited from

Light.device

#### Defined in

[src/structures/Light.ts:57](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L57)

___

### deviceId

• `get` **deviceId**(): `string`

Connected device id

#### Returns

`string`

#### Inherited from

Light.deviceId

#### Defined in

[src/structures/Light.ts:64](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L64)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

Light.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

Light.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/NamedResource.ts#L12)

___

### room

• `get` **room**(): [`Room`](../wiki/Room)

Connected room

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

Light.room

#### Defined in

[src/structures/Light.ts:71](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L71)

___

### roomId

• `get` **roomId**(): `string`

Connected room ID

#### Returns

`string`

#### Inherited from

Light.roomId

#### Defined in

[src/structures/Light.ts:80](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L80)

___

### zones

• `get` **zones**(): `Collection`<`string`, [`Zone`](../wiki/Zone)\>

Connected zones

#### Returns

`Collection`<`string`, [`Zone`](../wiki/Zone)\>

#### Inherited from

Light.zones

#### Defined in

[src/structures/Light.ts:87](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L87)

## Methods

### \_clone

▸ **_clone**(): [`DimmableLight`](../wiki/DimmableLight)

Clones this Base

**`internal`**

#### Returns

[`DimmableLight`](../wiki/DimmableLight)

#### Inherited from

[Light](../wiki/Light).[_clone](../wiki/Light#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Base.ts#L34)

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

[Light](../wiki/Light).[_edit](../wiki/Light#_edit-1)

#### Defined in

[src/structures/Light.ts:245](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L245)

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

[Light](../wiki/Light).[_patch](../wiki/Light#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Base.ts#L26)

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

[Light](../wiki/Light).[_update](../wiki/Light#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Base.ts#L43)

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

[Light](../wiki/Light).[addToGroup](../wiki/Light#addtogroup-1)

#### Defined in

[src/structures/Light.ts:148](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L148)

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

[Light](../wiki/Light).[edit](../wiki/Light#edit-1)

#### Defined in

[src/structures/Light.ts:140](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L140)

___

### fetch

▸ **fetch**(): `Promise`<[`Light`](../wiki/Light)\>

Fetch this light from the bridge

#### Returns

`Promise`<[`Light`](../wiki/Light)\>

#### Inherited from

[Light](../wiki/Light).[fetch](../wiki/Light#fetch-1)

#### Defined in

[src/structures/Light.ts:131](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L131)

___

### isCapableOfColor

▸ **isCapableOfColor**(): this is ColorLight \| GradientLight

Whether the light can display color

#### Returns

this is ColorLight \| GradientLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfColor](../wiki/Light#iscapableofcolor-1)

#### Defined in

[src/structures/Light.ts:227](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L227)

___

### isCapableOfDimming

▸ **isCapableOfDimming**(): this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

Whether the light can do dimming

#### Returns

this is DimmableLight \| TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfDimming](../wiki/Light#iscapableofdimming-1)

#### Defined in

[src/structures/Light.ts:204](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L204)

___

### isCapableOfGradient

▸ **isCapableOfGradient**(): this is GradientLight

Whether the light is capable of gradient

#### Returns

this is GradientLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfGradient](../wiki/Light#iscapableofgradient-1)

#### Defined in

[src/structures/Light.ts:234](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L234)

___

### isCapableOfTemperature

▸ **isCapableOfTemperature**(): this is TemperatureLight \| ColorLight \| GradientLight

Whether the light can display temperature

#### Returns

this is TemperatureLight \| ColorLight \| GradientLight

#### Inherited from

[Light](../wiki/Light).[isCapableOfTemperature](../wiki/Light#iscapableoftemperature-1)

#### Defined in

[src/structures/Light.ts:218](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L218)

___

### isColor

▸ **isColor**(): this is ColorLight

Whether the light is a ColorLight

#### Returns

this is ColorLight

#### Inherited from

[Light](../wiki/Light).[isColor](../wiki/Light#iscolor-1)

#### Defined in

[src/structures/Light.ts:190](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L190)

___

### isDimmable

▸ **isDimmable**(): this is DimmableLight

Whether the light is a DimmableLight

#### Returns

this is DimmableLight

#### Inherited from

[Light](../wiki/Light).[isDimmable](../wiki/Light#isdimmable-1)

#### Defined in

[src/structures/Light.ts:176](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L176)

___

### isGradient

▸ **isGradient**(): this is GradientLight

Whether the light is a GradientLight

#### Returns

this is GradientLight

#### Inherited from

[Light](../wiki/Light).[isGradient](../wiki/Light#isgradient-1)

#### Defined in

[src/structures/Light.ts:197](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L197)

___

### isOn

▸ **isOn**(): `boolean`

Whether the light is on

#### Returns

`boolean`

#### Inherited from

[Light](../wiki/Light).[isOn](../wiki/Light#ison-1)

#### Defined in

[src/structures/Light.ts:169](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L169)

___

### isTemperature

▸ **isTemperature**(): this is TemperatureLight

Whether the light is a TemperatureLight

#### Returns

this is TemperatureLight

#### Inherited from

[Light](../wiki/Light).[isTemperature](../wiki/Light#istemperature-1)

#### Defined in

[src/structures/Light.ts:183](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L183)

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

[Light](../wiki/Light).[off](../wiki/Light#off-1)

#### Defined in

[src/structures/Light.ts:116](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L116)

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

[Light](../wiki/Light).[on](../wiki/Light#on-1)

#### Defined in

[src/structures/Light.ts:108](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L108)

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

[Light](../wiki/Light).[removeFromGroup](../wiki/Light#removefromgroup-1)

#### Defined in

[src/structures/Light.ts:159](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L159)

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

[src/structures/DimmableLight.ts:38](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/DimmableLight.ts#L38)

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

[Light](../wiki/Light).[setName](../wiki/Light#setname-1)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/NamedResource.ts#L19)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the light

**`example`**
light.state({ on: true, brightness: 100 });

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `state` | `Pick`<[`LightStateOptions`](../wiki/LightStateOptions), ``"on"`` \| ``"brightness"``\> | New state for the light |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |  |

#### Returns

`Promise`<`void`\>

#### Overrides

[Light](../wiki/Light).[state](../wiki/Light#state-1)

#### Defined in

[src/structures/DimmableLight.ts:24](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/DimmableLight.ts#L24)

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

[Light](../wiki/Light).[toggle](../wiki/Light#toggle-1)

#### Defined in

[src/structures/Light.ts:124](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L124)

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

[Light](../wiki/Light).[transform](../wiki/Light#transform-1)

#### Defined in

[src/structures/Light.ts:252](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L252)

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

[Light](../wiki/Light).[transformState](../wiki/Light#transformstate-1)

#### Defined in

[src/structures/Light.ts:258](https://github.com/S222em/hue.ts/blob/0ee5950/src/structures/Light.ts#L258)
