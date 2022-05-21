# Interface: ApiScene

## Table of contents

### Properties

- [actions](../wiki/ApiScene#actions)
- [group](../wiki/ApiScene#group)
- [id](../wiki/ApiScene#id)
- [metadata](../wiki/ApiScene#metadata)
- [palette](../wiki/ApiScene#palette)
- [recall](../wiki/ApiScene#recall)
- [speed](../wiki/ApiScene#speed)
- [type](../wiki/ApiScene#type)

## Properties

### actions

• `Optional` **actions**: [`ApiSceneAction`](../wiki/ApiSceneAction)[]

#### Defined in

[src/types/api/scene.ts:22](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L22)

___

### group

• `Optional` **group**: [`ApiConnectedResource`](../wiki/ApiConnectedResource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/types/api/scene.ts:21](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L21)

___

### id

• `Optional` **id**: `string`

#### Defined in

[src/types/api/scene.ts:17](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L17)

___

### metadata

• `Optional` **metadata**: [`ApiMetadata`](../wiki/ApiMetadata) & { `image?`: [`ApiConnectedResource`](../wiki/ApiConnectedResource)<[`ApiResourceType`](../wiki/ApiResourceType)\>  }

#### Defined in

[src/types/api/scene.ts:18](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L18)

___

### palette

• `Optional` **palette**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `color?` | { `color?`: [`ApiColor`](../wiki/ApiColor) ; `dimming?`: [`ApiDimming`](../wiki/ApiDimming)  } |
| `color.color?` | [`ApiColor`](../wiki/ApiColor) |
| `color.dimming?` | [`ApiDimming`](../wiki/ApiDimming) |
| `color_temperature?` | [`ApiColorTemperature`](../wiki/ApiColorTemperature) & { `dimming?`: [`ApiDimming`](../wiki/ApiDimming)  } |
| `dimming?` | [`ApiDimming`](../wiki/ApiDimming) |

#### Defined in

[src/types/api/scene.ts:23](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L23)

___

### recall

• `Optional` **recall**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action?` | ``"dynamic_palette"`` \| ``"active"`` |
| `dimming?` | [`ApiDimming`](../wiki/ApiDimming) |
| `duration?` | `number` |
| `status?` | ``"active"`` |

#### Defined in

[src/types/api/scene.ts:34](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L34)

___

### speed

• `Optional` **speed**: `number`

#### Defined in

[src/types/api/scene.ts:33](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L33)

___

### type

• `Optional` **type**: [`Scene`](../wiki/ApiResourceType#scene)

#### Defined in

[src/types/api/scene.ts:16](https://github.com/S222em/hue.ts/blob/c856703/src/types/api/scene.ts#L16)
