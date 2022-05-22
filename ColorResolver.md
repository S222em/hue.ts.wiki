# Class: ColorResolver

## Table of contents

### Constructors

- [constructor](../wiki/ColorResolver#constructor)

### Properties

- [capabilities](../wiki/ColorResolver#capabilities)

### Methods

- [checkPointInLampsReach](../wiki/ColorResolver#checkpointinlampsreach)
- [getClosestPoint](../wiki/ColorResolver#getclosestpoint)
- [getClosestPointToLine](../wiki/ColorResolver#getclosestpointtoline)
- [hexToRgb](../wiki/ColorResolver#hextorgb)
- [rgbToHex](../wiki/ColorResolver#rgbtohex)
- [rgbToXyPoint](../wiki/ColorResolver#rgbtoxypoint)
- [xyPointToRgb](../wiki/ColorResolver#xypointtorgb)
- [crossPoints](../wiki/ColorResolver#crosspoints)
- [getDistanceBetweenPoints](../wiki/ColorResolver#getdistancebetweenpoints)

## Constructors

### constructor

• **new ColorResolver**(`capabilities`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `capabilities` | [`LightCapabilities`](../wiki/LightCapabilities) |

#### Defined in

[src/color/ColorResolver.ts:16](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L16)

## Properties

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

#### Defined in

[src/color/ColorResolver.ts:14](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L14)

## Methods

### checkPointInLampsReach

▸ **checkPointInLampsReach**(`point`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `point` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`boolean`

#### Defined in

[src/color/ColorResolver.ts:37](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L37)

___

### getClosestPoint

▸ **getClosestPoint**(`point`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `point` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/ColorResolver.ts:68](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L68)

___

### getClosestPointToLine

▸ **getClosestPointToLine**(`a`, `b`, `c`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | [`XyPoint`](../wiki/XyPoint) |
| `b` | [`XyPoint`](../wiki/XyPoint) |
| `c` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/ColorResolver.ts:54](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L54)

___

### hexToRgb

▸ **hexToRgb**(`hex`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `b` | `number` |
| `g` | `number` |
| `r` | `number` |

#### Defined in

[src/color/ColorResolver.ts:20](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L20)

___

### rgbToHex

▸ **rgbToHex**(`options`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.b` | `number` |
| `options.g` | `number` |
| `options.r` | `number` |

#### Returns

`string`

#### Defined in

[src/color/ColorResolver.ts:32](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L32)

___

### rgbToXyPoint

▸ **rgbToXyPoint**(`options`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.b` | `number` |
| `options.g` | `number` |
| `options.r` | `number` |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/ColorResolver.ts:92](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L92)

___

### xyPointToRgb

▸ **xyPointToRgb**(`options`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.brightnessInPercentage` | `number` |
| `options.x` | `number` |
| `options.y` | `number` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `b` | `number` |
| `g` | `number` |
| `r` | `number` |

#### Defined in

[src/color/ColorResolver.ts:115](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L115)

___

### crossPoints

▸ `Static` `Private` **crossPoints**(`point1`, `point2`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `point1` | [`XyPoint`](../wiki/XyPoint) |
| `point2` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`number`

#### Defined in

[src/color/ColorResolver.ts:155](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L155)

___

### getDistanceBetweenPoints

▸ `Static` `Private` **getDistanceBetweenPoints**(`point1`, `point2`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `point1` | [`XyPoint`](../wiki/XyPoint) |
| `point2` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`number`

#### Defined in

[src/color/ColorResolver.ts:159](https://github.com/S222em/hue.ts/blob/6973d58/src/color/ColorResolver.ts#L159)
