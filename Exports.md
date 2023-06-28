# hue.ts

## Table of contents

### Enumerations

- [ArcheType](../wiki/ArcheType)
- [DevicePowerBatteryState](../wiki/DevicePowerBatteryState)
- [LightCapabilities](../wiki/LightCapabilities)
- [LightEffect](../wiki/LightEffect)
- [LightMode](../wiki/LightMode)
- [LightTimedEffect](../wiki/LightTimedEffect)
- [ResourceType](../wiki/ResourceType)
- [RestRequestType](../wiki/RestRequestType)
- [SceneRecallAction](../wiki/SceneRecallAction)

### Classes

- [Device](../wiki/Device)
- [DeviceManager](../wiki/DeviceManager)
- [DevicePower](../wiki/DevicePower)
- [DevicePowerManager](../wiki/DevicePowerManager)
- [GroupedLight](../wiki/GroupedLight)
- [GroupedLightManager](../wiki/GroupedLightManager)
- [Hue](../wiki/Hue)
- [Light](../wiki/Light)
- [LightManager](../wiki/LightManager)
- [Limit](../wiki/Limit)
- [Manager](../wiki/Manager)
- [Motion](../wiki/Motion)
- [MotionManager](../wiki/MotionManager)
- [NamedResource](../wiki/NamedResource)
- [Resource](../wiki/Resource)
- [Rest](../wiki/Rest)
- [Room](../wiki/Room)
- [RoomManager](../wiki/RoomManager)
- [Scene](../wiki/Scene)
- [SceneManager](../wiki/SceneManager)
- [Sse](../wiki/Sse)
- [Zone](../wiki/Zone)
- [ZoneManager](../wiki/ZoneManager)

### Interfaces

- [ExternalHueConnectionOptions](../wiki/ExternalHueConnectionOptions)
- [Gamut](../wiki/Gamut)
- [GroupedLightEditOptions](../wiki/GroupedLightEditOptions)
- [HueConnectionOptions](../wiki/HueConnectionOptions)
- [HueEvents](../wiki/HueEvents)
- [HueOptions](../wiki/HueOptions)
- [LightEditOptions](../wiki/LightEditOptions)
- [LightIsCapableOfColor](../wiki/LightIsCapableOfColor)
- [LightIsCapableOfColorTemperature](../wiki/LightIsCapableOfColorTemperature)
- [LightIsCapableOfDimming](../wiki/LightIsCapableOfDimming)
- [LightIsCapableOfGradient](../wiki/LightIsCapableOfGradient)
- [LocalHueConnectionsOptions](../wiki/LocalHueConnectionsOptions)
- [MotionEditOptions](../wiki/MotionEditOptions)
- [NamedResourceEditOptions](../wiki/NamedResourceEditOptions)
- [RGB](../wiki/RGB)
- [RateLimits](../wiki/RateLimits)
- [Request](../wiki/Request)
- [ResourceIdentifier](../wiki/ResourceIdentifier)
- [ResourceTypesGet](../wiki/ResourceTypesGet)
- [ResourceTypesPost](../wiki/ResourceTypesPost)
- [ResourceTypesPut](../wiki/ResourceTypesPut)
- [Resources](../wiki/Resources)
- [Response](../wiki/Response)
- [RoomEditOptions](../wiki/RoomEditOptions)
- [SceneAction](../wiki/SceneAction)
- [SceneEditOptions](../wiki/SceneEditOptions)
- [ScenePalette](../wiki/ScenePalette)
- [XyPoint](../wiki/XyPoint)
- [ZoneEditOptions](../wiki/ZoneEditOptions)

### Type Aliases

