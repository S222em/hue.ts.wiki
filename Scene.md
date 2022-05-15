# Class: Scene

Represents a Hue scene

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`ApiScene`](../wiki/ApiScene)\>

  ↳ **`Scene`**

## Table of contents

### Constructors

- [constructor](../wiki/Scene#constructor-1)

### Properties

- [actions](../wiki/Scene#actions-1)
- [bridge](../wiki/Scene#bridge-1)
- [data](../wiki/Scene#data-1)
- [type](../wiki/Scene#type-1)

### Accessors

- [group](../wiki/Scene#group-1)
- [groupId](../wiki/Scene#groupid-1)
- [id](../wiki/Scene#id-1)
- [name](../wiki/Scene#name-1)

### Methods

- [\_clone](../wiki/Scene#_clone-1)
- [\_edit](../wiki/Scene#_edit-1)
- [\_patch](../wiki/Scene#_patch-1)
- [\_update](../wiki/Scene#_update-1)
- [apply](../wiki/Scene#apply-1)
- [delete](../wiki/Scene#delete-1)
- [edit](../wiki/Scene#edit-1)
- [fetch](../wiki/Scene#fetch-1)
- [setActions](../wiki/Scene#setactions-1)
- [setName](../wiki/Scene#setname-1)
- [transform](../wiki/Scene#transform-1)

## Constructors

### constructor

• **new Scene**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor-1)

#### Defined in

[src/structures/Base.ts:17](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L17)

## Properties

### actions

• `Readonly` **actions**: [`SceneActionManager`](../wiki/SceneActionManager)

The actions to perform when the scene is activated

#### Defined in

[src/structures/Scene.ts:30](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L30)

___

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge-1)

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiScene`](../wiki/ApiScene)

Raw data received from the API

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data-1)

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L15)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Scene`

The type of this resource

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type-1)

#### Defined in

[src/structures/Scene.ts:26](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L26)

## Accessors

### group

• `get` **group**(): [`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)\>

The connected group

#### Returns

[`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)\>

#### Defined in

[src/structures/Scene.ts:35](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L35)

___

### groupId

• `get` **groupId**(): `string`

The connected group ID

#### Returns

`string`

#### Defined in

[src/structures/Scene.ts:42](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L42)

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

## Methods

### \_clone

▸ **_clone**(): [`Scene`](../wiki/Scene)

Clones this Base

**`internal`**

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone-1)

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L34)

___

### \_edit

▸ `Protected` **_edit**(`data`): `Promise`<`void`\>

Edits this scene with raw API data structure

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiScene`](../wiki/ApiScene) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[_edit](../wiki/NamedResource#_edit-1)

#### Defined in

[src/structures/Scene.ts:109](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L109)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Scene with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`ApiScene`](../wiki/ApiScene) | Data to patch |

#### Returns

`void`

#### Overrides

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch-1)

#### Defined in

[src/structures/Scene.ts:51](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L51)

___

### \_update

▸ **_update**(`data`): [`Scene`](../wiki/Scene)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update-1)

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Base.ts#L43)

___

### apply

▸ **apply**(`options?`): `Promise`<`void`\>

Applies this scene to the connected group

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`SceneApplyOptions`](../wiki/SceneApplyOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:62](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L62)

___

### delete

▸ **delete**(): `Promise`<`void`\>

Deletes this scene

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:91](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L91)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this scene e.g. new name

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`SceneOptions`](../wiki/SceneOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit-1)

#### Defined in

[src/structures/Scene.ts:76](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L76)

___

### fetch

▸ **fetch**(): `Promise`<[`Scene`](../wiki/Scene)\>

Fetches this Scene from the Bridge

#### Returns

`Promise`<[`Scene`](../wiki/Scene)\>

#### Overrides

[NamedResource](../wiki/NamedResource).[fetch](../wiki/NamedResource#fetch-1)

#### Defined in

[src/structures/Scene.ts:98](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L98)

___

### setActions

▸ **setActions**(`actions`): `Promise`<`void`\>

Edits the actions for this scenes activation

#### Parameters

| Name | Type |
| :------ | :------ |
| `actions` | [`SceneActionOptions`](../wiki/SceneActionOptions)[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:84](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L84)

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

### transform

▸ `Static` **transform**(`bridge`, `options`): [`ApiScene`](../wiki/ApiScene)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `options` | [`SceneOptions`](../wiki/SceneOptions) |

#### Returns

[`ApiScene`](../wiki/ApiScene)

#### Defined in

[src/structures/Scene.ts:113](https://github.com/S222em/hue.ts/blob/4b0d002/src/structures/Scene.ts#L113)
