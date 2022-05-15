# Interface: ApiLight

## Table of contents

### Properties

- [alert](../wiki/ApiLight#alert-1)
- [color](../wiki/ApiLight#color-1)
- [color\_temperature](../wiki/ApiLight#color_temperature-1)
- [dimming](../wiki/ApiLight#dimming-1)
- [dynamics](../wiki/ApiLight#dynamics-1)
- [gradient](../wiki/ApiLight#gradient-1)
- [id](../wiki/ApiLight#id-1)
- [metadata](../wiki/ApiLight#metadata-1)
- [mode](../wiki/ApiLight#mode-1)
- [on](../wiki/ApiLight#on-1)
- [owner](../wiki/ApiLight#owner-1)
- [type](../wiki/ApiLight#type-1)

## Properties

### alert

• `Optional` **alert**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action?` | `string` |
| `action_values?` | `any`[] |

#### Defined in

[src/types/api/light.ts:54](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L54)

___

### color

• `Optional` **color**: [`ApiColor`](../wiki/ApiColor) & { `gamut?`: { `blue`: { `x`: `number` ; `y`: `number`  } ; `green`: { `x`: `number` ; `y`: `number`  } ; `red`: { `x`: `number` ; `y`: `number`  }  } ; `gamut_type?`: ``"A"`` \| ``"B"`` \| ``"C"``  }

#### Defined in

[src/types/api/light.ts:30](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L30)

___

### color\_temperature

• `Optional` **color\_temperature**: [`ApiColorTemperature`](../wiki/ApiColorTemperature) & { `mirek_schema?`: { `mirek_maximum?`: `number` ; `mirek_minimum?`: `number`  } ; `mirek_valid?`: `boolean`  }

#### Defined in

[src/types/api/light.ts:23](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L23)

___

### dimming

• `Optional` **dimming**: [`ApiDimming`](../wiki/ApiDimming) & { `min_dim_level?`: `number`  }

#### Defined in

[src/types/api/light.ts:20](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L20)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `speed?` | `number` |
| `speed_valid?` | `boolean` |
| `status?` | ``"dynamic_palette"`` \| ``"none"`` |
| `status_values?` | `any`[] |

#### Defined in

[src/types/api/light.ts:47](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L47)

___

### gradient

• `Optional` **gradient**: [`ApiGradient`](../wiki/ApiGradient) & { `points_capable?`: `number`  }

#### Defined in

[src/types/api/light.ts:60](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L60)

___

### id

• `Optional` **id**: `string`

#### Defined in

[src/types/api/light.ts:16](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L16)

___

### metadata

• `Optional` **metadata**: [`ApiMetadata`](../wiki/ApiMetadata)

#### Defined in

[src/types/api/light.ts:18](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L18)

___

### mode

• `Optional` **mode**: ``"normal"`` \| ``"streaming"``

#### Defined in

[src/types/api/light.ts:59](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L59)

___

### on

• `Optional` **on**: [`ApiOn`](../wiki/ApiOn)

#### Defined in

[src/types/api/light.ts:19](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L19)

___

### owner

• `Optional` **owner**: [`ApiConnectedResource`](../wiki/ApiConnectedResource)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/types/api/light.ts:17](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L17)

___

### type

• `Optional` **type**: [`Light`](../wiki/ApiResourceType#light-1)

#### Defined in

[src/types/api/light.ts:15](https://github.com/S222em/hue.ts/blob/6b5cba7/src/types/api/light.ts#L15)
