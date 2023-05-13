# Interface: ApiSceneGet

## Table of contents

### Properties

- [actions](../wiki/ApiSceneGet#actions)
- [group](../wiki/ApiSceneGet#group)
- [id](../wiki/ApiSceneGet#id)
- [metadata](../wiki/ApiSceneGet#metadata)
- [palette](../wiki/ApiSceneGet#palette)
- [speed](../wiki/ApiSceneGet#speed)
- [type](../wiki/ApiSceneGet#type)

## Properties

### actions

• **actions**: { `action`: { `color?`: { `xy`: { `x`: `number` ; `y`: `number`  }  } ; `color_temperature?`: { `mirek`: `number`  } ; `dimming?`: { `brightness`: `number`  } ; `dynamics?`: { `duration`: `number`  } ; `effects?`: ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` ; `gradient?`: { `points`: { `color`: { `xy`: { `x`: `number` ; `y`: `number`  }  }  }[]  } ; `on?`: { `on`: `boolean`  }  } ; `target`: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>  }[]

#### Defined in

[src/api/scene/get.ts:12](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L12)

___

### group

• **group**: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/api/scene/get.ts:11](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L11)

___

### id

• **id**: `string`

#### Defined in

[src/api/scene/get.ts:6](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L6)

___

### metadata

• **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `image?` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\> |
| `name` | `string` |

#### Defined in

[src/api/scene/get.ts:7](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L7)

___

### palette

• `Optional` **palette**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `color` | { `color`: { `xy`: { `x`: `number` ; `y`: `number`  }  } ; `dimming`: { `brightness`: `number`  }  }[] |
| `color_temperature` | { `color_temperature`: { `mirek`: `number`  } ; `dimming`: { `brightness`: `number`  }  } |
| `color_temperature.color_temperature` | { `mirek`: `number`  } |
| `color_temperature.color_temperature.mirek` | `number` |
| `color_temperature.dimming` | { `brightness`: `number`  } |
| `color_temperature.dimming.brightness` | `number` |
| `dimming` | { `brightness`: `number`  } |
| `dimming.brightness` | `number` |

#### Defined in

[src/api/scene/get.ts:30](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L30)

___

### speed

• **speed**: `number`

#### Defined in

[src/api/scene/get.ts:38](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L38)

___

### type

• `Optional` **type**: [`Scene`](../wiki/ApiResourceType#scene)

#### Defined in

[src/api/scene/get.ts:5](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/scene/get.ts#L5)
