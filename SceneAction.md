# Class: SceneAction

Represents a Scene action

## Hierarchy

- `Base`<[`ApiSceneAction`](../wiki/ApiSceneAction)\>

  ↳ **`SceneAction`**

## Table of contents

### Constructors

- [constructor](../wiki/SceneAction#constructor-1)

### Properties

- [bridge](../wiki/SceneAction#bridge-1)
- [data](../wiki/SceneAction#data-1)
- [scene](../wiki/SceneAction#scene-1)

### Accessors

- [brightness](../wiki/SceneAction#brightness-1)
- [color](../wiki/SceneAction#color-1)
- [gradient](../wiki/SceneAction#gradient-1)
- [light](../wiki/SceneAction#light-1)
- [lightId](../wiki/SceneAction#lightid-1)
- [on](../wiki/SceneAction#on-1)
- [temperature](../wiki/SceneAction#temperature-1)

### Methods

- [\_clone](../wiki/SceneAction#_clone-1)
- [\_patch](../wiki/SceneAction#_patch-1)
- [\_update](../wiki/SceneAction#_update-1)
- [edit](../wiki/SceneAction#edit-1)
- [transform](../wiki/SceneAction#transform-1)

## Constructors

### constructor

• **new SceneAction**(`scene`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `scene` | [`Scene`](../wiki/Scene) |

#### Overrides

Base&lt;ApiSceneAction\&gt;.constructor

#### Defined in

[src/structures/SceneAction.ts:27](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L27)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

Base.bridge

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiSceneAction`](../wiki/ApiSceneAction)

Raw data received from the API

#### Inherited from

Base.data

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L15)

___

### scene

• `Readonly` **scene**: [`Scene`](../wiki/Scene)

The connected Scene

#### Defined in

[src/structures/SceneAction.ts:25](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L25)

## Accessors

### brightness

• `get` **brightness**(): `number`

The brightness for the connected light

#### Returns

`number`

#### Defined in

[src/structures/SceneAction.ts:56](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L56)

___

### color

• `get` **color**(): `string`

The color for the connected light

#### Returns

`string`

#### Defined in

[src/structures/SceneAction.ts:70](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L70)

___

### gradient

• `get` **gradient**(): `string`[]

The gradient for the connected light

#### Returns

`string`[]

#### Defined in

[src/structures/SceneAction.ts:85](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L85)

___

### light

• `get` **light**(): [`Light`](../wiki/Light)

The connected Light

#### Returns

[`Light`](../wiki/Light)

#### Defined in

[src/structures/SceneAction.ts:35](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L35)

___

### lightId

• `get` **lightId**(): `string`

The connected Light ID

#### Returns

`string`

#### Defined in

[src/structures/SceneAction.ts:42](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L42)

___

### on

• `get` **on**(): `boolean`

Whether the connected light should be on

#### Returns

`boolean`

#### Defined in

[src/structures/SceneAction.ts:49](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L49)

___

### temperature

• `get` **temperature**(): `number`

The temperature for the connected light

#### Returns

`number`

#### Defined in

[src/structures/SceneAction.ts:63](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L63)

## Methods

### \_clone

▸ **_clone**(): [`SceneAction`](../wiki/SceneAction)

Clones this Base

**`internal`**

#### Returns

[`SceneAction`](../wiki/SceneAction)

#### Inherited from

Base.\_clone

#### Defined in

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L34)

___

### \_patch

▸ **_patch**(`data`): `void`

Patches this Base with new data received from the API

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`ApiSceneAction`](../wiki/ApiSceneAction) | Data to patch |

#### Returns

`void`

#### Inherited from

Base.\_patch

#### Defined in

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L26)

___

### \_update

▸ **_update**(`data`): [`SceneAction`](../wiki/SceneAction)

Clones and patches this Base

**`internal`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | Data to patch |

#### Returns

[`SceneAction`](../wiki/SceneAction)

#### Inherited from

Base.\_update

#### Defined in

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/Base.ts#L43)

___

### edit

▸ **edit**(`options`): `Promise`<`void`\>

Edits this action e.g. new color

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Omit`<[`SceneActionOptions`](../wiki/SceneActionOptions), ``"light"``\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[src/structures/SceneAction.ts:104](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L104)

___

### transform

▸ `Static` **transform**(`bridge`, `options`): [`ApiSceneAction`](../wiki/ApiSceneAction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |
| `options` | [`SceneActionOptions`](../wiki/SceneActionOptions) |

#### Returns

[`ApiSceneAction`](../wiki/ApiSceneAction)

#### Defined in

[src/structures/SceneAction.ts:116](https://github.com/S222em/hue.ts/blob/6b5cba7/src/structures/SceneAction.ts#L116)
