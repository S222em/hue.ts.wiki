# Interface: MirekLightEditOptions

## Hierarchy

- [`DimmableLightEditOptions`](../wiki/DimmableLightEditOptions)

  ↳ **`MirekLightEditOptions`**

  ↳↳ [`XyLightEditOptions`](../wiki/XyLightEditOptions)

## Table of contents

### Properties

- [brightness](../wiki/MirekLightEditOptions#brightness)
- [dynamics](../wiki/MirekLightEditOptions#dynamics)
- [effect](../wiki/MirekLightEditOptions#effect)
- [mirek](../wiki/MirekLightEditOptions#mirek)
- [name](../wiki/MirekLightEditOptions#name)
- [on](../wiki/MirekLightEditOptions#on)
- [timedEffects](../wiki/MirekLightEditOptions#timedeffects)

## Properties

### brightness

• `Optional` **brightness**: `number`

#### Inherited from

[DimmableLightEditOptions](../wiki/DimmableLightEditOptions).[brightness](../wiki/DimmableLightEditOptions#brightness)

#### Defined in

[src/structures/DimmableLight.ts:5](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/DimmableLight.ts#L5)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `speed?` | `number` |

#### Inherited from

[DimmableLightEditOptions](../wiki/DimmableLightEditOptions).[dynamics](../wiki/DimmableLightEditOptions#dynamics)

#### Defined in

[src/structures/Light.ts:29](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Light.ts#L29)

___

### effect

• `Optional` **effect**: ``"fire"`` \| ``"candle"`` \| ``"no_effect"``

#### Inherited from

[DimmableLightEditOptions](../wiki/DimmableLightEditOptions).[effect](../wiki/DimmableLightEditOptions#effect)

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Light.ts#L33)

___

### mirek

• `Optional` **mirek**: `number`

#### Defined in

[src/structures/MirekLight.ts:6](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/MirekLight.ts#L6)

___

### name

• `Optional` **name**: `string`

#### Inherited from

[DimmableLightEditOptions](../wiki/DimmableLightEditOptions).[name](../wiki/DimmableLightEditOptions#name)

#### Defined in

[src/structures/Light.ts:27](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Light.ts#L27)

___

### on

• `Optional` **on**: `boolean`

#### Inherited from

[DimmableLightEditOptions](../wiki/DimmableLightEditOptions).[on](../wiki/DimmableLightEditOptions#on)

#### Defined in

[src/structures/Light.ts:28](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Light.ts#L28)

___

### timedEffects

• `Optional` **timedEffects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `effect?` | ``"no_effect"`` \| ``"sunrise"`` |

#### Inherited from

[DimmableLightEditOptions](../wiki/DimmableLightEditOptions).[timedEffects](../wiki/DimmableLightEditOptions#timedeffects)

#### Defined in

[src/structures/Light.ts:34](https://github.com/S222em/hue.ts/blob/aaadaef/src/structures/Light.ts#L34)
