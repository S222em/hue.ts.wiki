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

- [constructor](../wiki/Group#constructor)

### Properties

- [bridge](../wiki/Group#bridge)
- [data](../wiki/Group#data)
- [lights](../wiki/Group#lights)
- [type](../wiki/Group#type)

### Accessors

- [groupedLight](../wiki/Group#groupedlight)
- [groupedLightId](../wiki/Group#groupedlightid)
- [id](../wiki/Group#id)
- [name](../wiki/Group#name)
- [scenes](../wiki/Group#scenes)

### Methods

- [\_clone](../wiki/Group#_clone)
- [\_edit](../wiki/Group#_edit)
- [\_patch](../wiki/Group#_patch)
- [\_update](../wiki/Group#_update)
- [addLight](../wiki/Group#addlight)
- [delete](../wiki/Group#delete)
- [edit](../wiki/Group#edit)
- [fetch](../wiki/Group#fetch)
- [isOn](../wiki/Group#ison)
- [isRoom](../wiki/Group#isroom)
- [isZone](../wiki/Group#iszone)
- [off](../wiki/Group#off)
- [on](../wiki/Group#on)
- [removeLight](../wiki/Group#removelight)
- [setName](../wiki/Group#setname)
- [state](../wiki/Group#state)
- [toggle](../wiki/Group#toggle)
- [transform](../wiki/Group#transform)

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

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Base.ts#L11)

___

### data

• **data**: `R`

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Base.ts#L15)

___

### lights

• `Abstract` **lights**: `Collection`<`string`, [`Light`](../wiki/Light)\>

Connected lights

#### Defined in

[src/structures/Group.ts:21](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L21)

___

### type

• `Abstract` **type**: [`ApiResourceType`](../wiki/ApiResourceType)

The type of this resource

#### Inherited from

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Resource.ts:11](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Resource.ts#L11)

## Accessors

### groupedLight

• `get` **groupedLight**(): [`GroupedLight`](../wiki/GroupedLight)

Connected grouped light

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Defined in

[src/structures/Group.ts:26](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L26)

___

### groupedLightId

• `get` **groupedLightId**(): `string`

Connected grouped light ID

#### Returns

`string`

#### Defined in

[src/structures/Group.ts:33](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L33)

___

### id

• `get` **id**(): `string`

The ID of this resource

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:16](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Resource.ts#L16)

___

### name

• `get` **name**(): `string`

The name of this resource

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:12](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/NamedResource.ts#L12)

___

### scenes

• `get` **scenes**(): `Collection`<`string`, [`Scene`](../wiki/Scene)\>

Connected scenes

#### Returns

`Collection`<`string`, [`Scene`](../wiki/Scene)\>

#### Defined in

[src/structures/Group.ts:40](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L40)

## Methods

### \_clone

▸ **_clone**(): [`Group`](../wiki/Group)<`R`\>

Clones this Base

**`internal`**

#### Returns

[`Group`](../wiki/Group)<`R`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Base.ts#L34)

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

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit)

#### Defined in

[src/structures/Group.ts:137](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L137)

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

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Base.ts#L26)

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

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Base.ts#L43)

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

#### Defined in

[src/structures/Group.ts:91](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L91)

___

### delete

▸ `Abstract` **delete**(): `Promise`<`void`\>

Deletes this group

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Group.ts:129](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L129)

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

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Group.ts:83](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L83)

___

### fetch

▸ `Abstract` **fetch**(): `Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Returns

`Promise`<[`Resource`](../wiki/Resource)<`any`\>\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch)

#### Defined in

[src/structures/Resource.ts:20](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Resource.ts#L20)

___

### isOn

▸ **isOn**(): `boolean`

Whether a light in the group is on

#### Returns

`boolean`

#### Defined in

[src/structures/Group.ts:108](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L108)

___

### isRoom

▸ **isRoom**(): this is Room

Whether this group is a room

#### Returns

this is Room

#### Defined in

[src/structures/Group.ts:115](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L115)

___

### isZone

▸ **isZone**(): this is Zone

Whether this group is a zone

#### Returns

this is Zone

#### Defined in

[src/structures/Group.ts:122](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L122)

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

[src/structures/Group.ts:56](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L56)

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

[src/structures/Group.ts:48](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L48)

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

#### Defined in

[src/structures/Group.ts:100](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L100)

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

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname)

#### Defined in

[src/structures/NamedResource.ts:19](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/NamedResource.ts#L19)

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

[src/structures/Group.ts:73](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L73)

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

[src/structures/Group.ts:64](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L64)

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

[src/structures/Group.ts:139](https://github.com/S222em/hue.ts/blob/0bd39f8/src/structures/Group.ts#L139)
