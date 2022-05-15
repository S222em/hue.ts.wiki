# Class: ColorResolver

MIT License (MIT)
Copyright (c) 2014 Benjamin Knight
https://github.com/benknight/hue-python-rgb-converter
Python code converted to TypeScript and modified for use in this project

## Table of contents

### Constructors

- [constructor](../wiki/ColorResolver#constructor-1)

### Properties

- [capabilities](../wiki/ColorResolver#capabilities-1)

### Methods

- [checkPointInLampsReach](../wiki/ColorResolver#checkpointinlampsreach-1)
- [getClosestPoint](../wiki/ColorResolver#getclosestpoint-1)
- [getClosestPointToLine](../wiki/ColorResolver#getclosestpointtoline-1)
- [hexToRgb](../wiki/ColorResolver#hextorgb-1)
- [rgbToHex](../wiki/ColorResolver#rgbtohex-1)
- [rgbToXyPoint](../wiki/ColorResolver#rgbtoxypoint-1)
- [xyPointToRgb](../wiki/ColorResolver#xypointtorgb-1)
- [crossPoints](../wiki/ColorResolver#crosspoints-1)
- [getDistanceBetweenPoints](../wiki/ColorResolver#getdistancebetweenpoints-1)

## Constructors

### constructor

• **new ColorResolver**(`capabilities`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `capabilities` | [`LightCapabilities`](../wiki/LightCapabilities) |

#### Defined in

[src/color/ColorResolver.ts:14](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L14)

## Properties

### capabilities

• **capabilities**: [`LightCapabilities`](../wiki/LightCapabilities)

#### Defined in

[src/color/ColorResolver.ts:12](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L12)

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

[src/color/ColorResolver.ts:35](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L35)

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

[src/color/ColorResolver.ts:66](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L66)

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

[src/color/ColorResolver.ts:52](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L52)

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

[src/color/ColorResolver.ts:18](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L18)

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

[src/color/ColorResolver.ts:30](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L30)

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

[src/color/ColorResolver.ts:90](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L90)

___

### xyPointToRgb

▸ **xyPointToRgb**(`options`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.bri` | `number` |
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

[src/color/ColorResolver.ts:113](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L113)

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

[src/color/ColorResolver.ts:147](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L147)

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

[src/color/ColorResolver.ts:151](https://github.com/S222em/hue.ts/blob/7a04f2c/src/color/ColorResolver.ts#L151)
