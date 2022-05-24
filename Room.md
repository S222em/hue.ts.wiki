# Class: Room

Represents a Hue room

## Hierarchy

- [`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom)\>

  ↳ **`Room`**

## Table of contents

### Constructors

- [constructor](../wiki/Room#constructor)

### Properties

- [bridge](../wiki/Room#bridge)
- [data](../wiki/Room#data)
- [type](../wiki/Room#type)

### Accessors

- [devices](../wiki/Room#devices)
- [groupedLight](../wiki/Room#groupedlight)
- [groupedLightId](../wiki/Room#groupedlightid)
- [id](../wiki/Room#id)
- [lights](../wiki/Room#lights)
- [name](../wiki/Room#name)
- [scenes](../wiki/Room#scenes)

### Methods

- [\_clone](../wiki/Room#_clone)
- [\_edit](../wiki/Room#_edit)
- [\_patch](../wiki/Room#_patch)
- [\_update](../wiki/Room#_update)
- [addLight](../wiki/Room#addlight)
- [delete](../wiki/Room#delete)
- [edit](../wiki/Room#edit)
- [fetch](../wiki/Room#fetch)
- [isOn](../wiki/Room#ison)
- [isRoom](../wiki/Room#isroom)
- [isZone](../wiki/Room#iszone)
- [off](../wiki/Room#off)
- [on](../wiki/Room#on)
- [removeLight](../wiki/Room#removelight)
- [setName](../wiki/Room#setname)
- [state](../wiki/Room#state)
- [toggle](../wiki/Room#toggle)
- [transform](../wiki/Room#transform)

## Constructors

### constructor

• **new Room**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Group](../wiki/Group).[constructor](../wiki/Group#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Group](../wiki/Group).[bridge](../wiki/Group#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiRoom`](../wiki/ApiRoom)

Raw data received from the API

#### Inherited from

