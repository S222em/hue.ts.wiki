# Interface: ApiLightGet

## Table of contents

### Properties

- [color](../wiki/ApiLightGet#color)
- [color\_temperature](../wiki/ApiLightGet#color_temperature)
- [dimming](../wiki/ApiLightGet#dimming)
- [dynamics](../wiki/ApiLightGet#dynamics)
- [effects](../wiki/ApiLightGet#effects)
- [gradient](../wiki/ApiLightGet#gradient)
- [id](../wiki/ApiLightGet#id)
- [metadata](../wiki/ApiLightGet#metadata)
- [mode](../wiki/ApiLightGet#mode)
- [on](../wiki/ApiLightGet#on)
- [owner](../wiki/ApiLightGet#owner)
- [timed\_effects](../wiki/ApiLightGet#timed_effects)
- [type](../wiki/ApiLightGet#type)

## Properties

### color

• `Optional` **color**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `gamut?` | { `blue`: { `x`: `number` ; `y`: `number`  } ; `green`: { `x`: `number` ; `y`: `number`  } ; `red`: { `x`: `number` ; `y`: `number`  }  } |
| `gamut.blue` | { `x`: `number` ; `y`: `number`  } |
| `gamut.blue.x` | `number` |
| `gamut.blue.y` | `number` |
| `gamut.green` | { `x`: `number` ; `y`: `number`  } |
| `gamut.green.x` | `number` |
| `gamut.green.y` | `number` |
| `gamut.red` | { `x`: `number` ; `y`: `number`  } |
| `gamut.red.x` | `number` |
| `gamut.red.y` | `number` |
| `gamut_type` | ``"A"`` \| ``"B"`` \| ``"C"`` |
| `xy` | { `x`: `number` ; `y`: `number`  } |
| `xy.x` | `number` |
| `xy.y` | `number` |

#### Defined in

[src/api/light/get.ts:27](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L27)

___

### color\_temperature

• `Optional` **color\_temperature**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `mirek` | `number` |
| `mirek_schema` | { `mirek_maximum`: `number` ; `mirek_minimum`: `number`  } |
| `mirek_schema.mirek_maximum` | `number` |
| `mirek_schema.mirek_minimum` | `number` |
| `mirek_valid` | `boolean` |

#### Defined in

[src/api/light/get.ts:19](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L19)

___

### dimming

• `Optional` **dimming**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `brightness` | `number` |
| `min_dim_level?` | `number` |

#### Defined in

[src/api/light/get.ts:15](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L15)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `speed` | `number` |
| `speed_valid` | `boolean` |
| `status` | ``"none"`` \| ``"dynamic_palette"`` |
| `status_values` | `any`[] |

#### Defined in

[src/api/light/get.ts:48](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L48)

___

### effects

• `Optional` **effects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `effect` | ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` |
| `effect_values` | `any`[] |
| `status` | ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` |
| `status_value` | `any`[] |

#### Defined in

[src/api/light/get.ts:66](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L66)

___

### gradient

• `Optional` **gradient**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `points` | { `color`: { `xy`: { `x`: `number` ; `y`: `number`  }  }  }[] |
| `points_capable` | `number` |

#### Defined in

[src/api/light/get.ts:55](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L55)

___

### id

• **id**: `string`

#### Defined in

[src/api/light/get.ts:6](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L6)

___

### metadata

• **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `archetype` | `string` |
| `name` | `string` |

#### Defined in

[src/api/light/get.ts:8](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L8)

___

### mode

• **mode**: ``"normal"`` \| ``"streaming"``

#### Defined in

[src/api/light/get.ts:54](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L54)

___

### on

• **on**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `on` | `boolean` |

#### Defined in

[src/api/light/get.ts:12](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L12)

___

### owner

• **owner**: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/api/light/get.ts:7](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L7)

___

### timed\_effects

• `Optional` **timed\_effects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration` | `number` |
| `effect` | ``"no_effect"`` \| ``"sunrise"`` |
| `effect_values` | `any`[] |
| `status` | ``"no_effect"`` \| ``"sunrise"`` |
| `status_values` | `any`[] |

#### Defined in

[src/api/light/get.ts:72](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L72)

___

### type

• `Optional` **type**: [`Light`](../wiki/ApiResourceType#light)

#### Defined in

[src/api/light/get.ts:5](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/light/get.ts#L5)
