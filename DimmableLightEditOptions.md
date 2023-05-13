# Interface: DimmableLightEditOptions

## Hierarchy

- [`LightEditOptions`](../wiki/LightEditOptions)

  ↳ **`DimmableLightEditOptions`**

  ↳↳ [`MirekLightEditOptions`](../wiki/MirekLightEditOptions)

## Table of contents

### Properties

- [brightness](../wiki/DimmableLightEditOptions#brightness)
- [dynamics](../wiki/DimmableLightEditOptions#dynamics)
- [effect](../wiki/DimmableLightEditOptions#effect)
- [name](../wiki/DimmableLightEditOptions#name)
- [on](../wiki/DimmableLightEditOptions#on)
- [timedEffects](../wiki/DimmableLightEditOptions#timedeffects)

## Properties

### brightness

• `Optional` **brightness**: `number`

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

[LightEditOptions](../wiki/LightEditOptions).[dynamics](../wiki/LightEditOptions#dynamics)

#### Defined in

[src/structures/Light.ts:29](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L29)

___

### effect

• `Optional` **effect**: ``"fire"`` \| ``"candle"`` \| ``"no_effect"``

#### Inherited from

[LightEditOptions](../wiki/LightEditOptions).[effect](../wiki/LightEditOptions#effect)

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L33)

___

### name

• `Optional` **name**: `string`

#### Inherited from

[LightEditOptions](../wiki/LightEditOptions).[name](../wiki/LightEditOptions#name)

#### Defined in

[src/structures/Light.ts:27](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L27)

___

### on

• `Optional` **on**: `boolean`

#### Inherited from

[LightEditOptions](../wiki/LightEditOptions).[on](../wiki/LightEditOptions#on)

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

[LightEditOptions](../wiki/LightEditOptions).[timedEffects](../wiki/LightEditOptions#timedeffects)

#### Defined in

[src/structures/Light.ts:34](https://github.com/S222em/hue.ts/blob/326aedd/src/structures/Light.ts#L34)
