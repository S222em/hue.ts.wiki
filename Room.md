# Class: Room

Represents a Hue room

## Hierarchy

- [`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom)\>

  ↳ **`Room`**

## Table of contents

### Constructors

- [constructor](../wiki/Room#constructor-1)

### Properties

- [bridge](../wiki/Room#bridge-1)
- [data](../wiki/Room#data-1)
- [type](../wiki/Room#type-1)

### Accessors

- [devices](../wiki/Room#devices-1)
- [groupedLight](../wiki/Room#groupedlight-1)
- [groupedLightId](../wiki/Room#groupedlightid-1)
- [id](../wiki/Room#id-1)
- [lights](../wiki/Room#lights-1)
- [name](../wiki/Room#name-1)
- [scenes](../wiki/Room#scenes-1)

### Methods

- [\_clone](../wiki/Room#_clone-1)
- [\_edit](../wiki/Room#_edit-1)
- [\_patch](../wiki/Room#_patch-1)
- [\_update](../wiki/Room#_update-1)
- [addLight](../wiki/Room#addlight-1)
- [delete](../wiki/Room#delete-1)
- [edit](../wiki/Room#edit-1)
- [fetch](../wiki/Room#fetch-1)
- [isOn](../wiki/Room#ison-1)
- [isRoom](../wiki/Room#isroom-1)
- [isZone](../wiki/Room#iszone-1)
- [off](../wiki/Room#off-1)
- [on](../wiki/Room#on-1)
- [removeLight](../wiki/Room#removelight-1)
- [setName](../wiki/Room#setname-1)
- [state](../wiki/Room#state-1)
- [toggle](../wiki/Room#toggle-1)
- [transform](../wiki/Room#transform-1)

## Constructors

### constructor

• **new Room**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Group](../wiki/Group).[constructor](../wiki/Group#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Group](../wiki/Group).[bridge](../wiki/Group#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiRoom`](../wiki/ApiRoom)

Raw data received from the API

#### Inherited from

[Group](../wiki/Group).[data](../wiki/Group#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L15)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Room`

The type of this resource

#### Overrides

[Group](../wiki/Group).[type](../wiki/Group#type-1)

#### Defined in

[src/structures/Room.ts:15](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Room.ts#L15)

## Accessors

### devices

• `get` **devices**(): `Collection`<`string`, [`Device`](../wiki/Device)\>

The connected devices

#### Returns

`Collection`<`string`, [`Device`](../wiki/Device)\>

#### Defined in

[src/structures/Room.ts:20](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Room.ts#L20)

___

### groupedLight

• `get` **groupedLight**(): [`GroupedLight`](../wiki/GroupedLight)

Connected grouped light

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

Group.groupedLight

#### Defined in

[src/structures/Group.ts:33](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L33)

___

### groupedLightId

• `get` **groupedLightId**(): `string`

Connected grouped light ID

#### Returns

`string`

#### Inherited from

Group.groupedLightId

#### Defined in

[src/structures/Group.ts:40](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L40)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

Group.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Resource.ts#L16)

___

### lights

• `get` **lights**(): `Collection`<`string`, [`Light`](../wiki/Light)\>

The connected lights

#### Returns

`Collection`<`string`, [`Light`](../wiki/Light)\>

#### Overrides

Group.lights

#### Defined in

[src/structures/Room.ts:29](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Room.ts#L29)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

Group.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/NamedResource.ts#L12)

___

### scenes

• `get` **scenes**(): `Collection`<`string`, [`Scene`](../wiki/Scene)\>

Connected scenes

#### Returns

`Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Inherited from

Group.scenes

#### Defined in

[src/structures/Group.ts:47](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L47)

## Methods

### \_clone

▸ **_clone**(): [`Room`](../wiki/Room)

Clones this Base

**`internal`**

#### Returns

[`Room`](../wiki/Room)

#### Inherited from

[Group](../wiki/Group).[_clone](../wiki/Group#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L34)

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

[Group](../wiki/Group).[_edit](../wiki/Group#_edit-1)

#### Defined in

[src/structures/Room.ts:60](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Room.ts#L60)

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

[Group](../wiki/Group).[_patch](../wiki/Group#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L26)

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

[Group](../wiki/Group).[_update](../wiki/Group#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Base.ts#L43)

___

### addLight

▸ **addLight**(`resolvable`): `Promise`<`void`\>

Adds a new light to this group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | [`LightResolvable`](../wiki/Exports#lightresolvable-1) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[addLight](../wiki/Group#addlight-1)

#### Defined in

[src/structures/Group.ts:98](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L98)

___

### delete

▸ **delete**(): `Promise`<`void`\>

Deletes this room

#### Returns

`Promise`<`void`\>

#### Overrides

[Group](../wiki/Group).[delete](../wiki/Group#delete-1)

#### Defined in

[src/structures/Room.ts:42](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Room.ts#L42)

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

[Group](../wiki/Group).[edit](../wiki/Group#edit-1)

#### Defined in

[src/structures/Group.ts:90](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L90)

___

### fetch

▸ **fetch**(): `Promise`<[`Room`](../wiki/Room)\>

Fetch this room from the bridge

#### Returns

`Promise`<[`Room`](../wiki/Room)\>

#### Overrides

[Group](../wiki/Group).[fetch](../wiki/Group#fetch-1)

#### Defined in

[src/structures/Room.ts:49](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Room.ts#L49)

___

### isOn

▸ **isOn**(): `boolean`

Whether a light in the group is on

#### Returns

`boolean`

#### Inherited from

[Group](../wiki/Group).[isOn](../wiki/Group#ison-1)

#### Defined in

[src/structures/Group.ts:115](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L115)

___

### isRoom

▸ **isRoom**(): this is Room

Whether this group is a room

#### Returns

this is Room

#### Inherited from

[Group](../wiki/Group).[isRoom](../wiki/Group#isroom-1)

#### Defined in

[src/structures/Group.ts:122](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L122)

___

### isZone

▸ **isZone**(): this is Zone

Whether this group is a zone

#### Returns

this is Zone

#### Inherited from

[Group](../wiki/Group).[isZone](../wiki/Group#iszone-1)

#### Defined in

[src/structures/Group.ts:129](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L129)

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

[Group](../wiki/Group).[off](../wiki/Group#off-1)

#### Defined in

[src/structures/Group.ts:63](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L63)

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

[Group](../wiki/Group).[on](../wiki/Group#on-1)

#### Defined in

[src/structures/Group.ts:55](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L55)

___

### removeLight

▸ **removeLight**(`resolvable`): `Promise`<`void`\>

Removes a light from this group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | [`LightResolvable`](../wiki/Exports#lightresolvable-1) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[removeLight](../wiki/Group#removelight-1)

#### Defined in

[src/structures/Group.ts:107](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L107)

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

[Group](../wiki/Group).[setName](../wiki/Group#setname-1)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/NamedResource.ts#L19)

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

[Group](../wiki/Group).[state](../wiki/Group#state-1)

#### Defined in

[src/structures/Group.ts:80](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L80)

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

[Group](../wiki/Group).[toggle](../wiki/Group#toggle-1)

#### Defined in

[src/structures/Group.ts:71](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L71)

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

[Group](../wiki/Group).[transform](../wiki/Group#transform-1)

#### Defined in

[src/structures/Group.ts:146](https://github.com/S222em/hue.ts/blob/fff92cf/src/structures/Group.ts#L146)
