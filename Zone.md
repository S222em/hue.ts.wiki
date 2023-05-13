# Class: Zone

## Hierarchy

- [`NamedResource`](../wiki/NamedResource)<[`Zone`](../wiki/ApiResourceType#zone)\>

  ↳ **`Zone`**

## Table of contents

### Constructors

- [constructor](../wiki/Zone#constructor)

### Properties

- [bridge](../wiki/Zone#bridge)
- [data](../wiki/Zone#data)
- [type](../wiki/Zone#type)

### Accessors

- [childIdentifiers](../wiki/Zone#childidentifiers)
- [children](../wiki/Zone#children)
- [id](../wiki/Zone#id)
- [identifier](../wiki/Zone#identifier)
- [name](../wiki/Zone#name)
- [serviceIdentifiers](../wiki/Zone#serviceidentifiers)
- [services](../wiki/Zone#services)

### Methods

- [\_clone](../wiki/Zone#_clone)
- [\_patch](../wiki/Zone#_patch)
- [\_put](../wiki/Zone#_put)
- [\_update](../wiki/Zone#_update)
- [addChildren](../wiki/Zone#addchildren)
- [edit](../wiki/Zone#edit)
- [isType](../wiki/Zone#istype)
- [removeChildren](../wiki/Zone#removechildren)
- [setName](../wiki/Zone#setname)

## Constructors

### constructor

• **new Zone**(`bridge`, `data`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `data` | [`ApiZoneGet`](../wiki/ApiZoneGet) & { `metadata`: { `name`: `string`  }  } |

#### Inherited from

[NamedResource](../wiki/NamedResource).[constructor](../wiki/NamedResource#constructor)

#### Defined in

[src/structures/NamedResource.ts:8](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L8)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Inherited from

[NamedResource](../wiki/NamedResource).[bridge](../wiki/NamedResource#bridge)

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L48)

___

### data

• **data**: [`ApiZoneGet`](../wiki/ApiZoneGet) & { `metadata`: { `name`: `string`  }  }

#### Inherited from

[NamedResource](../wiki/NamedResource).[data](../wiki/NamedResource#data)

#### Defined in

[src/structures/NamedResource.ts:6](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L6)

___

### type

• **type**: [`ApiResourceType`](../wiki/ApiResourceType) = `ApiResourceType.Zone`

#### Overrides

[NamedResource](../wiki/NamedResource).[type](../wiki/NamedResource#type)

#### Defined in

[src/structures/Zone.ts:12](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L12)

## Accessors

### childIdentifiers

• `get` **childIdentifiers**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/structures/Zone.ts:18](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L18)

___

### children

• `get` **children**(): [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/structures/Zone.ts:14](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L14)

___

### id

• `get` **id**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.id

#### Defined in

[src/structures/Resource.ts:52](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L52)

___

### identifier

• `get` **identifier**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Inherited from

NamedResource.identifier

#### Defined in

[src/structures/Resource.ts:56](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L56)

___

### name

• `get` **name**(): `string`

#### Returns

`string`

#### Inherited from

NamedResource.name

#### Defined in

[src/structures/NamedResource.ts:13](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L13)

___

### serviceIdentifiers

• `get` **serviceIdentifiers**(): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/structures/Zone.ts:26](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L26)

___

### services

• `get` **services**(): [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/structures/Zone.ts:22](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L22)

## Methods

### \_clone

▸ **_clone**(): [`Zone`](../wiki/Zone)

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_clone](../wiki/NamedResource#_clone)

#### Defined in

[src/structures/Resource.ts:73](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L73)

___

### \_patch

▸ **_patch**(`data`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiZoneGet`](../wiki/ApiZoneGet)\> |

#### Returns

`void`

#### Inherited from

[NamedResource](../wiki/NamedResource).[_patch](../wiki/NamedResource#_patch)

#### Defined in

[src/structures/Resource.ts:69](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L69)

___

### \_put

▸ `Protected` **_put**(`data`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiZonePut`](../wiki/ApiZonePut) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NamedResource](../wiki/NamedResource).[_put](../wiki/NamedResource#_put)

#### Defined in

[src/structures/Resource.ts:83](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L83)

___

### \_update

▸ **_update**(`data`): [`Zone`](../wiki/Zone)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `Partial`<[`ApiZoneGet`](../wiki/ApiZoneGet)\> |

#### Returns

[`Zone`](../wiki/Zone)

#### Inherited from

[NamedResource](../wiki/NamedResource).[_update](../wiki/NamedResource#_update)

#### Defined in

[src/structures/Resource.ts:77](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L77)

___

### addChildren

▸ **addChildren**(...`children`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...children` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Zone.ts:36](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L36)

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

[src/structures/Zone.ts:42](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L42)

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

[src/structures/Resource.ts:65](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Resource.ts#L65)

___

### removeChildren

▸ **removeChildren**(...`children`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...children` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/Zone.ts:30](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/Zone.ts#L30)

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

[src/structures/NamedResource.ts:17](https://github.com/S222em/hue.ts/blob/b7f9f48/src/structures/NamedResource.ts#L17)
