# hue.ts

## Table of contents

### Enumerations

- [ApiResourceType](../wiki/ApiResourceType)
- [LightCapabilities](../wiki/LightCapabilities)
- [RestRequestType](../wiki/RestRequestType)

### Classes

- [Bridge](../wiki/Bridge)
- [Device](../wiki/Device)
- [DimmableLight](../wiki/DimmableLight)
- [GroupedLight](../wiki/GroupedLight)
- [Light](../wiki/Light)
- [Limit](../wiki/Limit)
- [MirekLight](../wiki/MirekLight)
- [NamedResource](../wiki/NamedResource)
- [Resource](../wiki/Resource)
- [ResourceManager](../wiki/ResourceManager)
- [Rest](../wiki/Rest)
- [Room](../wiki/Room)
- [Scene](../wiki/Scene)
- [Sse](../wiki/Sse)
- [XyLight](../wiki/XyLight)
- [XysLight](../wiki/XysLight)
- [Zone](../wiki/Zone)

### Interfaces

- [ApiDeviceGet](../wiki/ApiDeviceGet)
- [ApiDevicePut](../wiki/ApiDevicePut)
- [ApiGroupedLightGet](../wiki/ApiGroupedLightGet)
- [ApiGroupedLightPut](../wiki/ApiGroupedLightPut)
- [ApiLightGet](../wiki/ApiLightGet)
- [ApiLightPut](../wiki/ApiLightPut)
- [ApiResourceTypesGet](../wiki/ApiResourceTypesGet)
- [ApiResourceTypesPost](../wiki/ApiResourceTypesPost)
- [ApiResourceTypesPut](../wiki/ApiResourceTypesPut)
- [ApiRoomGet](../wiki/ApiRoomGet)
- [ApiRoomPost](../wiki/ApiRoomPost)
- [ApiRoomPut](../wiki/ApiRoomPut)
- [ApiSceneGet](../wiki/ApiSceneGet)
- [ApiScenePost](../wiki/ApiScenePost)
- [ApiScenePut](../wiki/ApiScenePut)
- [ApiZoneGet](../wiki/ApiZoneGet)
- [ApiZonePost](../wiki/ApiZonePost)
- [ApiZonePut](../wiki/ApiZonePut)
- [BridgeConnectionOptions](../wiki/BridgeConnectionOptions)
- [BridgeEvents](../wiki/BridgeEvents)
- [BridgeOptions](../wiki/BridgeOptions)
- [DeviceEditOptions](../wiki/DeviceEditOptions)
- [DimmableLightEditOptions](../wiki/DimmableLightEditOptions)
- [ExternalBridgeConnectionOptions](../wiki/ExternalBridgeConnectionOptions)
- [Gamut](../wiki/Gamut)
- [GroupedLightEditOptions](../wiki/GroupedLightEditOptions)
- [LightEditOptions](../wiki/LightEditOptions)
- [LightStateOptions](../wiki/LightStateOptions)
- [Lights](../wiki/Lights)
- [LocalBridgeConnectionsOptions](../wiki/LocalBridgeConnectionsOptions)
- [MirekLightEditOptions](../wiki/MirekLightEditOptions)
- [RGB](../wiki/RGB)
- [RateLimits](../wiki/RateLimits)
- [Request](../wiki/Request)
- [ResolveOptions](../wiki/ResolveOptions)
- [ResourceIdentifier](../wiki/ResourceIdentifier)
- [Resources](../wiki/Resources)
- [Response](../wiki/Response)
- [RoomEditOptions](../wiki/RoomEditOptions)
- [SceneAction](../wiki/SceneAction)
- [SceneEditOptions](../wiki/SceneEditOptions)
- [ScenePalette](../wiki/ScenePalette)
- [XyLightEditOptions](../wiki/XyLightEditOptions)
- [XyPoint](../wiki/XyPoint)
- [XysLightEditOptions](../wiki/XysLightEditOptions)
- [ZoneEditOptions](../wiki/ZoneEditOptions)

### Type Aliases