- [By](../wiki/Exports#by)
- [DeviceEditOptions](../wiki/Exports#deviceeditoptions)
- [Force](../wiki/Exports#force)
- [NamedResourceCreateOptions](../wiki/Exports#namedresourcecreateoptions)
- [NarrowResource](../wiki/Exports#narrowresource)
- [ResourceConstructorSignature](../wiki/Exports#resourceconstructorsignature)
- [ResourceTypeGet](../wiki/Exports#resourcetypeget)
- [ResourceTypePost](../wiki/Exports#resourcetypepost)
- [ResourceTypePut](../wiki/Exports#resourcetypeput)
- [RoomCreateOptions](../wiki/Exports#roomcreateoptions)
- [SceneCreateOptions](../wiki/Exports#scenecreateoptions)
- [ZoneCreateOptions](../wiki/Exports#zonecreateoptions)

### Variables

- [CA](../wiki/Exports#ca)
- [Events](../wiki/Exports#events)
- [GAMUT\_A](../wiki/Exports#gamut_a)
- [GAMUT\_B](../wiki/Exports#gamut_b)
- [GAMUT\_C](../wiki/Exports#gamut_c)
- [RateLimits](../wiki/Exports#ratelimits)

### Functions

- [checkXyInReach](../wiki/Exports#checkxyinreach)
- [clone](../wiki/Exports#clone)
- [createGamut](../wiki/Exports#creategamut)
- [createResourceIdentifier](../wiki/Exports#createresourceidentifier)
- [createXy](../wiki/Exports#createxy)
- [crossPoints](../wiki/Exports#crosspoints)
- [fromHex](../wiki/Exports#fromhex)
- [fromRGB](../wiki/Exports#fromrgb)
- [getClosestXy](../wiki/Exports#getclosestxy)
- [getClosestXyToLine](../wiki/Exports#getclosestxytoline)
- [getDistanceBetweenXy](../wiki/Exports#getdistancebetweenxy)
- [hexToRgb](../wiki/Exports#hextorgb)
- [merge](../wiki/Exports#merge)
- [resolveGamutByType](../wiki/Exports#resolvegamutbytype)
- [rgbToHex](../wiki/Exports#rgbtohex)
- [toHex](../wiki/Exports#tohex)
- [toRGB](../wiki/Exports#torgb)

## Type Aliases

### By

Ƭ **By**: `string` \| [`ResourceIdentifier`](../wiki/ResourceIdentifier)

#### Defined in

[src/managers/Manager.ts:7](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L7)

___

### DeviceEditOptions

Ƭ **DeviceEditOptions**: `ArcheTypeResourceEditOptions`

#### Defined in

[src/structures/Device.ts:5](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Device.ts#L5)

___

### Force

Ƭ **Force**<`B`, `T`\>: `B` extends ``true`` ? [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\> : [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\> \| `undefined`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `B` | extends `boolean` |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Defined in

[src/managers/Manager.ts:9](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L9)

___

### NamedResourceCreateOptions

Ƭ **NamedResourceCreateOptions**: `Required`<[`NamedResourceEditOptions`](../wiki/NamedResourceEditOptions)\>

#### Defined in

[src/structures/NamedResource.ts:10](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/NamedResource.ts#L10)

___

### NarrowResource

Ƭ **NarrowResource**<`T`\>: [`Resources`](../wiki/Resources)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) = [`ResourceType`](../wiki/ResourceType) |

#### Defined in

[src/structures/Resource.ts:48](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Resource.ts#L48)

___

### ResourceConstructorSignature

Ƭ **ResourceConstructorSignature**<`T`\>: (`bridge`: [`Hue`](../wiki/Hue), `data`: `any`) => [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Type declaration

• (`bridge`, `data`)

##### Parameters

| Name | Type |
| :------ | :------ |
| `bridge` | [`Hue`](../wiki/Hue) |
| `data` | `any` |

#### Defined in

[src/managers/Manager.ts:13](https://github.com/S222em/hue.ts/blob/677f29a/src/managers/Manager.ts#L13)

___

### ResourceTypeGet

Ƭ **ResourceTypeGet**<`T`\>: [`ResourceTypesGet`](../wiki/ResourceTypesGet)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Defined in

[src/api/ResourceType.ts:81](https://github.com/S222em/hue.ts/blob/677f29a/src/api/ResourceType.ts#L81)

___

### ResourceTypePost

Ƭ **ResourceTypePost**<`T`\>: [`ResourceTypesPost`](../wiki/ResourceTypesPost)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Defined in

[src/api/ResourceType.ts:141](https://github.com/S222em/hue.ts/blob/677f29a/src/api/ResourceType.ts#L141)

___

### ResourceTypePut

Ƭ **ResourceTypePut**<`T`\>: [`ResourceTypesPut`](../wiki/ResourceTypesPut)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Defined in

[src/api/ResourceType.ts:111](https://github.com/S222em/hue.ts/blob/677f29a/src/api/ResourceType.ts#L111)

___

### RoomCreateOptions

Ƭ **RoomCreateOptions**: `Required`<[`RoomEditOptions`](../wiki/RoomEditOptions)\>

#### Defined in

[src/structures/Room.ts:11](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Room.ts#L11)

___

### SceneCreateOptions

Ƭ **SceneCreateOptions**: `Pick`<`Required`<[`SceneEditOptions`](../wiki/SceneEditOptions)\>, ``"name"`` \| ``"actions"``\>

#### Defined in

[src/structures/Scene.ts:42](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Scene.ts#L42)

___

### ZoneCreateOptions

Ƭ **ZoneCreateOptions**: `Required`<[`ZoneEditOptions`](../wiki/ZoneEditOptions)\>

#### Defined in

[src/structures/Zone.ts:11](https://github.com/S222em/hue.ts/blob/677f29a/src/structures/Zone.ts#L11)

## Variables

### CA

• `Const` **CA**: `string`

#### Defined in

[src/hue/Hue.ts:19](https://github.com/S222em/hue.ts/blob/677f29a/src/hue/Hue.ts#L19)

___

### Events

• `Const` **Events**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Add` | ``"add"`` |
| `BridgeAdd` | ``"bridgeAdd"`` |
| `BridgeDelete` | ``"bridgeDelete"`` |
| `BridgeUpdate` | ``"bridgeUpdate"`` |
| `Debug` | ``"debug"`` |
| `Delete` | ``"delete"`` |
| `DeviceAdd` | ``"deviceAdd"`` |
| `DeviceDelete` | ``"deviceDelete"`` |
| `DevicePowerAdd` | ``"devicePowerAdd"`` |
| `DevicePowerDelete` | ``"devicePowerDelete"`` |
| `DevicePowerUpdate` | ``"devicePowerUpdate"`` |
| `DeviceUpdate` | ``"deviceUpdate"`` |
| `Error` | ``"error"`` |
| `GroupedLightAdd` | ``"groupedLightAdd"`` |
| `GroupedLightDelete` | ``"groupedLightDelete"`` |
| `GroupedLightUpdate` | ``"groupedLightUpdate"`` |
| `LightAdd` | ``"lightAdd"`` |
| `LightDelete` | ``"lightDelete"`` |
| `LightUpdate` | ``"lightUpdate"`` |
| `MotionAdd` | ``"motionAdd"`` |
| `MotionDelete` | ``"motionDelete"`` |
| `MotionUpdate` | ``"motionUpdate"`` |
| `Raw` | ``"raw"`` |
| `Ready` | ``"ready"`` |
| `Request` | ``"request"`` |
| `Response` | ``"response"`` |
| `RoomAdd` | ``"roomAdd"`` |
| `RoomDelete` | ``"roomDelete"`` |
| `RoomUpdate` | ``"roomUpdate"`` |
| `SceneAdd` | ``"sceneAdd"`` |
| `SceneDelete` | ``"sceneDelete"`` |
| `SceneUpdate` | ``"sceneUpdate"`` |
| `Update` | ``"update"`` |
| `ZigbeeConnectivityAdd` | ``"zigbeeConnectivityAdd"`` |
| `ZigbeeConnectivityDelete` | ``"zigbeeConnectivityDelete"`` |
| `ZigbeeConnectivityUpdate` | ``"zigbeeConnectivityUpdate"`` |
| `ZigbeeDeviceDiscoveryAdd` | ``"zigbeeDeviceDiscoveryAdd"`` |
| `ZigbeeDeviceDiscoveryDelete` | ``"zigbeeDeviceDiscoveryDelete"`` |
| `ZigbeeDeviceDiscoveryUpdate` | ``"zigbeeDeviceDiscoveryUpdate"`` |
| `ZoneAdd` | ``"zoneAdd"`` |
| `ZoneDelete` | ``"zoneDelete"`` |
| `ZoneUpdate` | ``"zoneUpdate"`` |

#### Defined in

[src/hue/HueEvents.ts:16](https://github.com/S222em/hue.ts/blob/677f29a/src/hue/HueEvents.ts#L16)

___

### GAMUT\_A

• `Const` **GAMUT\_A**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/color/gamut.ts:13](https://github.com/S222em/hue.ts/blob/677f29a/src/color/gamut.ts#L13)

___

### GAMUT\_B

• `Const` **GAMUT\_B**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/color/gamut.ts:14](https://github.com/S222em/hue.ts/blob/677f29a/src/color/gamut.ts#L14)

___

### GAMUT\_C

• `Const` **GAMUT\_C**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/color/gamut.ts:15](https://github.com/S222em/hue.ts/blob/677f29a/src/color/gamut.ts#L15)

___

### RateLimits

• **RateLimits**: [`RateLimits`](../wiki/Exports#ratelimits)

#### Defined in

[src/connections/Limit.ts:5](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Limit.ts#L5)

[src/connections/Limit.ts:9](https://github.com/S222em/hue.ts/blob/677f29a/src/connections/Limit.ts#L9)

## Functions

### checkXyInReach

▸ **checkXyInReach**(`point`, `gamut`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `point` | [`XyPoint`](../wiki/XyPoint) |
| `gamut` | [`Gamut`](../wiki/Gamut) |

#### Returns

`boolean`

#### Defined in

[src/color/xy.ts:17](https://github.com/S222em/hue.ts/blob/677f29a/src/color/xy.ts#L17)

___

### clone

▸ **clone**<`T`\>(`object`): `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Record`<`string`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `object` | `T` |

#### Returns

`T`

#### Defined in

[src/util/clone.ts:1](https://github.com/S222em/hue.ts/blob/677f29a/src/util/clone.ts#L1)

___

### createGamut

▸ **createGamut**(`red`, `green`, `blue`): [`Gamut`](../wiki/Gamut)

#### Parameters

| Name | Type |
| :------ | :------ |
| `red` | [`XyPoint`](../wiki/XyPoint) |
| `green` | [`XyPoint`](../wiki/XyPoint) |
| `blue` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`Gamut`](../wiki/Gamut)

#### Defined in

[src/color/gamut.ts:9](https://github.com/S222em/hue.ts/blob/677f29a/src/color/gamut.ts#L9)

___

### createResourceIdentifier

▸ **createResourceIdentifier**<`T`\>(`id`, `type`): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ResourceType`](../wiki/ResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `type` | `T` |

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Defined in

[src/util/resourceIdentifier.ts:4](https://github.com/S222em/hue.ts/blob/677f29a/src/util/resourceIdentifier.ts#L4)

___

### createXy

▸ **createXy**(`x`, `y`, `z?`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `z?` | `number` |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/xy.ts:9](https://github.com/S222em/hue.ts/blob/677f29a/src/color/xy.ts#L9)

___

### crossPoints

▸ **crossPoints**(`a`, `b`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | [`XyPoint`](../wiki/XyPoint) |
| `b` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`number`

#### Defined in

[src/color/xy.ts:13](https://github.com/S222em/hue.ts/blob/677f29a/src/color/xy.ts#L13)

___

### fromHex

▸ **fromHex**(`hex`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/hex.ts:25](https://github.com/S222em/hue.ts/blob/677f29a/src/color/hex.ts#L25)

___

### fromRGB

▸ **fromRGB**(`rgb`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `rgb` | [`RGB`](../wiki/RGB) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/rgb.ts:38](https://github.com/S222em/hue.ts/blob/677f29a/src/color/rgb.ts#L38)

___

### getClosestXy

▸ **getClosestXy**(`point`, `gamut`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `point` | [`XyPoint`](../wiki/XyPoint) |
| `gamut` | [`Gamut`](../wiki/Gamut) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/xy.ts:47](https://github.com/S222em/hue.ts/blob/677f29a/src/color/xy.ts#L47)

___

### getClosestXyToLine

▸ **getClosestXyToLine**(`xy`, `a`, `b`): [`XyPoint`](../wiki/XyPoint)

#### Parameters

| Name | Type |
| :------ | :------ |
| `xy` | [`XyPoint`](../wiki/XyPoint) |
| `a` | [`XyPoint`](../wiki/XyPoint) |
| `b` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`XyPoint`](../wiki/XyPoint)

#### Defined in

[src/color/xy.ts:35](https://github.com/S222em/hue.ts/blob/677f29a/src/color/xy.ts#L35)

___

### getDistanceBetweenXy

▸ **getDistanceBetweenXy**(`a`, `b`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | [`XyPoint`](../wiki/XyPoint) |
| `b` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`number`

#### Defined in

[src/color/xy.ts:28](https://github.com/S222em/hue.ts/blob/677f29a/src/color/xy.ts#L28)

___

### hexToRgb

▸ **hexToRgb**(`hex`): [`RGB`](../wiki/RGB)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

[`RGB`](../wiki/RGB)

#### Defined in

[src/color/hex.ts:8](https://github.com/S222em/hue.ts/blob/677f29a/src/color/hex.ts#L8)

___

### merge

▸ **merge**<`T`\>(`target`, `source`): `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Record`<`string`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `Record`<`string`, `any`\> |
| `source` | `Record`<`string`, `any`\> |

#### Returns

`T`

#### Defined in

[src/util/merge.ts:1](https://github.com/S222em/hue.ts/blob/677f29a/src/util/merge.ts#L1)

___

### resolveGamutByType

▸ **resolveGamutByType**(`type`): [`Gamut`](../wiki/Gamut)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | ``"A"`` \| ``"B"`` \| ``"C"`` |

#### Returns

[`Gamut`](../wiki/Gamut)

#### Defined in

[src/color/gamut.ts:17](https://github.com/S222em/hue.ts/blob/677f29a/src/color/gamut.ts#L17)

___

### rgbToHex

▸ **rgbToHex**(`«destructured»`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [`RGB`](../wiki/RGB) |

#### Returns

`string`

#### Defined in

[src/color/hex.ts:4](https://github.com/S222em/hue.ts/blob/677f29a/src/color/hex.ts#L4)

___

### toHex

▸ **toHex**(`point`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `point` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

`string`

#### Defined in

[src/color/hex.ts:19](https://github.com/S222em/hue.ts/blob/677f29a/src/color/hex.ts#L19)

___

### toRGB

▸ **toRGB**(`point`): [`RGB`](../wiki/RGB)

#### Parameters

| Name | Type |
| :------ | :------ |
| `point` | [`XyPoint`](../wiki/XyPoint) |

#### Returns

[`RGB`](../wiki/RGB)

#### Defined in

[src/color/rgb.ts:9](https://github.com/S222em/hue.ts/blob/677f29a/src/color/rgb.ts#L9)
