# Interface: ManagerOptions<R, D\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `Base`<`any`\> |
| `D` | `D` |

## Hierarchy

- **`ManagerOptions`**

  ↳ [`ResourceManagerOptions`](../wiki/ResourceManagerOptions)

## Table of contents

### Properties

- [createCollection](../wiki/ManagerOptions#createcollection-1)

### Methods

- [getCache](../wiki/ManagerOptions#getcache-1)
- [makeCache](../wiki/ManagerOptions#makecache-1)
- [resolveId](../wiki/ManagerOptions#resolveid-1)

## Properties

### createCollection

• `Optional` **createCollection**: `boolean`

#### Defined in

[src/managers/Manager.ts:8](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L8)

## Methods

### getCache

▸ `Optional` **getCache**(): `Collection`<`string`, `R`\>

#### Returns

`Collection`<`string`, `R`\>

#### Defined in

[src/managers/Manager.ts:6](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L6)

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

#### Defined in

[src/managers/Manager.ts:5](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L5)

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

#### Defined in

[src/managers/Manager.ts:7](https://github.com/S222em/hue.ts/blob/623ce53/src/managers/Manager.ts#L7)
