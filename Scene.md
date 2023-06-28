# Class: Scene

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`Scene`](../wiki/ResourceType#scene)\>

  ↳ **`Scene`**

## Table of contents

### Constructors

- [constructor](../wiki/Scene#constructor)

### Properties

- [data](../wiki/Scene#data)
- [hue](../wiki/Scene#hue)
- [type](../wiki/Scene#type)

### Accessors

- [actions](../wiki/Scene#actions)
- [archeType](../wiki/Scene#archetype)
- [groupId](../wiki/Scene#groupid)
- [id](../wiki/Scene#id)
- [identifier](../wiki/Scene#identifier)
- [manager](../wiki/Scene#manager)
- [name](../wiki/Scene#name)
- [speed](../wiki/Scene#speed)

### Methods

- [\_clone](../wiki/Scene#_clone)
- [\_patch](../wiki/Scene#_patch)
- [\_update](../wiki/Scene#_update)
- [actionFor](../wiki/Scene#actionfor)
- [createActionFor](../wiki/Scene#createactionfor)
- [delete](../wiki/Scene#delete)
- [edit](../wiki/Scene#edit)
- [editActionFor](../wiki/Scene#editactionfor)
- [isType](../wiki/Scene#istype)
- [recall](../wiki/Scene#recall)
- [setActions](../wiki/Scene#setactions)
- [setArcheType](../wiki/Scene#setarchetype)
- [setName](../wiki/Scene#setname)

## Constructors

### constructor

• **new Scene**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Hue`](../wiki/Hue) |
| `data` | `SceneGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  } |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/NamedResource.ts:15](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L15)

## Properties

### data

• **data**: `SceneGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  }

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L13)

___

### hue

• `Readonly` **hue**: [`Hue`](../wiki/Hue)

#### Inherited from

[NamedResource](../wiki/NamedResource).[hue](../wiki/NamedResource#hue)

#### Defined in

[src/structures/Resource.ts:51](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L51)

___

### type

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Scene`

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Scene.ts:52](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L52)

## Accessors

### actions

• `get` **actions**(): [`SceneAction`](../wiki/SceneAction)[]

#### Returns

[`SceneAction`](../wiki/SceneAction)[]

#### Defined in

[src/structures/Scene.ts:62](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L62)

___

### archeType

• `get` **archeType**(): [`ArcheType`](../wiki/ArcheType)

#### Returns

[`ArcheType`](../wiki/ArcheType)

#### Inherited from

NamedResource.archeType

#### Defined in

[src/structures/NamedResource.ts:24](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L24)

___

### groupId

• `get` **groupId**(): `string`

#### Returns

`string`

#### Defined in

[src/structures/Scene.ts:58](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L58)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L56)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ResourceType`](../wiki/ResourceType)\>

#### Inherited from

NamedResource.identifier

#### Defined in

[src/structures/Resource.ts:60](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L60)

___

### manager

• `get` **manager**(): [`SceneManager`](../wiki/SceneManager)

#### Returns

[`SceneManager`](../wiki/SceneManager)

#### Overrides

NamedResource.manager

#### Defined in

[src/structures/Scene.ts:54](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L54)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:20](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L20)

___

### speed

• `get` **speed**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/Scene.ts:77](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L77)

## Methods

### \_clone

▸ **_clone**(): [`Scene`](../wiki/Scene)

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L77)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`SceneGet`\> |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`Scene`](../wiki/Scene)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`SceneGet`\> |

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L81)

___

### actionFor

▸ **actionFor**(`id`): `undefined` \| [`SceneAction`](../wiki/SceneAction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

`undefined` \| [`SceneAction`](../wiki/SceneAction)

#### Defined in

[src/structures/Scene.ts:81](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L81)

___

### createActionFor

▸ **createActionFor**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | `Omit`<[`SceneAction`](../wiki/SceneAction), ``"id"``\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:89](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L89)

___

### delete

▸ **delete**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:112](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L112)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`SceneEditOptions`](../wiki/SceneEditOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Scene.ts:108](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L108)

___

### editActionFor

▸ **editActionFor**(`id`, `options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `options` | `Omit`<[`SceneAction`](../wiki/SceneAction), ``"id"``\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:95](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L95)

___

### isType

▸ **isType**<`T`\>(`type`): this is NarrowResource<T\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |

#### Returns

this is NarrowResource<T\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[isType](../wiki/NamedResource#istype)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L69)

___

### recall

▸ **recall**(`options?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Object` |
| `options.action?` | ``"active"`` \| ``"dynamic_palette"`` |
| `options.brightness?` | `number` |
| `options.duration?` | `number` |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:85](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L85)

___

### setActions

▸ **setActions**(`actions`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `actions` | [`SceneAction`](../wiki/SceneAction)[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Scene.ts:104](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L104)

___

### setArcheType

▸ **setArcheType**(`archeType`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `archeType` | [`ArcheType`](../wiki/ArcheType) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[setArcheType](../wiki/NamedResource#setarchetype)

#### Defined in

[src/structures/NamedResource.ts:32](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L32)

___

### setName

▸ **setName**(`name`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[setName](../wiki/NamedResource#setname)

#### Defined in

[src/structures/NamedResource.ts:28](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L28)
