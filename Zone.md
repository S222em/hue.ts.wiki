# Class: Zone

Represents a Hue zone

## Hierarchy

- [`Group`](../wiki/Group)<[`ApiZone`](../wiki/ApiZone)\>

  ↳ **`Zone`**

## Table of contents

### Constructors

- [constructor](../wiki/Zone#constructor-1)

### Properties

- [bridge](../wiki/Zone#bridge-1)
- [data](../wiki/Zone#data-1)
- [type](../wiki/Zone#type-1)

### Accessors

- [groupedLight](../wiki/Zone#groupedlight-1)
- [groupedLightId](../wiki/Zone#groupedlightid-1)
- [id](../wiki/Zone#id-1)
- [lights](../wiki/Zone#lights-1)
- [name](../wiki/Zone#name-1)
- [scenes](../wiki/Zone#scenes-1)

### Methods

- [\_clone](../wiki/Zone#_clone-1)
- [\_edit](../wiki/Zone#_edit-1)
- [\_patch](../wiki/Zone#_patch-1)
- [\_update](../wiki/Zone#_update-1)
- [addLight](../wiki/Zone#addlight-1)
- [applyScene](../wiki/Zone#applyscene-1)
- [delete](../wiki/Zone#delete-1)
- [edit](../wiki/Zone#edit-1)
- [fetch](../wiki/Zone#fetch-1)
- [isOn](../wiki/Zone#ison-1)
- [isRoom](../wiki/Zone#isroom-1)
- [isZone](../wiki/Zone#iszone-1)
- [off](../wiki/Zone#off-1)
- [on](../wiki/Zone#on-1)
- [removeLight](../wiki/Zone#removelight-1)
- [setName](../wiki/Zone#setname-1)
- [state](../wiki/Zone#state-1)
- [toggle](../wiki/Zone#toggle-1)

## Constructors

### constructor

• **new Zone**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Group](../wiki/Group).[constructor](../wiki/Group#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Group](../wiki/Group).[bridge](../wiki/Group#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiZone`](../wiki/ApiZone)

Raw data received from the API

#### Inherited from

[Group](../wiki/Group).[data](../wiki/Group#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L15)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Zone`

The type of this resource

#### Overrides

[Group](../wiki/Group).[type](../wiki/Group#type-1)

#### Defined in

[src/structures/Zone.ts:14](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Zone.ts#L14)

## Accessors

### groupedLight

• `get` **groupedLight**(): [`GroupedLight`](../wiki/GroupedLight)

Connected grouped light

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

Group.groupedLight

#### Defined in

[src/structures/Group.ts:35](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L35)

___

### groupedLightId

• `get` **groupedLightId**(): `string`

Connected grouped light ID

#### Returns

`string`

#### Inherited from

Group.groupedLightId

#### Defined in

[src/structures/Group.ts:42](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L42)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

Group.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Resource.ts#L16)

___

### lights

• `get` **lights**(): `Collection`<`string`, [`Light`](../wiki/Light)\>

The connected lights

#### Returns

`Collection`<`string`, [`Light`](../wiki/Light)\>

#### Overrides

Group.lights

#### Defined in

[src/structures/Zone.ts:19](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Zone.ts#L19)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

Group.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/NamedResource.ts#L12)

___

### scenes

• `get` **scenes**(): `Collection`<`string`, [`Scene`](../wiki/Scene)\>

Connected scenes

#### Returns

`Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Inherited from

Group.scenes

#### Defined in

[src/structures/Group.ts:49](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L49)

## Methods

### \_clone

▸ **_clone**(): [`Zone`](../wiki/Zone)

Clones this Base

**`internal`**

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[Group](../wiki/Group).[_clone](../wiki/Group#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` **_edit**(`data`): `Promise`<`void`\>

Edits this zone with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiZone`](../wiki/ApiZone) |

#### Returns

`Promise`<`void`\>

#### Overrides

[Group](../wiki/Group).[_edit](../wiki/Group#_edit-1)

#### Defined in

[src/structures/Zone.ts:46](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Zone.ts#L46)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`ApiZone`](../wiki/ApiZone) | Data to patch |

#### Returns

`void`

#### Inherited from

[Group](../wiki/Group).[_patch](../wiki/Group#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`Zone`](../wiki/Zone)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[Group](../wiki/Group).[_update](../wiki/Group#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Base.ts#L43)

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

[src/structures/Group.ts:110](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L110)

___

### applyScene

▸ **applyScene**(`resolvable`, `options?`): `Promise`<`void`\>

Applies a scene to the lights in this group

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | [`SceneResolvable`](../wiki/Exports#sceneresolvable-1) |
| `options?` | [`SceneApplyOptions`](../wiki/SceneApplyOptions) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[applyScene](../wiki/Group#applyscene-1)

#### Defined in

[src/structures/Group.ts:93](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L93)

___

### delete

▸ **delete**(): `Promise`<`void`\>

Deletes this zone

#### Returns

`Promise`<`void`\>

#### Overrides

[Group](../wiki/Group).[delete](../wiki/Group#delete-1)

#### Defined in

[src/structures/Zone.ts:28](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Zone.ts#L28)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this group with new data e.g. new name

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupEditOptions`](../wiki/GroupEditOptions) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[edit](../wiki/Group#edit-1)

#### Defined in

[src/structures/Group.ts:102](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L102)

___

### fetch

▸ **fetch**(): `Promise`<[`Zone`](../wiki/Zone)\>

Fetches this Zone from the Bridge

#### Returns

`Promise`<[`Zone`](../wiki/Zone)\>

#### Overrides

[Group](../wiki/Group).[fetch](../wiki/Group#fetch-1)

#### Defined in

[src/structures/Zone.ts:35](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Zone.ts#L35)

___

### isOn

▸ **isOn**(): `boolean`

Whether a light in the group is on

#### Returns

`boolean`

#### Inherited from

[Group](../wiki/Group).[isOn](../wiki/Group#ison-1)

#### Defined in

[src/structures/Group.ts:127](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L127)

___

### isRoom

▸ **isRoom**(): this is Room

Whether this group is a room

#### Returns

this is Room

#### Inherited from

[Group](../wiki/Group).[isRoom](../wiki/Group#isroom-1)

#### Defined in

[src/structures/Group.ts:134](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L134)

___

### isZone

▸ **isZone**(): this is Zone

Whether this group is a zone

#### Returns

this is Zone

#### Inherited from

[Group](../wiki/Group).[isZone](../wiki/Group#iszone-1)

#### Defined in

[src/structures/Group.ts:141](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L141)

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

[src/structures/Group.ts:65](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L65)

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

[src/structures/Group.ts:57](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L57)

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

[src/structures/Group.ts:119](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L119)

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

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/NamedResource.ts#L19)

___

### state

▸ **state**(`state`, `transitionOptions?`): `Promise`<`void`\>

Edits the state of the group

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`GroupStateOptions`](../wiki/GroupStateOptions) |
| `transitionOptions?` | [`TransitionOptions`](../wiki/TransitionOptions) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Group](../wiki/Group).[state](../wiki/Group#state-1)

#### Defined in

[src/structures/Group.ts:82](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L82)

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

[src/structures/Group.ts:73](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Group.ts#L73)
