# Class: Group<R\>

Base for a Hue room or zone

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone) = [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone) |

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<`R`\>

  ↳ **`Group`**

  ↳↳ [`Room`](../wiki/Room)

  ↳↳ [`Zone`](../wiki/Zone)

## Table of contents

### Constructors

- [constructor](../wiki/Group#constructor-1)

### Properties

- [bridge](../wiki/Group#bridge-1)
- [data](../wiki/Group#data-1)
- [lights](../wiki/Group#lights-1)
- [type](../wiki/Group#type-1)

### Accessors

- [groupedLight](../wiki/Group#groupedlight-1)
- [groupedLightId](../wiki/Group#groupedlightid-1)
- [id](../wiki/Group#id-1)
- [name](../wiki/Group#name-1)
- [scenes](../wiki/Group#scenes-1)

### Methods

- [\_clone](../wiki/Group#_clone-1)
- [\_edit](../wiki/Group#_edit-1)
- [\_patch](../wiki/Group#_patch-1)
- [\_update](../wiki/Group#_update-1)
- [addLight](../wiki/Group#addlight-1)
- [delete](../wiki/Group#delete-1)
- [edit](../wiki/Group#edit-1)
- [fetch](../wiki/Group#fetch-1)
- [isOn](../wiki/Group#ison-1)
- [isRoom](../wiki/Group#isroom-1)
- [isZone](../wiki/Group#iszone-1)
- [off](../wiki/Group#off-1)
- [on](../wiki/Group#on-1)
- [removeLight](../wiki/Group#removelight-1)
- [setName](../wiki/Group#setname-1)
- [state](../wiki/Group#state-1)
- [toggle](../wiki/Group#toggle-1)
- [transform](../wiki/Group#transform-1)

## Constructors

### constructor

• **new Group**<`R`\>(`bridge`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone) = [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L11)

___

### data

• **data**: `R`

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L15)

___

### lights

• `Abstract` **lights**: `Collection`<`string`, [`Light`](../wiki/Light)\>

Connected lights

#### Defined in

[src/structures/Group.ts:28](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L28)

___

### type

• `Abstract` **type**: [`ApiResourceType`](../wiki/ApiResourceType)

The type of this resource

#### Inherited from

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type-1)

#### Defined in

[src/structures/Resource.ts:11](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Resource.ts#L11)

## Accessors

### groupedLight

• `get` **groupedLight**(): [`GroupedLight`](../wiki/GroupedLight)

Connected grouped light

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Defined in

[src/structures/Group.ts:33](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L33)

___

### groupedLightId

• `get` **groupedLightId**(): `string`

Connected grouped light ID

#### Returns

`string`

#### Defined in

[src/structures/Group.ts:40](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L40)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/NamedResource.ts#L12)

___

### scenes

• `get` **scenes**(): `Collection`<`string`, [`Scene`](../wiki/Scene)\>

Connected scenes

#### Returns

`Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Defined in

[src/structures/Group.ts:47](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L47)

## Methods

### \_clone

▸ **_clone**(): [`Group`](../wiki/Group)<`R`\>

Clones this Base

**`internal`**

#### Returns

[`Group`](../wiki/Group)<`R`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` `Abstract` **_edit**(`data`): `Promise`<`void`\>

Edits this group with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit-1)

#### Defined in

[src/structures/Group.ts:144](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L144)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `R` | Data to patch |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`Group`](../wiki/Group)<`R`\>

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Group`](../wiki/Group)<`R`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L43)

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

#### Defined in

[src/structures/Group.ts:98](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L98)

___

### delete

▸ `Abstract` **delete**(): `Promise`<`void`\>

Deletes this group

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Group.ts:136](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L136)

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

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit-1)

#### Defined in

[src/structures/Group.ts:90](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L90)

___

### fetch

▸ `Abstract` **fetch**(): `Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Returns

`Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch-1)

#### Defined in

[src/structures/Resource.ts:20](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Resource.ts#L20)

___

### isOn

▸ **isOn**(): `boolean`

Whether a light in the group is on

#### Returns

`boolean`

#### Defined in

[src/structures/Group.ts:115](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L115)

___

### isRoom

▸ **isRoom**(): this is Room

Whether this group is a room

#### Returns

this is Room

#### Defined in

[src/structures/Group.ts:122](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L122)

___

### isZone

▸ **isZone**(): this is Zone

Whether this group is a zone

#### Returns

this is Zone

#### Defined in

[src/structures/Group.ts:129](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L129)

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

#### Defined in

[src/structures/Group.ts:63](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L63)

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

#### Defined in

[src/structures/Group.ts:55](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L55)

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

#### Defined in

[src/structures/Group.ts:107](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L107)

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

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname-1)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/NamedResource.ts#L19)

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

#### Defined in

[src/structures/Group.ts:80](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L80)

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

#### Defined in

[src/structures/Group.ts:71](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L71)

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

#### Defined in

[src/structures/Group.ts:146](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Group.ts#L146)
