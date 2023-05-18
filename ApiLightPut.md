# Interface: ApiLightPut

## Table of contents

### Properties

- [alert](../wiki/ApiLightPut#alert)
- [color](../wiki/ApiLightPut#color)
- [color\_temperature](../wiki/ApiLightPut#color_temperature)
- [color\_temperature\_delta](../wiki/ApiLightPut#color_temperature_delta)
- [dimming](../wiki/ApiLightPut#dimming)
- [dimming\_delta](../wiki/ApiLightPut#dimming_delta)
- [dynamics](../wiki/ApiLightPut#dynamics)
- [effects](../wiki/ApiLightPut#effects)
- [gradient](../wiki/ApiLightPut#gradient)
- [metadata](../wiki/ApiLightPut#metadata)
- [on](../wiki/ApiLightPut#on)
- [timed\_effects](../wiki/ApiLightPut#timed_effects)
- [type](../wiki/ApiLightPut#type)

## Properties

### alert

• `Optional` **alert**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action` | ``"breathe"`` |

#### Defined in

[src/api/light/put.ts:36](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L36)

___

### color

• `Optional` **color**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `xy?` | { `x`: `number` ; `y`: `number`  } |
| `xy.x` | `number` |
| `xy.y` | `number` |

#### Defined in

[src/api/light/put.ts:26](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L26)

___

### color\_temperature

• `Optional` **color\_temperature**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `mirek?` | `number` |

#### Defined in

[src/api/light/put.ts:19](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L19)

___

### color\_temperature\_delta

• `Optional` **color\_temperature\_delta**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action` | ``"stop"`` \| ``"up"`` \| ``"down"`` |
| `mirek_delta?` | `number` |

#### Defined in

[src/api/light/put.ts:22](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L22)

___

### dimming

• `Optional` **dimming**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `brightness?` | `number` |

#### Defined in

[src/api/light/put.ts:12](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L12)

___

### dimming\_delta

• `Optional` **dimming\_delta**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action` | ``"stop"`` \| ``"up"`` \| ``"down"`` |
| `brightness?` | `number` |

#### Defined in

[src/api/light/put.ts:15](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L15)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `speed?` | `number` |

#### Defined in

[src/api/light/put.ts:32](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L32)

___

### effects

• `Optional` **effects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `effect?` | ``"fire"`` \| ``"candle"`` \| ``"no_effect"`` |

#### Defined in

[src/api/light/put.ts:49](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L49)

___

### gradient

• `Optional` **gradient**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `points` | { `color`: { `xy`: { `x`: `number` ; `y`: `number`  }  }  }[] |

#### Defined in

[src/api/light/put.ts:39](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L39)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `archetype?` | `string` |
| `name?` | `string` |

#### Defined in

[src/api/light/put.ts:5](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L5)

___

### on

• `Optional` **on**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `on?` | `boolean` |

#### Defined in

[src/api/light/put.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L9)

___

### timed\_effects

• `Optional` **timed\_effects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `effect?` | ``"no_effect"`` \| ``"sunrise"`` |

#### Defined in

[src/api/light/put.ts:52](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L52)

___

### type

• `Optional` **type**: [`Light`](../wiki/ApiResourceType#light)

#### Defined in

[src/api/light/put.ts:4](https://github.com/S222em/hue.ts/blob/112f554/src/api/light/put.ts#L4)
