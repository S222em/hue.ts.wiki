# Class: SceneActionManager

Manager for scene actions

## Hierarchy

- [`Manager`](../wiki/Manager)<[`SceneAction`](../wiki/SceneAction), [`ApiSceneAction`](../wiki/ApiSceneAction)\>

  ↳ **`SceneActionManager`**

## Table of contents

### Constructors

- [constructor](../wiki/SceneActionManager#constructor-1)

### Properties

- [cache](../wiki/SceneActionManager#cache-1)
- [makeCache](../wiki/SceneActionManager#makecache-1)
- [resolveId](../wiki/SceneActionManager#resolveid-1)
- [scene](../wiki/SceneActionManager#scene-1)

### Methods

- [\_add](../wiki/SceneActionManager#_add-1)
- [resolve](../wiki/SceneActionManager#resolve-1)

## Constructors

### constructor

• **new SceneActionManager**(`scene`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `scene` | [`Scene`](../wiki/Scene) |

#### Overrides

[Manager](../wiki/Manager).[constructor](../wiki/Manager#constructor-1)

#### Defined in

[src/managers/SceneActionManager.ts:15](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/SceneActionManager.ts#L15)

## Properties

### cache

• **cache**: `Collection`<`string`, [`SceneAction`](../wiki/SceneAction)\>

#### Inherited from

[Manager](../wiki/Manager).[cache](../wiki/Manager#cache-1)

#### Defined in

[src/managers/Manager.ts:12](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L12)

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

[Manager](../wiki/Manager).[makeCache](../wiki/Manager#makecache-1)

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L13)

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

[Manager](../wiki/Manager).[resolveId](../wiki/Manager#resolveid-1)

#### Defined in

[src/managers/Manager.ts:14](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L14)

___

### scene

• `Readonly` **scene**: [`Scene`](../wiki/Scene)

The scene this manager belongs to

#### Defined in

[src/managers/SceneActionManager.ts:13](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/SceneActionManager.ts#L13)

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

[Manager](../wiki/Manager).[_add](../wiki/Manager#_add-1)

#### Defined in

[src/managers/Manager.ts:28](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L28)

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

[Manager](../wiki/Manager).[resolve](../wiki/Manager#resolve-1)

#### Defined in

[src/managers/Manager.ts:42](https://github.com/S222em/hue.ts/blob/d5a8f26/src/managers/Manager.ts#L42)
