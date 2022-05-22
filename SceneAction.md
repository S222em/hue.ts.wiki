# Class: SceneAction

Represents a Scene action

## Hierarchy

- `Base`<[`ApiSceneAction`](../wiki/ApiSceneAction)\>

  ↳ **`SceneAction`**

## Table of contents

### Constructors

- [constructor](../wiki/SceneAction#constructor)

### Properties

- [bridge](../wiki/SceneAction#bridge)
- [data](../wiki/SceneAction#data)
- [scene](../wiki/SceneAction#scene)

### Accessors

- [brightness](../wiki/SceneAction#brightness)
- [color](../wiki/SceneAction#color)
- [gradient](../wiki/SceneAction#gradient)
- [light](../wiki/SceneAction#light)
- [lightId](../wiki/SceneAction#lightid)
- [on](../wiki/SceneAction#on)
- [temperature](../wiki/SceneAction#temperature)

### Methods

- [\_clone](../wiki/SceneAction#_clone)
- [\_patch](../wiki/SceneAction#_patch)
- [\_update](../wiki/SceneAction#_update)
- [edit](../wiki/SceneAction#edit)
- [transform](../wiki/SceneAction#transform)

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

[src/structures/SceneAction.ts:18](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L18)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

The bridge this Base belongs to

#### Inherited from

Base.bridge

#### Defined in

[src/structures/Base.ts:11](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L11)

___

### data

• **data**: [`ApiSceneAction`](../wiki/ApiSceneAction)

Raw data received from the API

#### Inherited from

Base.data

#### Defined in

[src/structures/Base.ts:15](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L15)

___

### scene

• `Readonly` **scene**: [`Scene`](../wiki/Scene)

The connected Scene

#### Defined in

[src/structures/SceneAction.ts:16](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L16)

## Accessors

### brightness

• `get` **brightness**(): `number`

The brightness for the connected light

#### Returns

`number`

#### Defined in

[src/structures/SceneAction.ts:47](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L47)

___

### color

• `get` **color**(): `string`

The color for the connected light

#### Returns

`string`

#### Defined in

[src/structures/SceneAction.ts:61](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L61)

___

### gradient

• `get` **gradient**(): `string`[]

The gradient for the connected light

#### Returns

`string`[]

#### Defined in

[src/structures/SceneAction.ts:76](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L76)

___

### light

• `get` **light**(): [`Light`](../wiki/Light)

The connected Light

#### Returns

[`Light`](../wiki/Light)

#### Defined in

[src/structures/SceneAction.ts:26](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L26)

___

### lightId

• `get` **lightId**(): `string`

The connected Light ID

#### Returns

`string`

#### Defined in

[src/structures/SceneAction.ts:33](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L33)

___

### on

• `get` **on**(): `boolean`

Whether the connected light should be on

#### Returns

`boolean`

#### Defined in

[src/structures/SceneAction.ts:40](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L40)

___

### temperature

• `get` **temperature**(): `number`

The temperature for the connected light

#### Returns

`number`

#### Defined in

[src/structures/SceneAction.ts:54](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L54)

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

[src/structures/Base.ts:34](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L34)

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

[src/structures/Base.ts:26](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L26)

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

[src/structures/Base.ts:43](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/Base.ts#L43)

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

[src/structures/SceneAction.ts:95](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L95)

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

[src/structures/SceneAction.ts:107](https://github.com/S222em/hue.ts/blob/8057f63/src/structures/SceneAction.ts#L107)
