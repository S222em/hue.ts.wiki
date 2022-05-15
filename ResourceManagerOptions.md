# Interface: ResourceManagerOptions<R, D\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `Base`<`any`\> |
| `D` | extends `ApiResource` |

## Hierarchy

- [`ManagerOptions`](../wiki/ManagerOptions)<`R`, `D`\>

  ↳ **`ResourceManagerOptions`**

## Table of contents

### Properties

- [createCollection](../wiki/ResourceManagerOptions#createcollection-1)
- [route](../wiki/ResourceManagerOptions#route-1)

### Methods

- [getCache](../wiki/ResourceManagerOptions#getcache-1)
- [makeCache](../wiki/ResourceManagerOptions#makecache-1)
- [resolveId](../wiki/ResourceManagerOptions#resolveid-1)

## Properties

### createCollection

• `Optional` **createCollection**: `boolean`

#### Inherited from

[ManagerOptions](../wiki/ManagerOptions).[createCollection](../wiki/ManagerOptions#createcollection-1)

#### Defined in

[src/managers/Manager.ts:8](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L8)

___

### route

• **route**: [`Route`](../wiki/Route)

#### Defined in

[src/managers/ResourceManager.ts:10](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/ResourceManager.ts#L10)

## Methods

### getCache

▸ `Optional` **getCache**(): `Collection`<`string`, `R`\>

#### Returns

`Collection`<`string`, `R`\>

#### Inherited from

[ManagerOptions](../wiki/ManagerOptions).[getCache](../wiki/ManagerOptions#getcache-1)

#### Defined in

[src/managers/Manager.ts:6](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L6)

___

### makeCache

▸ `Optional` **makeCache**(`this`, `data`): `R`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<`R`, `D`\> |
| `data` | `D` |

#### Returns

`R`

#### Inherited from

[ManagerOptions](../wiki/ManagerOptions).[makeCache](../wiki/ManagerOptions#makecache-1)

#### Defined in

[src/managers/Manager.ts:5](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L5)

___

### resolveId

▸ `Optional` **resolveId**(`this`, `data`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<`R`, `D`\> |
| `data` | `D` |

#### Returns

`string`

#### Inherited from

[ManagerOptions](../wiki/ManagerOptions).[resolveId](../wiki/ManagerOptions#resolveid-1)

#### Defined in

[src/managers/Manager.ts:7](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L7)
