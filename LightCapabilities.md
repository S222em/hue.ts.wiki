# Class: LightCapabilities

Represents the capabilities of a light

## Table of contents

### Constructors

- [constructor](../wiki/LightCapabilities#constructor-1)

### Properties

- [light](../wiki/LightCapabilities#light-1)

### Accessors

- [blue](../wiki/LightCapabilities#blue-1)
- [green](../wiki/LightCapabilities#green-1)
- [maxGradientPoints](../wiki/LightCapabilities#maxgradientpoints-1)
- [maxTemperature](../wiki/LightCapabilities#maxtemperature-1)
- [minBrightnessLevel](../wiki/LightCapabilities#minbrightnesslevel-1)
- [minTemperature](../wiki/LightCapabilities#mintemperature-1)
- [red](../wiki/LightCapabilities#red-1)

## Constructors

### constructor

• **new LightCapabilities**(`light`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `light` | [`Light`](../wiki/Light) |

#### Defined in

[src/structures/LightCapabilities.ts:37](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L37)

## Properties

### light

• `Private` `Readonly` **light**: [`Light`](../wiki/Light)

The connected light

#### Defined in

[src/structures/LightCapabilities.ts:35](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L35)

## Accessors

### blue

• `get` **blue**(): [`XyPoint`](../wiki/XyPoint)

The maximum blue color of the light

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/LightCapabilities.ts:73](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L73)

___

### green

• `get` **green**(): [`XyPoint`](../wiki/XyPoint)

The maximum green color of the light

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/LightCapabilities.ts:62](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L62)

___

### maxGradientPoints

• `get` **maxGradientPoints**(): `number`

The maximum gradient points of the light

#### Returns

`number`

#### Defined in

[src/structures/LightCapabilities.ts:44](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L44)

___

### maxTemperature

• `get` **maxTemperature**(): `number`

The maximum temperature color of the light

#### Returns

`number`

#### Defined in

[src/structures/LightCapabilities.ts:84](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L84)

___

### minBrightnessLevel

• `get` **minBrightnessLevel**(): `number`

The minimum brightness of the light

#### Returns

`number`

#### Defined in

[src/structures/LightCapabilities.ts:98](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L98)

___

### minTemperature

• `get` **minTemperature**(): `number`

The minimum temperature color of the light

#### Returns

`number`

#### Defined in

[src/structures/LightCapabilities.ts:91](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L91)

___

### red

• `get` **red**(): [`XyPoint`](../wiki/XyPoint)

The maximum red color of the light

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/LightCapabilities.ts:51](https://github.com/S222em/hue.ts/blob/d5a8f26/src/structures/LightCapabilities.ts#L51)
