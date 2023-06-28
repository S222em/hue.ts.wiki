# Class: Zone

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`Zone`](../wiki/ResourceType#zone)\>

  ↳ **`Zone`**

## Table of contents

### Constructors

- [constructor](../wiki/Zone#constructor)

### Properties

- [data](../wiki/Zone#data)
- [hue](../wiki/Zone#hue)
- [type](../wiki/Zone#type)

### Accessors

- [archeType](../wiki/Zone#archetype)
- [childIds](../wiki/Zone#childids)
- [id](../wiki/Zone#id)
- [identifier](../wiki/Zone#identifier)
- [manager](../wiki/Zone#manager)
- [name](../wiki/Zone#name)
- [serviceIds](../wiki/Zone#serviceids)

### Methods

- [\_clone](../wiki/Zone#_clone)
- [\_patch](../wiki/Zone#_patch)
- [\_update](../wiki/Zone#_update)
- [addChildren](../wiki/Zone#addchildren)
- [createScene](../wiki/Zone#createscene)
- [delete](../wiki/Zone#delete)
- [edit](../wiki/Zone#edit)
- [isType](../wiki/Zone#istype)
- [removeChildren](../wiki/Zone#removechildren)
- [setArcheType](../wiki/Zone#setarchetype)
- [setChildren](../wiki/Zone#setchildren)
- [setName](../wiki/Zone#setname)

## Constructors

### constructor

• **new Zone**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Hue`](../wiki/Hue) |
| `data` | `ZoneGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  } |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/NamedResource.ts:15](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L15)

## Properties

### data

• **data**: `ZoneGet` & { `metadata`: { `archetype`: [`ArcheType`](../wiki/ArcheType) ; `name`: `string`  }  }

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

• **type**: [`ResourceType`](../wiki/ResourceType) = `ResourceType.Zone`

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Zone.ts:14](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L14)

## Accessors

### archeType

• `get` **archeType**(): [`ArcheType`](../wiki/ArcheType)

#### Returns

[`ArcheType`](../wiki/ArcheType)

#### Inherited from

NamedResource.archeType

#### Defined in

[src/structures/NamedResource.ts:24](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L24)

___

### childIds

• `get` **childIds**(): `string`[]

#### Returns

`string`[]

#### Defined in

[src/structures/Zone.ts:20](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L20)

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

• `get` **manager**(): [`ZoneManager`](../wiki/ZoneManager)

#### Returns

[`ZoneManager`](../wiki/ZoneManager)

#### Overrides

NamedResource.manager

#### Defined in

[src/structures/Zone.ts:16](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L16)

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

### serviceIds

• `get` **serviceIds**(): `string`[]

#### Returns

`string`[]

#### Defined in

[src/structures/Zone.ts:24](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L24)

## Methods

### \_clone

▸ **_clone**(): [`Zone`](../wiki/Zone)

#### Returns

[`Zone`](../wiki/Zone)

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
| `data` | `Partial`<`ZoneGet`\> |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L73)

___

### \_update

▸ **_update**(`data`): [`Zone`](../wiki/Zone)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<`ZoneGet`\> |

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Resource.ts:81](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L81)

___

### addChildren

▸ **addChildren**(`children`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `children` | `string`[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Zone.ts:32](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L32)

___

### createScene

▸ **createScene**(`options`): `Promise`<`undefined` \| `string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`SceneCreateOptions`](../wiki/Exports#scenecreateoptions) |

#### Returns

`Promise`<`undefined` \| `string`\>

#### Defined in

[src/structures/Zone.ts:28](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L28)

___

### delete

▸ **delete**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Zone.ts:52](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L52)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`ZoneEditOptions`](../wiki/ZoneEditOptions) |

#### Returns

`Promise`<`void`\>

#### Overrides

[NamedResource](../wiki/NamedResource).[edit](../wiki/NamedResource#edit)

#### Defined in

[src/structures/Zone.ts:48](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L48)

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

### removeChildren

▸ **removeChildren**(`children`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `children` | `string`[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Zone.ts:38](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L38)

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

### setChildren

▸ **setChildren**(`children`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `children` | `string`[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Zone.ts:44](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L44)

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
