# Interface: ApiGroupedLightPut

## Table of contents

### Properties

- [alert](../wiki/ApiGroupedLightPut#alert)
- [color](../wiki/ApiGroupedLightPut#color)
- [color\_temperature](../wiki/ApiGroupedLightPut#color_temperature)
- [color\_temperature\_delta](../wiki/ApiGroupedLightPut#color_temperature_delta)
- [dimming](../wiki/ApiGroupedLightPut#dimming)
- [dimming\_delta](../wiki/ApiGroupedLightPut#dimming_delta)
- [dynamics](../wiki/ApiGroupedLightPut#dynamics)
- [metadata](../wiki/ApiGroupedLightPut#metadata)
- [on](../wiki/ApiGroupedLightPut#on)
- [type](../wiki/ApiGroupedLightPut#type)

## Properties

### alert

• `Optional` **alert**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action` | ``"breathe"`` |

#### Defined in

[src/api/grouped_light/put.ts:32](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L32)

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

[src/api/grouped_light/put.ts:26](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L26)

___

### color\_temperature

• `Optional` **color\_temperature**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `mirek?` | `number` |

#### Defined in

[src/api/grouped_light/put.ts:19](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L19)

___

### color\_temperature\_delta

• `Optional` **color\_temperature\_delta**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action` | ``"stop"`` \| ``"up"`` \| ``"down"`` |
| `mirek_delta?` | `number` |

#### Defined in

[src/api/grouped_light/put.ts:22](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L22)

___

### dimming

• `Optional` **dimming**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `brightness?` | `number` |

#### Defined in

[src/api/grouped_light/put.ts:12](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L12)

___

### dimming\_delta

• `Optional` **dimming\_delta**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action` | ``"stop"`` \| ``"up"`` \| ``"down"`` |
| `brightness?` | `number` |

#### Defined in

[src/api/grouped_light/put.ts:15](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L15)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `speed?` | `number` |

#### Defined in

[src/api/grouped_light/put.ts:35](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L35)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `archetype?` | `string` |
| `name?` | `string` |

#### Defined in

[src/api/grouped_light/put.ts:5](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L5)

___

### on

• `Optional` **on**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `on?` | `boolean` |

#### Defined in

[src/api/grouped_light/put.ts:9](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L9)

___

### type

• `Optional` **type**: [`GroupedLight`](../wiki/ApiResourceType#groupedlight)

#### Defined in

[src/api/grouped_light/put.ts:4](https://github.com/S222em/hue.ts/blob/b7f9f48/src/api/grouped_light/put.ts#L4)
