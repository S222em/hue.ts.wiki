# Interface: ApiScenePost

## Table of contents

### Properties

- [actions](../wiki/ApiScenePost#actions)
- [group](../wiki/ApiScenePost#group)
- [metadata](../wiki/ApiScenePost#metadata)
- [palette](../wiki/ApiScenePost#palette)
- [speed](../wiki/ApiScenePost#speed)
- [type](../wiki/ApiScenePost#type)

## Properties

### actions

• **actions**: { `action`: { `color?`: { `xy`: { `x`: `number` ; `y`: `number`  }  } ; `color_temperature?`: { `mirek`: `number`  } ; `dimming?`: { `brightness`: `number`  } ; `dynamics?`: { `duration`: `number`  } ; `effects?`: ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` ; `gradient?`: { `points`: { `color`: { `xy`: { `x`: `number` ; `y`: `number`  }  }  }[]  } ; `on?`: { `on`: `boolean`  }  } ; `target`: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>  }[]

#### Defined in

[src/api/scene/post.ts:8](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/scene/post.ts#L8)

___

### group

• **group**: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/api/scene/post.ts:7](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/scene/post.ts#L7)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `image?` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\> |
| `name` | `string` |

#### Defined in

[src/api/scene/post.ts:6](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/scene/post.ts#L6)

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

[src/api/scene/post.ts:26](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/scene/post.ts#L26)

___

### speed

• `Optional` **speed**: `number`

#### Defined in

[src/api/scene/post.ts:34](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/scene/post.ts#L34)

___

### type

• `Optional` **type**: [`Scene`](../wiki/ApiResourceType#scene)

#### Defined in

[src/api/scene/post.ts:5](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/scene/post.ts#L5)
