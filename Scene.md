# Class: Scene

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`Scene`](../wiki/ApiResourceType#scene)\>

  ↳ **`Scene`**

## Table of contents

### Constructors

- [constructor](../wiki/Scene#constructor)

### Properties

- [bridge](../wiki/Scene#bridge)
- [data](../wiki/Scene#data)
- [type](../wiki/Scene#type)

### Accessors

- [actions](../wiki/Scene#actions)
- [group](../wiki/Scene#group)
- [groupIdentifier](../wiki/Scene#groupidentifier)
- [id](../wiki/Scene#id)
- [identifier](../wiki/Scene#identifier)
- [name](../wiki/Scene#name)
- [speed](../wiki/Scene#speed)

### Methods

- [\_clone](../wiki/Scene#_clone)
- [\_patch](../wiki/Scene#_patch)
- [\_put](../wiki/Scene#_put)
- [\_update](../wiki/Scene#_update)
- [actionFor](../wiki/Scene#actionfor)
- [edit](../wiki/Scene#edit)
- [isType](../wiki/Scene#istype)
- [recall](../wiki/Scene#recall)
- [setName](../wiki/Scene#setname)

## Constructors

### constructor

• **new Scene**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiSceneGet`](../wiki/ApiSceneGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L48)

___

### data

• **data**: [`ApiSceneGet`](../wiki/ApiSceneGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Scene`

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Scene.ts:44](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L44)

## Accessors

### actions

• `get` **actions**(): [`SceneAction`](../wiki/SceneAction)[]

#### Returns

[`SceneAction`](../wiki/SceneAction)[]

#### Defined in

[src/structures/Scene.ts:54](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L54)

___

### group

• `get` **group**(): [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/structures/Scene.ts:46](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L46)

___

### groupIdentifier

• `get` **groupIdentifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/structures/Scene.ts:50](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L50)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

NamedResource.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L56)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L13)

___

### speed

• `get` **speed**(): `number`

#### Returns

`number`

#### Defined in

[src/structures/Scene.ts:73](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L73)

## Methods

### \_clone

▸ **_clone**(): [`Scene`](../wiki/Scene)

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiSceneGet`](../wiki/ApiSceneGet)\> |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiScenePut`](../wiki/ApiScenePut) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[_put](../wiki/NamedResource#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`Scene`](../wiki/Scene)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiSceneGet`](../wiki/ApiSceneGet)\> |

#### Returns

[`Scene`](../wiki/Scene)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L77)

___

### actionFor

▸ **actionFor**(`identifier`): `undefined` \| [`SceneAction`](../wiki/SceneAction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `identifier` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`Light`](../wiki/ApiResourceType#light)\> |

#### Returns

`undefined` \| [`SceneAction`](../wiki/SceneAction)

#### Defined in

[src/structures/Scene.ts:69](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L69)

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

[src/structures/Scene.ts:81](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L81)

___

### isType

▸ **isType**<`T`\>(`type`): this is NarrowResource<T\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `T` |

#### Returns

this is NarrowResource<T\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[isType](../wiki/NamedResource#istype)

#### Defined in

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Resource.ts#L65)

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

[src/structures/Scene.ts:77](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Scene.ts#L77)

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

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/NamedResource.ts#L17)
