# Interface: ApiGroupedLightGet

## Table of contents

### Properties

- [alert](../wiki/ApiGroupedLightGet#alert)
- [dimming](../wiki/ApiGroupedLightGet#dimming)
- [id](../wiki/ApiGroupedLightGet#id)
- [on](../wiki/ApiGroupedLightGet#on)
- [owner](../wiki/ApiGroupedLightGet#owner)
- [type](../wiki/ApiGroupedLightGet#type)

## Properties

### alert

• **alert**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `action_values?` | `string`[] |

#### Defined in

[src/api/grouped_light/get.ts:10](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/grouped_light/get.ts#L10)

___

### dimming

• `Optional` **dimming**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `brightness` | `number` |

#### Defined in

[src/api/grouped_light/get.ts:9](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/grouped_light/get.ts#L9)

___

### id

• **id**: `string`

#### Defined in

[src/api/grouped_light/get.ts:6](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/grouped_light/get.ts#L6)

___

### on

• `Optional` **on**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `on` | `boolean` |

#### Defined in

[src/api/grouped_light/get.ts:8](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/grouped_light/get.ts#L8)

___

### owner

• **owner**: [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\>

#### Defined in

[src/api/grouped_light/get.ts:7](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/grouped_light/get.ts#L7)

___

### type

• `Optional` **type**: [`GroupedLight`](../wiki/ApiResourceType#groupedlight)

#### Defined in

[src/api/grouped_light/get.ts:5](https://github.com/S222em/hue.ts/blob/f5055a9/src/api/grouped_light/get.ts#L5)