- [ApiResourceTypeGet](../wiki/Exports#apiresourcetypeget)
- [ApiResourceTypePost](../wiki/Exports#apiresourcetypepost)
- [ApiResourceTypePut](../wiki/Exports#apiresourcetypeput)
- [NarrowLight](../wiki/Exports#narrowlight)
- [NarrowResource](../wiki/Exports#narrowresource)
- [Resolvable](../wiki/Exports#resolvable)
- [Resolved](../wiki/Exports#resolved)

### Variables

- [CA](../wiki/Exports#ca)
- [Events](../wiki/Exports#events)
- [GAMUT\_A](../wiki/Exports#gamut_a)
- [GAMUT\_B](../wiki/Exports#gamut_b)
- [GAMUT\_C](../wiki/Exports#gamut_c)
- [RESOURCES](../wiki/Exports#resources)
- [RESOURCES\_EVENTS](../wiki/Exports#resources_events)
- [RateLimits](../wiki/Exports#ratelimits)

### Functions

- [areIdentifiersEqual](../wiki/Exports#areidentifiersequal)
- [checkXyInReach](../wiki/Exports#checkxyinreach)
- [clone](../wiki/Exports#clone)
- [createGamut](../wiki/Exports#creategamut)
- [createResourceIdentifier](../wiki/Exports#createresourceidentifier)
- [createXy](../wiki/Exports#createxy)
- [crossPoints](../wiki/Exports#crosspoints)
- [findResourceByTypeInArray](../wiki/Exports#findresourcebytypeinarray)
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

### ApiResourceTypeGet

Ƭ **ApiResourceTypeGet**<`T`\>: [`ApiResourceTypesGet`](../wiki/ApiResourceTypesGet)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/api/ApiResourceType.ts:71](https://github.com/S222em/hue.ts/blob/112f554/src/api/ApiResourceType.ts#L71)

___

### ApiResourceTypePost

Ƭ **ApiResourceTypePost**<`T`\>: [`ApiResourceTypesPost`](../wiki/ApiResourceTypesPost)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/api/ApiResourceType.ts:129](https://github.com/S222em/hue.ts/blob/112f554/src/api/ApiResourceType.ts#L129)

___

### ApiResourceTypePut

Ƭ **ApiResourceTypePut**<`T`\>: [`ApiResourceTypesPut`](../wiki/ApiResourceTypesPut)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/api/ApiResourceType.ts:100](https://github.com/S222em/hue.ts/blob/112f554/src/api/ApiResourceType.ts#L100)

___

### NarrowLight

Ƭ **NarrowLight**<`T`\>: [`Lights`](../wiki/Lights)[`T`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`LightCapabilities`](../wiki/LightCapabilities) |

#### Defined in

[src/structures/Light.ts:24](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Light.ts#L24)

___

### NarrowResource

Ƭ **NarrowResource**<`T`\>: [`Resources`](../wiki/Resources)[`T`]

export type NarrowResource<T extends ApiResourceType = ApiResourceType> = T extends ApiResourceType
	? Resources[T]
	: Resource<any> | NamedResource<any>;

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) = [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/structures/Resource.ts:45](https://github.com/S222em/hue.ts/blob/112f554/src/structures/Resource.ts#L45)

___

### Resolvable

Ƭ **Resolvable**<`T`\>: [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\> \| `string` \| [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) = [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/managers/ResourceManager.ts:50](https://github.com/S222em/hue.ts/blob/112f554/src/managers/ResourceManager.ts#L50)

___

### Resolved

Ƭ **Resolved**<`T`, `L`\>: `T` extends [`Light`](../wiki/ApiResourceType#light) ? [`NarrowLight`](../wiki/Exports#narrowlight)<`L`\> : [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |
| `L` | extends [`LightCapabilities`](../wiki/LightCapabilities) |

#### Defined in

[src/managers/ResourceManager.ts:66](https://github.com/S222em/hue.ts/blob/112f554/src/managers/ResourceManager.ts#L66)

## Variables

### CA

• `Const` **CA**: `string`

#### Defined in

[src/bridge/Bridge.ts:7](https://github.com/S222em/hue.ts/blob/112f554/src/bridge/Bridge.ts#L7)

___

### Events

• `Const` **Events**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Add` | ``"add"`` |
| `Debug` | ``"debug"`` |
| `Delete` | ``"delete"`` |
| `DeviceAdd` | ``"deviceAdd"`` |
| `DeviceDelete` | ``"deviceDelete"`` |
| `DeviceUpdate` | ``"deviceUpdate"`` |
| `Error` | ``"error"`` |
| `GroupedLightAdd` | ``"groupedLightAdd"`` |
| `GroupedLightDelete` | ``"groupedLightDelete"`` |
| `GroupedLightUpdate` | ``"groupedLightUpdate"`` |
| `LightAdd` | ``"lightAdd"`` |
| `LightDelete` | ``"lightDelete"`` |
| `LightUpdate` | ``"lightUpdate"`` |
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
| `ZoneAdd` | ``"zoneAdd"`` |
| `ZoneDelete` | ``"zoneDelete"`` |
| `ZoneUpdate` | ``"zoneUpdate"`` |

#### Defined in

[src/bridge/BridgeEvents.ts:11](https://github.com/S222em/hue.ts/blob/112f554/src/bridge/BridgeEvents.ts#L11)

___

### GAMUT\_A

• `Const` **GAMUT\_A**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/util/color/gamut.ts:13](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/gamut.ts#L13)

___

### GAMUT\_B

• `Const` **GAMUT\_B**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/util/color/gamut.ts:14](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/gamut.ts#L14)

___

### GAMUT\_C

• `Const` **GAMUT\_C**: [`Gamut`](../wiki/Gamut)

#### Defined in

[src/util/color/gamut.ts:15](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/gamut.ts#L15)

___

### RESOURCES

• `Const` **RESOURCES**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `behaviour_instance` | `undefined` |
| `behaviour_script` | `undefined` |
| `bridge` | `undefined` |
| `bridge_home` | `undefined` |
| `button` | `undefined` |
| `device` | typeof [`Device`](../wiki/Device) |
| `device_power` | `undefined` |
| `entertainment` | `undefined` |
| `entertainment_configuration` | `undefined` |
| `geofence` | `undefined` |
| `geofence_client` | `undefined` |
| `geolocation` | `undefined` |
| `grouped_light` | typeof [`GroupedLight`](../wiki/GroupedLight) |
| `homekit` | `undefined` |
| `light` | { `dimming`: typeof [`DimmableLight`](../wiki/DimmableLight) = DimmableLight; `mirek`: typeof [`MirekLight`](../wiki/MirekLight) = MirekLight; `none`: typeof [`Light`](../wiki/Light) = Light; `xy`: typeof [`XyLight`](../wiki/XyLight) = XyLight; `xys`: typeof [`XysLight`](../wiki/XysLight) = XysLight } |
| `light.dimming` | typeof [`DimmableLight`](../wiki/DimmableLight) |
| `light.mirek` | typeof [`MirekLight`](../wiki/MirekLight) |
| `light.none` | typeof [`Light`](../wiki/Light) |
| `light.xy` | typeof [`XyLight`](../wiki/XyLight) |
| `light.xys` | typeof [`XysLight`](../wiki/XysLight) |
| `light_level` | `undefined` |
| `motion` | `undefined` |
| `public_image` | `undefined` |
| `room` | typeof [`Room`](../wiki/Room) |
| `scene` | typeof [`Scene`](../wiki/Scene) |
| `temperature` | `undefined` |
| `zgp_connectivity` | `undefined` |
| `zigbee_bridge_connectivity` | `undefined` |
| `zone` | typeof [`Zone`](../wiki/Zone) |

#### Defined in

[src/managers/ResourceManager.ts:17](https://github.com/S222em/hue.ts/blob/112f554/src/managers/ResourceManager.ts#L17)

___

### RESOURCES\_EVENTS

• `Const` **RESOURCES\_EVENTS**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `behaviour_instance` | `undefined` |
| `behaviour_script` | `undefined` |
| `bridge` | `undefined` |
| `bridge_home` | `undefined` |
| `button` | `undefined` |
| `device` | (``"deviceAdd"`` \| ``"deviceUpdate"`` \| ``"deviceDelete"``)[] |
| `device_power` | `undefined` |
| `entertainment` | `undefined` |
| `entertainment_configuration` | `undefined` |
| `geofence` | `undefined` |
| `geofence_client` | `undefined` |
| `geolocation` | `undefined` |
| `grouped_light` | (``"groupedLightAdd"`` \| ``"groupedLightUpdate"`` \| ``"groupedLightDelete"``)[] |
| `homekit` | `undefined` |
| `light` | (``"lightAdd"`` \| ``"lightUpdate"`` \| ``"lightDelete"``)[] |
| `light_level` | `undefined` |
| `motion` | `undefined` |
| `public_image` | `undefined` |
| `room` | (``"roomAdd"`` \| ``"roomUpdate"`` \| ``"roomDelete"``)[] |
| `scene` | (``"sceneAdd"`` \| ``"sceneUpdate"`` \| ``"sceneDelete"``)[] |
| `temperature` | `undefined` |
| `zgp_connectivity` | `undefined` |
| `zigbee_bridge_connectivity` | `undefined` |
| `zone` | (``"zoneAdd"`` \| ``"zoneUpdate"`` \| ``"zoneDelete"``)[] |

#### Defined in

[src/connections/Sse.ts:7](https://github.com/S222em/hue.ts/blob/112f554/src/connections/Sse.ts#L7)

___

### RateLimits

• **RateLimits**: [`RateLimits`](../wiki/Exports#ratelimits)

#### Defined in

[src/connections/Limit.ts:5](https://github.com/S222em/hue.ts/blob/112f554/src/connections/Limit.ts#L5)

[src/connections/Limit.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/connections/Limit.ts#L9)

## Functions

### areIdentifiersEqual

▸ **areIdentifiersEqual**(`identifier1?`, `identifier2?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `identifier1?` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\> |
| `identifier2?` | [`ResourceIdentifier`](../wiki/ResourceIdentifier)<[`ApiResourceType`](../wiki/ApiResourceType)\> |

#### Returns

`boolean`

#### Defined in

[src/util/resourceIdentifier.ts:8](https://github.com/S222em/hue.ts/blob/112f554/src/util/resourceIdentifier.ts#L8)

___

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

[src/util/color/xy.ts:17](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/xy.ts#L17)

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

[src/util/clone.ts:1](https://github.com/S222em/hue.ts/blob/112f554/src/util/clone.ts#L1)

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

[src/util/color/gamut.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/gamut.ts#L9)

___

### createResourceIdentifier

▸ **createResourceIdentifier**<`T`\>(`id`, `type`): [`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `type` | `T` |

#### Returns

[`ResourceIdentifier`](../wiki/ResourceIdentifier)<`T`\>

#### Defined in

[src/util/resourceIdentifier.ts:4](https://github.com/S222em/hue.ts/blob/112f554/src/util/resourceIdentifier.ts#L4)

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

[src/util/color/xy.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/xy.ts#L9)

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

[src/util/color/xy.ts:13](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/xy.ts#L13)

___

### findResourceByTypeInArray

▸ **findResourceByTypeInArray**<`T`\>(`resources`, `type`, `force?`): [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\> \| `undefined`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `resources` | [`NarrowResource`](../wiki/Exports#narrowresource)[] |
| `type` | `T` |
| `force?` | `boolean` |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<`T`\> \| `undefined`

#### Defined in

[src/util/util.ts:4](https://github.com/S222em/hue.ts/blob/112f554/src/util/util.ts#L4)

▸ **findResourceByTypeInArray**<`T`\>(`resources`, `type`, `force`): [`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `resources` | [`NarrowResource`](../wiki/Exports#narrowresource)[] |
| `type` | `T` |
| `force` | ``true`` |

#### Returns

[`NarrowResource`](../wiki/Exports#narrowresource)<`T`\>

#### Defined in

[src/util/util.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/util/util.ts#L9)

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

[src/util/color/hex.ts:25](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/hex.ts#L25)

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

[src/util/color/rgb.ts:38](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/rgb.ts#L38)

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

[src/util/color/xy.ts:47](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/xy.ts#L47)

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

[src/util/color/xy.ts:35](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/xy.ts#L35)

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

[src/util/color/xy.ts:28](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/xy.ts#L28)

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

[src/util/color/hex.ts:8](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/hex.ts#L8)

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

[src/util/merge.ts:1](https://github.com/S222em/hue.ts/blob/112f554/src/util/merge.ts#L1)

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

[src/util/color/gamut.ts:17](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/gamut.ts#L17)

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

[src/util/color/hex.ts:4](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/hex.ts#L4)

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

[src/util/color/hex.ts:19](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/hex.ts#L19)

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

[src/util/color/rgb.ts:9](https://github.com/S222em/hue.ts/blob/112f554/src/util/color/rgb.ts#L9)
