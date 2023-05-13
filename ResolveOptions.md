# Interface: ResolveOptions<T, L\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) = [`ApiResourceType`](../wiki/ApiResourceType) |
| `L` | extends [`LightCapabilities`](../wiki/LightCapabilities) \| `undefined` = `undefined` |

## Table of contents

### Properties

- [force](../wiki/ResolveOptions#force)
- [light](../wiki/ResolveOptions#light)
- [type](../wiki/ResolveOptions#type)

## Properties

### force

• `Optional` **force**: `boolean`

#### Defined in

[src/managers/ResourceManager.ts:63](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L63)

___

### light

• `Optional` **light**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `capableOf?` | `L` |

#### Defined in

[src/managers/ResourceManager.ts:60](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L60)

___

### type

• `Optional` **type**: `T`

#### Defined in

[src/managers/ResourceManager.ts:59](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L59)
