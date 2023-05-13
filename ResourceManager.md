# Class: ResourceManager

## Table of contents

### Constructors

- [constructor](../wiki/ResourceManager#constructor)

### Properties

- [bridge](../wiki/ResourceManager#bridge)
- [cache](../wiki/ResourceManager#cache)

### Methods

- [\_create](../wiki/ResourceManager#_create)
- [\_resolveLightCapabilities](../wiki/ResourceManager#_resolvelightcapabilities)
- [\_resolveResource](../wiki/ResourceManager#_resolveresource)
- [getById](../wiki/ResourceManager#getbyid)
- [getByIdentifier](../wiki/ResourceManager#getbyidentifier)
- [getByIdentifiers](../wiki/ResourceManager#getbyidentifiers)
- [getByName](../wiki/ResourceManager#getbyname)
- [getIdentifierByName](../wiki/ResourceManager#getidentifierbyname)

## Constructors

### constructor

• **new ResourceManager**(`bridge`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Bridge`](../wiki/Bridge) |

#### Defined in

[src/managers/ResourceManager.ts:74](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L74)

## Properties

### bridge

• `Readonly` **bridge**: [`Bridge`](../wiki/Bridge)

#### Defined in

[src/managers/ResourceManager.ts:71](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L71)

___

### cache

• `Readonly` **cache**: `Collection`<`string`, [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>\>

#### Defined in

[src/managers/ResourceManager.ts:72](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L72)

## Methods

### \_create

▸ **_create**(`data`): `any`

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

`any`

#### Defined in

[src/managers/ResourceManager.ts:143](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L143)

___

### \_resolveLightCapabilities

▸ `Private` **_resolveLightCapabilities**(`data`): [`LightCapabilities`](../wiki/LightCapabilities)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiLightGet`](../wiki/ApiLightGet) |

#### Returns

[`LightCapabilities`](../wiki/LightCapabilities)

#### Defined in

[src/managers/ResourceManager.ts:161](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L161)

___

### \_resolveResource

▸ `Private` **_resolveResource**<`T`\>(`data`): `undefined` \| (`bridge`: [`Bridge`](../wiki/Bridge), `data`: `any`) => `any`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ApiResourceTypeGet`](../wiki/Exports#apiresourcetypeget)<`T`\> |

#### Returns

`undefined` \| (`bridge`: [`Bridge`](../wiki/Bridge), `data`: `any`) => `any`

#### Defined in

[src/managers/ResourceManager.ts:153](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L153)

___

### getById

▸ **getById**<`T`\>(`id?`, `options?`): [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `id?` | `string` |
| `options?` | `Object` |
| `options.force` | ``true`` |
| `options.type?` | `T` |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Defined in

[src/managers/ResourceManager.ts:78](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L78)

▸ **getById**<`T`\>(`id?`, `options?`): `undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `id?` | `string` |
| `options?` | `Object` |
| `options.force?` | `boolean` |
| `options.type?` | `T` |

#### Returns

`undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Defined in

[src/managers/ResourceManager.ts:79](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L79)

___

### getByIdentifier

▸ **getByIdentifier**<`T`, `U`\>(`identifier?`, `options?`): [`NarrowResource`](../wiki/Exports#narrowresource)<`U` extends [`ApiResourceType`](../wiki/ApiResourceType) ? `U` : `T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |
| `U` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `identifier?` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\> |
| `options?` | `Object` |
| `options.force` | ``true`` |
| `options.type?` | `U` |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<`U` extends [`ApiResourceType`](../wiki/ApiResourceType) ? `U` : `T`\>

#### Defined in

[src/managers/ResourceManager.ts:93](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L93)

▸ **getByIdentifier**<`T`, `U`\>(`identifier?`, `options?`): `undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)<`U` extends [`ApiResourceType`](../wiki/ApiResourceType) ? `U` : `T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |
| `U` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `identifier?` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\> |
| `options?` | `Object` |
| `options.force?` | `boolean` |
| `options.type?` | `U` |

#### Returns

`undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)<`U` extends [`ApiResourceType`](../wiki/ApiResourceType) ? `U` : `T`\>

#### Defined in

[src/managers/ResourceManager.ts:97](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L97)

___

### getByIdentifiers

▸ **getByIdentifiers**(`identifiers`): [`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `identifiers` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>[] |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<[`ApiResourceType`](../wiki/ApiResourceType)\>[]

#### Defined in

[src/managers/ResourceManager.ts:108](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L108)

___

### getByName

▸ **getByName**<`T`\>(`name?`, `options?`): [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name?` | `string` |
| `options?` | `Object` |
| `options.force` | ``true`` |
| `options.type?` | `T` |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Defined in

[src/managers/ResourceManager.ts:114](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L114)

▸ **getByName**<`T`\>(`name?`, `options?`): `undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name?` | `string` |
| `options?` | `Object` |
| `options.force?` | `boolean` |
| `options.type?` | `T` |

#### Returns

`undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Defined in

[src/managers/ResourceManager.ts:115](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L115)

___

### getIdentifierByName

▸ **getIdentifierByName**<`T`\>(`name?`, `options?`): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name?` | `string` |
| `options?` | `Object` |
| `options.force` | ``true`` |
| `options.type?` | `T` |

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Defined in

[src/managers/ResourceManager.ts:129](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L129)

▸ **getIdentifierByName**<`T`\>(`name?`, `options?`): `undefined` \| [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `name?` | `string` |
| `options?` | `Object` |
| `options.force?` | `boolean` |
| `options.type?` | `T` |

#### Returns

`undefined` \| [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Defined in

[src/managers/ResourceManager.ts:133](https://github.com/S222em/hue.ts/blob/aaadaef/src/managers/ResourceManager.ts#L133)