[Group](../wiki/Group).[data](../wiki/Group#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L15)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Room`

The type of this resource

#### Overrides

[Group](../wiki/Group).[type](../wiki/Group#type)

#### Defined in

[src/structures/Room.ts:13](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Room.ts#L13)

## Accessors

### devices

• `get` **devices**(): `Collection`<`string`, [`Device`](../wiki/Device)\>

The connected devices

#### Returns

`Collection`<`string`, [`Device`](../wiki/Device)\>

#### Defined in

[src/structures/Room.ts:18](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Room.ts#L18)

___

### groupedLight

• `get` **groupedLight**(): [`GroupedLight`](../wiki/GroupedLight)

Connected grouped light

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

Group.groupedLight

#### Defined in

[src/structures/Group.ts:26](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L26)

___

### groupedLightId

• `get` **groupedLightId**(): `string`

Connected grouped light ID

#### Returns

`string`

#### Inherited from

Group.groupedLightId

#### Defined in

[src/structures/Group.ts:33](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L33)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

Group.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Resource.ts#L16)

___

### lights

• `get` **lights**(): `Collection`<`string`, [`Light`](../wiki/Light)\>

The connected lights

#### Returns

`Collection`<`string`, [`Light`](../wiki/Light)\>

#### Overrides

Group.lights

#### Defined in

[src/structures/Room.ts:27](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Room.ts#L27)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

Group.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/NamedResource.ts#L12)

___

### scenes

• `get` **scenes**(): `Collection`<`string`, [`Scene`](../wiki/Scene)\>

Connected scenes

#### Returns

`Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Inherited from

Group.scenes

#### Defined in

[src/structures/Group.ts:40](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L40)

## Methods

### \_clone

▸ **_clone**(): [`Room`](../wiki/Room)

Clones this Base

**`internal`**

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

[Group](../wiki/Group).[_clone](../wiki/Group#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` **_edit**(`data`): `Promise`<`void`\>

Edits this room with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiRoom`](../wiki/ApiRoom) |

#### Returns

`Promise`<`void`\>

#### Overrides

[Group](../wiki/Group).[_edit](../wiki/Group#_edit)

#### Defined in

[src/structures/Room.ts:58](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Room.ts#L58)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`ApiRoom`](../wiki/ApiRoom) | Data to patch |

#### Returns

`void`

#### Inherited from

[Group](../wiki/Group).[_patch](../wiki/Group#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`Room`](../wiki/Room)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

[Group](../wiki/Group).[_update](../wiki/Group#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Base.ts#L43)

___

### addLight

▸ **addLight**(`resolvable`): `Promise`<`void`\>

Adds a new light to this group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | [`LightResolvable`](../wiki/Exports#lightresolvable) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[addLight](../wiki/Group#addlight)

#### Defined in

[src/structures/Group.ts:91](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L91)

___

### delete

▸ **delete**(): `Promise`<`void`\>

Deletes this room

#### Returns

`Promise`<`void`\>

#### Overrides

[Group](../wiki/Group).[delete](../wiki/Group#delete)

#### Defined in

[src/structures/Room.ts:40](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Room.ts#L40)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this group with new data e.g. new name

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupOptions`](../wiki/GroupOptions) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[edit](../wiki/Group#edit)

#### Defined in

[src/structures/Group.ts:83](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L83)

___

### fetch

▸ **fetch**(): `Promise`<[`Room`](../wiki/Room)\>

Fetch this room from the bridge

#### Returns

`Promise`<[`Room`](../wiki/Room)\>

#### Overrides

[Group](../wiki/Group).[fetch](../wiki/Group#fetch)

#### Defined in

[src/structures/Room.ts:47](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Room.ts#L47)

___

### isOn

▸ **isOn**(): `boolean`

Whether a light in the group is on

#### Returns

`boolean`

#### Inherited from

[Group](../wiki/Group).[isOn](../wiki/Group#ison)

#### Defined in

[src/structures/Group.ts:108](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L108)

___

### isRoom

▸ **isRoom**(): this is Room

Whether this group is a room

#### Returns

this is Room

#### Inherited from

[Group](../wiki/Group).[isRoom](../wiki/Group#isroom)

#### Defined in

[src/structures/Group.ts:115](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L115)

___

### isZone

▸ **isZone**(): this is Zone

Whether this group is a zone

#### Returns

this is Zone

#### Inherited from

[Group](../wiki/Group).[isZone](../wiki/Group#iszone)

#### Defined in

[src/structures/Group.ts:122](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L122)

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

[Group](../wiki/Group).[off](../wiki/Group#off)

#### Defined in

[src/structures/Group.ts:56](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L56)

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

[Group](../wiki/Group).[on](../wiki/Group#on)

#### Defined in

[src/structures/Group.ts:48](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L48)

___

### removeLight

▸ **removeLight**(`resolvable`): `Promise`<`void`\>

Removes a light from this group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | [`LightResolvable`](../wiki/Exports#lightresolvable) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[removeLight](../wiki/Group#removelight)

#### Defined in

[src/structures/Group.ts:100](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L100)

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

[Group](../wiki/Group).[setName](../wiki/Group#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/NamedResource.ts#L19)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the group

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`LightStateOptions`](../wiki/LightStateOptions) |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[state](../wiki/Group#state)

#### Defined in

[src/structures/Group.ts:73](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L73)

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

[Group](../wiki/Group).[toggle](../wiki/Group#toggle)

#### Defined in

[src/structures/Group.ts:64](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L64)

___

### transform

▸ `Static` **transform**(`bridge`, `resolvable`, `options`): [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `resolvable` | `string` \| [`Room`](../wiki/Room) \| [`Zone`](../wiki/Zone) |
| `options` | [`GroupOptions`](../wiki/GroupOptions) |

#### Returns

[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)

#### Inherited from

[Group](../wiki/Group).[transform](../wiki/Group#transform)

#### Defined in

[src/structures/Group.ts:139](https://github.com/S222em/hue.ts/blob/b383aa3/src/structures/Group.ts#L139)
