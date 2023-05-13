# Interface: XyLightEditOptions

## Hierarchy

- [`MirekLightEditOptions`](../wiki/MirekLightEditOptions)

  ↳ **`XyLightEditOptions`**

  ↳↳ [`XysLightEditOptions`](../wiki/XysLightEditOptions)

## Table of contents

### Properties

- [brightness](../wiki/XyLightEditOptions#brightness)
- [dynamics](../wiki/XyLightEditOptions#dynamics)
- [effect](../wiki/XyLightEditOptions#effect)
- [mirek](../wiki/XyLightEditOptions#mirek)
- [name](../wiki/XyLightEditOptions#name)
- [on](../wiki/XyLightEditOptions#on)
- [timedEffects](../wiki/XyLightEditOptions#timedeffects)
- [xy](../wiki/XyLightEditOptions#xy)

## Properties

### brightness

• `Optional` **brightness**: `number`

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[brightness](../wiki/MirekLightEditOptions#brightness)

#### Defined in

[src/structures/DimmableLight.ts:5](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/DimmableLight.ts#L5)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `speed?` | `number` |

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[dynamics](../wiki/MirekLightEditOptions#dynamics)

#### Defined in

[src/structures/Light.ts:29](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L29)

___

### effect

• `Optional` **effect**: ``"fire"`` \| ``"candle"`` \| ``"no_effect"``

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[effect](../wiki/MirekLightEditOptions#effect)

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L33)

___

### mirek

• `Optional` **mirek**: `number`

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[mirek](../wiki/MirekLightEditOptions#mirek)

#### Defined in

[src/structures/MirekLight.ts:6](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/MirekLight.ts#L6)

___

### name

• `Optional` **name**: `string`

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[name](../wiki/MirekLightEditOptions#name)

#### Defined in

[src/structures/Light.ts:27](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L27)

___

### on

• `Optional` **on**: `boolean`

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[on](../wiki/MirekLightEditOptions#on)

#### Defined in

[src/structures/Light.ts:28](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L28)

___

### timedEffects

• `Optional` **timedEffects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `effect?` | ``"no_effect"`` \| ``"sunrise"`` |

#### Inherited from

[MirekLightEditOptions](../wiki/MirekLightEditOptions).[timedEffects](../wiki/MirekLightEditOptions#timedeffects)

#### Defined in

[src/structures/Light.ts:34](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L34)

___

### xy

• `Optional` **xy**: [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/XyLight.ts:8](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/XyLight.ts#L8)
