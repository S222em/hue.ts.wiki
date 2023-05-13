# Interface: LightEditOptions

## Hierarchy

- **`LightEditOptions`**

  ↳ [`DimmableLightEditOptions`](../wiki/DimmableLightEditOptions)

## Table of contents

### Properties

- [dynamics](../wiki/LightEditOptions#dynamics)
- [effect](../wiki/LightEditOptions#effect)
- [name](../wiki/LightEditOptions#name)
- [on](../wiki/LightEditOptions#on)
- [timedEffects](../wiki/LightEditOptions#timedeffects)

## Properties

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `speed?` | `number` |

#### Defined in

[src/structures/Light.ts:29](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L29)

___

### effect

• `Optional` **effect**: ``"fire"`` \| ``"candle"`` \| ``"no_effect"``

#### Defined in

[src/structures/Light.ts:33](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L33)

___

### name

• `Optional` **name**: `string`

#### Defined in

[src/structures/Light.ts:27](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L27)

___

### on

• `Optional` **on**: `boolean`

#### Defined in

[src/structures/Light.ts:28](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L28)

___

### timedEffects

• `Optional` **timedEffects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `effect?` | ``"no_effect"`` \| ``"sunrise"`` |

#### Defined in

[src/structures/Light.ts:34](https://github.com/S222em/hue.ts/blob/f481e87/src/structures/Light.ts#L34)
