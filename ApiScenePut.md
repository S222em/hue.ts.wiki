# Interface: ApiScenePut

## Table of contents

### Properties

- [actions](../wiki/ApiScenePut#actions)
- [metadata](../wiki/ApiScenePut#metadata)
- [palette](../wiki/ApiScenePut#palette)
- [recall](../wiki/ApiScenePut#recall)
- [speed](../wiki/ApiScenePut#speed)
- [type](../wiki/ApiScenePut#type)

## Properties

### actions

• `Optional` **actions**: { `action`: { `color?`: { `xy`: { `x`: `number` ; `y`: `number`  }  } ; `color_temperature?`: { `mirek?`: `number`  } ; `dimming?`: { `brightness?`: `number`  } ; `dynamics?`: { `duration`: `number`  } ; `effects?`: ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` ; `gradient?`: { `points`: { `color`: { `xy`: { `x`: `number` ; `y`: `number`  }  }  }[]  } ; `on?`: { `on?`: `boolean`  }  } ; `target`: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>  }[]

#### Defined in

[src/api/scene/put.ts:7](https://github.com/S222em/hue.ts/blob/aaadaef/src/api/scene/put.ts#L7)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Defined in

[src/api/scene/put.ts:6](https://github.com/S222em/hue.ts/blob/aaadaef/src/api/scene/put.ts#L6)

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

[src/api/scene/put.ts:33](https://github.com/S222em/hue.ts/blob/aaadaef/src/api/scene/put.ts#L33)

___

### recall

• `Optional` **recall**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action?` | ``"active"`` \| ``"dynamic_palette"`` |
| `dimming?` | { `brightness?`: `number`  } |
| `dimming.brightness?` | `number` |
| `duration?` | `number` |
| `status?` | ``"active"`` \| ``"dynamic_palette"`` |

#### Defined in

[src/api/scene/put.ts:25](https://github.com/S222em/hue.ts/blob/aaadaef/src/api/scene/put.ts#L25)

___

### speed

• `Optional` **speed**: `number`

#### Defined in

[src/api/scene/put.ts:41](https://github.com/S222em/hue.ts/blob/aaadaef/src/api/scene/put.ts#L41)

___

### type

• `Optional` **type**: [`Scene`](../wiki/ApiResourceType#scene)

#### Defined in

[src/api/scene/put.ts:5](https://github.com/S222em/hue.ts/blob/aaadaef/src/api/scene/put.ts#L5)
