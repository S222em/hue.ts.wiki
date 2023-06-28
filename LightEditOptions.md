# Interface: LightEditOptions

## Hierarchy

- `ArcheTypeResourceEditOptions`

  ↳ **`LightEditOptions`**

## Table of contents

### Properties

- [archeType](../wiki/LightEditOptions#archetype)
- [brightness](../wiki/LightEditOptions#brightness)
- [color](../wiki/LightEditOptions#color)
- [colorTemperature](../wiki/LightEditOptions#colortemperature)
- [dynamics](../wiki/LightEditOptions#dynamics)
- [effect](../wiki/LightEditOptions#effect)
- [gradient](../wiki/LightEditOptions#gradient)
- [name](../wiki/LightEditOptions#name)
- [on](../wiki/LightEditOptions#on)
- [timedEffects](../wiki/LightEditOptions#timedeffects)

## Properties

### archeType

• `Optional` **archeType**: [`ArcheType`](../wiki/ArcheType)

#### Inherited from

ArcheTypeResourceEditOptions.archeType

#### Defined in

[src/structures/ArcheTypeResource.ts:7](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/ArcheTypeResource.ts#L7)

___

### brightness

• `Optional` **brightness**: `number`

#### Defined in

[src/structures/Light.ts:51](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L51)

___

### color

• `Optional` **color**: [`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/structures/Light.ts:53](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L53)

___

### colorTemperature

• `Optional` **colorTemperature**: `number`

#### Defined in

[src/structures/Light.ts:52](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L52)

___

### dynamics

• `Optional` **dynamics**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `speed?` | `number` |

#### Defined in

[src/structures/Light.ts:42](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L42)

___

### effect

• `Optional` **effect**: [`LightEffect`](../wiki/LightEffect)

#### Defined in

[src/structures/Light.ts:46](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L46)

___

### gradient

• `Optional` **gradient**: [`XyPoint`](../wiki/XyPoint)[]

#### Defined in

[src/structures/Light.ts:54](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L54)

___

### name

• `Optional` **name**: `string`

#### Inherited from

ArcheTypeResourceEditOptions.name

#### Defined in

[src/structures/NamedResource.ts:7](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L7)

___

### on

• `Optional` **on**: `boolean`

#### Defined in

[src/structures/Light.ts:41](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L41)

___

### timedEffects

• `Optional` **timedEffects**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `duration?` | `number` |
| `effect?` | [`LightTimedEffect`](../wiki/LightTimedEffect) |

#### Defined in

[src/structures/Light.ts:47](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Light.ts#L47)
