# Interface: LightIsCapableOfGradient

## Hierarchy

- [`LightIsCapableOfColor`](../wiki/LightIsCapableOfColor)

  ↳ **`LightIsCapableOfGradient`**

## Table of contents

### Properties

- [brightness](../wiki/LightIsCapableOfGradient#brightness)
- [color](../wiki/LightIsCapableOfGradient#color)
- [colorInRange](../wiki/LightIsCapableOfGradient#colorinrange)
- [colorTemperature](../wiki/LightIsCapableOfGradient#colortemperature)
- [colorToRange](../wiki/LightIsCapableOfGradient#colortorange)
- [gamut](../wiki/LightIsCapableOfGradient#gamut)
- [gradient](../wiki/LightIsCapableOfGradient#gradient)
- [maxColorTemperature](../wiki/LightIsCapableOfGradient#maxcolortemperature)
- [maxGamutBlue](../wiki/LightIsCapableOfGradient#maxgamutblue)
- [maxGamutGreen](../wiki/LightIsCapableOfGradient#maxgamutgreen)
- [maxGamutRed](../wiki/LightIsCapableOfGradient#maxgamutred)
- [minBrightnessLevel](../wiki/LightIsCapableOfGradient#minbrightnesslevel)
- [minColorTemperature](../wiki/LightIsCapableOfGradient#mincolortemperature)

## Properties

### brightness

• **brightness**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[brightness](../wiki/LightIsCapableOfColor#brightness)

#### Defined in

[src/structures/Light.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L16)

___

### color

• **color**: [`XyPoint`](../wiki/XyPoint)

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[color](../wiki/LightIsCapableOfColor#color)

#### Defined in

[src/structures/Light.ts:27](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L27)

___

### colorInRange

• **colorInRange**: (`xy`: [`XyPoint`](../wiki/XyPoint)) => `boolean`

#### Type declaration

▸ (`xy`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |

##### Returns

`boolean`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[colorInRange](../wiki/LightIsCapableOfColor#colorinrange)

#### Defined in

[src/structures/Light.ts:32](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L32)

___

### colorTemperature

• **colorTemperature**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[colorTemperature](../wiki/LightIsCapableOfColor#colortemperature)

#### Defined in

[src/structures/Light.ts:21](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L21)

___

### colorToRange

• **colorToRange**: (`xy`: [`XyPoint`](../wiki/XyPoint)) => [`XyPoint`](../wiki/XyPoint)

#### Type declaration

▸ (`xy`): [`XyPoint`](../wiki/XyPoint)

##### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |

##### Returns

[`XyPoint`](../wiki/XyPoint)

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[colorToRange](../wiki/LightIsCapableOfColor#colortorange)

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L33)

___

### gamut

• **gamut**: [`Gamut`](../wiki/Gamut)

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[gamut](../wiki/LightIsCapableOfColor#gamut)

#### Defined in

[src/structures/Light.ts:31](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L31)

___

### gradient

• **gradient**: [`XyPoint`](../wiki/XyPoint)[]

#### Defined in

[src/structures/Light.ts:37](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L37)

___

### maxColorTemperature

• **maxColorTemperature**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[maxColorTemperature](../wiki/LightIsCapableOfColor#maxcolortemperature)

#### Defined in

[src/structures/Light.ts:23](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L23)

___

### maxGamutBlue

• **maxGamutBlue**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[maxGamutBlue](../wiki/LightIsCapableOfColor#maxgamutblue)

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L30)

___

### maxGamutGreen

• **maxGamutGreen**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[maxGamutGreen](../wiki/LightIsCapableOfColor#maxgamutgreen)

#### Defined in

[src/structures/Light.ts:29](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L29)

___

### maxGamutRed

• **maxGamutRed**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[maxGamutRed](../wiki/LightIsCapableOfColor#maxgamutred)

#### Defined in

[src/structures/Light.ts:28](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L28)

___

### minBrightnessLevel

• **minBrightnessLevel**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[minBrightnessLevel](../wiki/LightIsCapableOfColor#minbrightnesslevel)

#### Defined in

[src/structures/Light.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L17)

___

### minColorTemperature

• **minColorTemperature**: `number`

#### Inherited from

[LightIsCapableOfColor](../wiki/LightIsCapableOfColor).[minColorTemperature](../wiki/LightIsCapableOfColor#mincolortemperature)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L22)
