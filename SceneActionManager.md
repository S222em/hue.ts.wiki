# Class: SceneActionManager

Manager for scene actions

## Hierarchy

- [`Manager`](../wiki/Manager)<[`SceneAction`](../wiki/SceneAction), [`ApiSceneAction`](../wiki/ApiSceneAction)\>

  ↳ **`SceneActionManager`**

## Table of contents

### Constructors

- [constructor](../wiki/SceneActionManager#constructor)

### Properties

- [cache](../wiki/SceneActionManager#cache)
- [makeCache](../wiki/SceneActionManager#makecache)
- [resolveId](../wiki/SceneActionManager#resolveid)
- [scene](../wiki/SceneActionManager#scene)

### Methods

- [\_add](../wiki/SceneActionManager#_add)
- [resolve](../wiki/SceneActionManager#resolve)

## Constructors

### constructor

• **new SceneActionManager**(`scene`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `scene` | [`Scene`](../wiki/Scene) |

#### Overrides

[Manager](../wiki/Manager).[constructor](../wiki/Manager#constructor)

#### Defined in

[src/managers/SceneActionManager.ts:15](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/SceneActionManager.ts#L15)

## Properties

### cache

• **cache**: `Collection`<`string`, [`SceneAction`](../wiki/SceneAction)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/Manager.ts#L12)

___

### makeCache

• `Protected` **makeCache**: (`this`: [`Manager`](../wiki/Manager)<[`SceneAction`](../wiki/SceneAction), [`ApiSceneAction`](../wiki/ApiSceneAction)\>, `data`: [`ApiSceneAction`](../wiki/ApiSceneAction)) => [`SceneAction`](../wiki/SceneAction)

#### Type declaration

▸ (`this`, `data`): [`SceneAction`](../wiki/SceneAction)

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`SceneAction`](../wiki/SceneAction), [`ApiSceneAction`](../wiki/ApiSceneAction)\> |
| `data` | [`ApiSceneAction`](../wiki/ApiSceneAction) |

##### Returns

[`SceneAction`](../wiki/SceneAction)

#### Inherited from

[Manager](../wiki/Manager).[makeCache](../wiki/Manager#makecache)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/Manager.ts#L13)

___

### resolveId

• `Protected` **resolveId**: (`this`: [`Manager`](../wiki/Manager)<[`SceneAction`](../wiki/SceneAction), [`ApiSceneAction`](../wiki/ApiSceneAction)\>, `data`: [`ApiSceneAction`](../wiki/ApiSceneAction)) => `string`

#### Type declaration

▸ (`this`, `data`): `string`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Manager`](../wiki/Manager)<[`SceneAction`](../wiki/SceneAction), [`ApiSceneAction`](../wiki/ApiSceneAction)\> |
| `data` | [`ApiSceneAction`](../wiki/ApiSceneAction) |

##### Returns

`string`

#### Inherited from

[Manager](../wiki/Manager).[resolveId](../wiki/Manager#resolveid)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/Manager.ts#L14)

___

### scene

• `Readonly` **scene**: [`Scene`](../wiki/Scene)

The scene this manager belongs to

#### Defined in

[src/managers/SceneActionManager.ts:13](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/SceneActionManager.ts#L13)

## Methods

### \_add

▸ **_add**(`data`): [`SceneAction`](../wiki/SceneAction)

Adds or updates a resource in the cache

**`internal`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiSceneAction`](../wiki/ApiSceneAction) |

#### Returns

[`SceneAction`](../wiki/SceneAction)

#### Inherited from

[Manager](../wiki/Manager).[_add](../wiki/Manager#_add)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/Manager.ts#L28)

___

### resolve

▸ **resolve**(`resolvable`): [`SceneAction`](../wiki/SceneAction)

Resolves a resolvable to a resource

#### Parameters

| Name | Type |
| :------ | :------ |
| `resolvable` | `string` \| [`SceneAction`](../wiki/SceneAction) |

#### Returns

[`SceneAction`](../wiki/SceneAction)

#### Inherited from

[Manager](../wiki/Manager).[resolve](../wiki/Manager#resolve)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/0d2af14/src/managers/Manager.ts#L42)
