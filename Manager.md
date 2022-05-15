# Class: Manager<R, D\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `Base`<`any`\> |
| `D` | extends `Record`<`string`, `any`\> |

## Hierarchy

- **`Manager`**

  ↳ [`ResourceManager`](../wiki/ResourceManager)

  ↳ [`SceneActionManager`](../wiki/SceneActionManager)

## Table of contents

### Constructors

- [constructor](../wiki/Manager#constructor-1)

### Properties

- [cache](../wiki/Manager#cache-1)
- [makeCache](../wiki/Manager#makecache-1)
- [resolveId](../wiki/Manager#resolveid-1)

### Methods

- [\_add](../wiki/Manager#_add-1)
- [resolve](../wiki/Manager#resolve-1)

## Constructors

### constructor

• **new Manager**<`R`, `D`\>(`options`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `R` | extends `Base`<`any`, `R`\> |
| `D` | extends `Record`<`string`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`ManagerOptions`](../wiki/ManagerOptions)<`R`, `D`\> |

#### Defined in

[src/managers/Manager.ts:16](https://github.com/S222em/hue.ts/blob/7a04f2c/src/managers/Manager.ts#L16)

## Properties

### cache

• **cache**: `Collection`<`string`, `R`\>

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/7a04f2c/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<`R`, `D`\>, `data`: `D`) => `R`

#### Type declaration

▸ (`this`, `data`): `R`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<`R`, `D`\> |
| `data` | `D` |

##### Returns

`R`

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/7a04f2c/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<`R`, `D`\>, `data`: `D`) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<`R`, `D`\> |
| `data` | `D` |

##### Returns

`string`

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/7a04f2c/src/managers/Manager.ts#L14)

## Methods

### \_add

▸ **_add**(`data`): `R`

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `D` |

#### Returns

`R`

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/7a04f2c/src/managers/Manager.ts#L28)

___

### resolve

▸ **resolve**(`resolvable`): `R`

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| `R` |

#### Returns

`R`

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/7a04f2c/src/managers/Manager.ts#L42)
