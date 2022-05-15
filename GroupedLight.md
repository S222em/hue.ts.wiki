# Class: GroupedLight

Represents a Hue grouped light

## Hierarchy

- [`Resource`](../wiki/Resource)<[`ApiGroupedLight`](../wiki/ApiGroupedLight)\>

  ↳ **`GroupedLight`**

## Table of contents

### Constructors

- [constructor](../wiki/GroupedLight#constructor-1)

### Properties

- [bridge](../wiki/GroupedLight#bridge-1)
- [data](../wiki/GroupedLight#data-1)
- [type](../wiki/GroupedLight#type-1)

### Accessors

- [group](../wiki/GroupedLight#group-1)
- [groupId](../wiki/GroupedLight#groupid-1)
- [id](../wiki/GroupedLight#id-1)

### Methods

- [\_clone](../wiki/GroupedLight#_clone-1)
- [\_edit](../wiki/GroupedLight#_edit-1)
- [\_patch](../wiki/GroupedLight#_patch-1)
- [\_update](../wiki/GroupedLight#_update-1)
- [fetch](../wiki/GroupedLight#fetch-1)
- [isOn](../wiki/GroupedLight#ison-1)
- [off](../wiki/GroupedLight#off-1)
- [on](../wiki/GroupedLight#on-1)
- [state](../wiki/GroupedLight#state-1)
- [toggle](../wiki/GroupedLight#toggle-1)
- [transformState](../wiki/GroupedLight#transformstate-1)

## Constructors

### constructor

• **new GroupedLight**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[Resource](../wiki/Resource).[constructor](../wiki/Resource#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L17)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[Resource](../wiki/Resource).[bridge](../wiki/Resource#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiGroupedLight`](../wiki/ApiGroupedLight)

Raw data received from the API

#### Inherited from

[Resource](../wiki/Resource).[data](../wiki/Resource#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L15)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.GroupedLight`

The type of this resource

#### Overrides

[Resource](../wiki/Resource).[type](../wiki/Resource#type-1)

#### Defined in

[src/structures/GroupedLight.ts:16](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L16)

## Accessors

### group

• `get` **group**(): [`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)\>

Connected group

#### Returns

[`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)\>

#### Defined in

[src/structures/GroupedLight.ts:28](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L28)

___

### groupId

• `get` **groupId**(): `string`

Connected group ID

#### Returns

`string`

#### Defined in

[src/structures/GroupedLight.ts:41](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L41)

___

### id

• `get` **id**(): `string`

ID of this grouped light

#### Returns

`string`

#### Overrides

Resource.id

#### Defined in

[src/structures/GroupedLight.ts:21](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L21)

## Methods

### \_clone

▸ **_clone**(): [`GroupedLight`](../wiki/GroupedLight)

Clones this Base

**`internal`**

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[Resource](../wiki/Resource).[_clone](../wiki/Resource#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` **_edit**(`data`): `Promise`<`void`\>

Edits this group light with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiGroupedLight`](../wiki/ApiGroupedLight) |

#### Returns

`Promise`<`void`\>

#### Overrides

[Resource](../wiki/Resource).[_edit](../wiki/Resource#_edit-1)

#### Defined in

[src/structures/GroupedLight.ts:97](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L97)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`ApiGroupedLight`](../wiki/ApiGroupedLight) | Data to patch |

#### Returns

`void`

#### Inherited from

[Resource](../wiki/Resource).[_patch](../wiki/Resource#_patch-1)

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`GroupedLight`](../wiki/GroupedLight)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`GroupedLight`](../wiki/GroupedLight)

#### Inherited from

[Resource](../wiki/Resource).[_update](../wiki/Resource#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L43)

___

### fetch

▸ **fetch**(): `Promise`<[`GroupedLight`](../wiki/GroupedLight)\>

Fetch this grouped light from the bridge

#### Returns

`Promise`<[`GroupedLight`](../wiki/GroupedLight)\>

#### Overrides

[Resource](../wiki/Resource).[fetch](../wiki/Resource#fetch-1)

#### Defined in

[src/structures/GroupedLight.ts:79](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L79)

___

### isOn

▸ **isOn**(): `boolean`

Whether a light in the group is on

#### Returns

`boolean`

#### Defined in

[src/structures/GroupedLight.ts:87](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L87)

___

### off

▸ **off**(): `Promise`<`void`\>

Edits the on state of all lights to false

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:65](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L65)

___

### on

▸ **on**(): `Promise`<`void`\>

Edits the on state of all lights to true

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:58](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L58)

___

### state

▸ **state**(`state`): `Promise`<`void`\>

Edits the state of this grouped light

**`example`**
groupedLight.state({ on: true });

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`GroupedLightStateOptions`](../wiki/Exports#groupedlightstateoptions-1) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:51](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L51)

___

### toggle

▸ **toggle**(): `Promise`<`void`\>

Toggles the on state of all lights

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/GroupedLight.ts:72](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L72)

___

### transformState

▸ `Static` **transformState**(`options`): [`ApiGroupedLight`](../wiki/ApiGroupedLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupedLightStateOptions`](../wiki/Exports#groupedlightstateoptions-1) |

#### Returns

[`ApiGroupedLight`](../wiki/ApiGroupedLight)

#### Defined in

[src/structures/GroupedLight.ts:101](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/GroupedLight.ts#L101)
