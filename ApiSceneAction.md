# Interface: ApiSceneAction

## Table of contents

### Properties

- [action](../wiki/ApiSceneAction#action)
- [target](../wiki/ApiSceneAction#target)

## Properties

### action

• `Optional` **action**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `color?` | [`ApiColor`](../wiki/ApiColor) |
| `color_temperature?` | [`ApiColorTemperature`](../wiki/ApiColorTemperature) |
| `dimming?` | [`ApiDimming`](../wiki/ApiDimming) |
| `gradient?` | [`ApiGradient`](../wiki/ApiGradient) |
| `on?` | [`ApiOn`](../wiki/ApiOn) |

#### Defined in

[src/types/api/scene_action.ts:5](https://github.com/S222em/hue.ts/blob/83ea64f/src/types/api/scene_action.ts#L5)

___

### target

• `Optional` **target**: [`ApiConnectedResource`](../wiki/ApiConnectedResource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/types/api/scene_action.ts:4](https://github.com/S222em/hue.ts/blob/83ea64f/src/types/api/scene_action.ts#L4)
