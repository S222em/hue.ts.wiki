# Class: Product

Represents a product

## Table of contents

### Constructors

- [constructor](../wiki/Product#constructor)

### Properties

- [device](../wiki/Product#device)

### Accessors

- [certified](../wiki/Product#certified)
- [id](../wiki/Product#id)
- [manufacturerName](../wiki/Product#manufacturername)
- [modelId](../wiki/Product#modelid)
- [name](../wiki/Product#name)
- [softwareVersion](../wiki/Product#softwareversion)

## Constructors

### constructor

• **new Product**(`device`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `device` | [`Device`](../wiki/Device) |

#### Defined in

[src/structures/Product.ts:13](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L13)

## Properties

### device

• `Private` `Readonly` **device**: [`Device`](../wiki/Device)

The connected device

#### Defined in

[src/structures/Product.ts:11](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L11)

## Accessors

### certified

• `get` **certified**(): `boolean`

Whether the product is a certified product

#### Returns

`boolean`

#### Defined in

[src/structures/Product.ts:48](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L48)

___

### id

• `get` **id**(): `string`

The products id

#### Returns

`string`

#### Defined in

[src/structures/Product.ts:20](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L20)

___

### manufacturerName

• `get` **manufacturerName**(): `string`

The products manufacturer

#### Returns

`string`

#### Defined in

[src/structures/Product.ts:41](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L41)

___

### modelId

• `get` **modelId**(): `string`

The products model ID

#### Returns

`string`

#### Defined in

[src/structures/Product.ts:34](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L34)

___

### name

• `get` **name**(): `string`

The products name

#### Returns

`string`

#### Defined in

[src/structures/Product.ts:27](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L27)

___

### softwareVersion

• `get` **softwareVersion**(): `string`

The products software version

#### Returns

`string`

#### Defined in

[src/structures/Product.ts:55](https://github.com/S222em/hue.ts/blob/5ce15a6/src/structures/Product.ts#L55)
