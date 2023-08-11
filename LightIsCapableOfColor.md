# Interface: LightIsCapableOfColor

## Hierarchy

- [`LightIsCapableOfColorTemperature`](../wiki/LightIsCapableOfColorTemperature)

  ↳ **`LightIsCapableOfColor`**

  ↳↳ [`LightIsCapableOfGradient`](../wiki/LightIsCapableOfGradient)

## Table of contents

### Properties

- [brightness](../wiki/LightIsCapableOfColor#brightness)
- [color](../wiki/LightIsCapableOfColor#color)
- [colorInRange](../wiki/LightIsCapableOfColor#colorinrange)
- [colorTemperature](../wiki/LightIsCapableOfColor#colortemperature)
- [colorToRange](../wiki/LightIsCapableOfColor#colortorange)
- [gamut](../wiki/LightIsCapableOfColor#gamut)
- [maxColorTemperature](../wiki/LightIsCapableOfColor#maxcolortemperature)
- [maxGamutBlue](../wiki/LightIsCapableOfColor#maxgamutblue)
- [maxGamutGreen](../wiki/LightIsCapableOfColor#maxgamutgreen)
- [maxGamutRed](../wiki/LightIsCapableOfColor#maxgamutred)
- [minBrightnessLevel](../wiki/LightIsCapableOfColor#minbrightnesslevel)
- [minColorTemperature](../wiki/LightIsCapableOfColor#mincolortemperature)

## Properties

### brightness

• **brightness**: `number`

#### Inherited from

[LightIsCapableOfColorTemperature](../wiki/LightIsCapableOfColorTemperature).[brightness](../wiki/LightIsCapableOfColorTemperature#brightness)

#### Defined in

[src/structures/Light.ts:16](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L16)

___

### color

• **color**: [`XyPoint`](../wiki/XyPoint)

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

#### Defined in

[src/structures/Light.ts:32](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L32)

___

### colorTemperature

• **colorTemperature**: `number`

#### Inherited from

[LightIsCapableOfColorTemperature](../wiki/LightIsCapableOfColorTemperature).[colorTemperature](../wiki/LightIsCapableOfColorTemperature#colortemperature)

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

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L33)

___

### gamut

• **gamut**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/structures/Light.ts:31](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L31)

___

### maxColorTemperature

• **maxColorTemperature**: `number`

#### Inherited from

[LightIsCapableOfColorTemperature](../wiki/LightIsCapableOfColorTemperature).[maxColorTemperature](../wiki/LightIsCapableOfColorTemperature#maxcolortemperature)

#### Defined in

[src/structures/Light.ts:23](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L23)

___

### maxGamutBlue

• **maxGamutBlue**: `number`

#### Defined in

[src/structures/Light.ts:30](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L30)

___

### maxGamutGreen

• **maxGamutGreen**: `number`

#### Defined in

[src/structures/Light.ts:29](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L29)

___

### maxGamutRed

• **maxGamutRed**: `number`

#### Defined in

[src/structures/Light.ts:28](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L28)

___

### minBrightnessLevel

• **minBrightnessLevel**: `number`

#### Inherited from

[LightIsCapableOfColorTemperature](../wiki/LightIsCapableOfColorTemperature).[minBrightnessLevel](../wiki/LightIsCapableOfColorTemperature#minbrightnesslevel)

#### Defined in

[src/structures/Light.ts:17](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L17)

___

### minColorTemperature

• **minColorTemperature**: `number`

#### Inherited from

[LightIsCapableOfColorTemperature](../wiki/LightIsCapableOfColorTemperature).[minColorTemperature](../wiki/LightIsCapableOfColorTemperature#mincolortemperature)

#### Defined in

[src/structures/Light.ts:22](https://github.com/S222em/hue.ts/blob/7597b9c/src/structures/Light.ts#L22)
