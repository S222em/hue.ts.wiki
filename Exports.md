# hue.ts

## Table of contents

### Enumerations

- [ApiResourceType](../wiki/ApiResourceType)
- [Colors](../wiki/Colors)
- [LightExtendedType](../wiki/LightExtendedType)

### Classes

- [Bridge](../wiki/Bridge)
- [ColorLight](../wiki/ColorLight)
- [ColorResolver](../wiki/ColorResolver)
- [Device](../wiki/Device)
- [DeviceManager](../wiki/DeviceManager)
- [DimmableLight](../wiki/DimmableLight)
- [Gamut](../wiki/Gamut)
- [GradientLight](../wiki/GradientLight)
- [Group](../wiki/Group)
- [GroupedLight](../wiki/GroupedLight)
- [GroupedLightManager](../wiki/GroupedLightManager)
- [Light](../wiki/Light)
- [LightCapabilities](../wiki/LightCapabilities)
- [LightManager](../wiki/LightManager)
- [Manager](../wiki/Manager)
- [NamedResource](../wiki/NamedResource)
- [Product](../wiki/Product)
- [REST](../wiki/REST)
- [RequestManager](../wiki/RequestManager)
- [Resource](../wiki/Resource)
- [ResourceManager](../wiki/ResourceManager)
- [Room](../wiki/Room)
- [RoomManager](../wiki/RoomManager)
- [Route](../wiki/Route)
- [RouteHandler](../wiki/RouteHandler)
- [Scene](../wiki/Scene)
- [SceneAction](../wiki/SceneAction)
- [SceneActionManager](../wiki/SceneActionManager)
- [SceneManager](../wiki/SceneManager)
- [TemperatureLight](../wiki/TemperatureLight)
- [XyPoint](../wiki/XyPoint)
- [Zone](../wiki/Zone)
- [ZoneManager](../wiki/ZoneManager)

### Interfaces

- [ApiColor](../wiki/ApiColor)
- [ApiColorTemperature](../wiki/ApiColorTemperature)
- [ApiConnectedResource](../wiki/ApiConnectedResource)
- [ApiDimming](../wiki/ApiDimming)
- [ApiError](../wiki/ApiError)
- [ApiGradient](../wiki/ApiGradient)
- [ApiGroupedLight](../wiki/ApiGroupedLight)
- [ApiLight](../wiki/ApiLight)
- [ApiMetadata](../wiki/ApiMetadata)
- [ApiOn](../wiki/ApiOn)
- [ApiReturnGet](../wiki/ApiReturnGet)
- [ApiReturnPut](../wiki/ApiReturnPut)
- [ApiRoom](../wiki/ApiRoom)
- [ApiScene](../wiki/ApiScene)
- [ApiSceneAction](../wiki/ApiSceneAction)
- [ApiZone](../wiki/ApiZone)
- [BridgeEvents](../wiki/BridgeEvents)
- [BridgeOptions](../wiki/BridgeOptions)
- [DeviceEditOptions](../wiki/DeviceEditOptions)
- [GamutOptions](../wiki/GamutOptions)
- [GroupEditOptions](../wiki/GroupEditOptions)
- [GroupStateOptions](../wiki/GroupStateOptions)
- [GroupedLightStateOptions](../wiki/GroupedLightStateOptions)
- [LightEditOptions](../wiki/LightEditOptions)
- [LightStateOptions](../wiki/LightStateOptions)
- [ManagerOptions](../wiki/ManagerOptions)
- [ResourceManagerOptions](../wiki/ResourceManagerOptions)
- [RouteOptions](../wiki/RouteOptions)
- [RouteRateLimitOptions](../wiki/RouteRateLimitOptions)
- [SceneActionEditOptions](../wiki/SceneActionEditOptions)
- [SceneApplyOptions](../wiki/SceneApplyOptions)
- [SceneEditOptions](../wiki/SceneEditOptions)
- [TransitionOptions](../wiki/TransitionOptions)

### Type aliases

- [ApiGroupedLightGet](../wiki/Exports#apigroupedlightget-1)
- [ApiGroupedLightPut](../wiki/Exports#apigroupedlightput-1)
- [ApiLightGet](../wiki/Exports#apilightget-1)
- [ApiLightPut](../wiki/Exports#apilightput-1)
- [ApiReturnDelete](../wiki/Exports#apireturndelete-1)
- [ApiReturnPost](../wiki/Exports#apireturnpost-1)
- [ApiRoomGet](../wiki/Exports#apiroomget-1)
- [ApiRoomPut](../wiki/Exports#apiroomput-1)
- [ApiSceneDelete](../wiki/Exports#apiscenedelete-1)
- [ApiSceneGet](../wiki/Exports#apisceneget-1)
- [ApiScenePost](../wiki/Exports#apiscenepost-1)
- [ApiScenePut](../wiki/Exports#apisceneput-1)
- [ApiZoneGet](../wiki/Exports#apizoneget-1)
- [ApiZonePut](../wiki/Exports#apizoneput-1)
- [GroupedLightResolvable](../wiki/Exports#groupedlightresolvable-1)
- [LightResolvable](../wiki/Exports#lightresolvable-1)
- [RoomResolvable](../wiki/Exports#roomresolvable-1)
- [RouteLike](../wiki/Exports#routelike-1)
- [SceneResolvable](../wiki/Exports#sceneresolvable-1)
- [ZoneResolvable](../wiki/Exports#zoneresolvable-1)

### Variables

- [BridgeCA](../wiki/Exports#bridgeca-1)
- [Events](../wiki/Exports#events-1)
- [Routes](../wiki/Exports#routes-1)

### Functions

- [deviceEditTransformer](../wiki/Exports#deviceedittransformer-1)
- [groupEditTransformer](../wiki/Exports#groupedittransformer-1)
- [groupedLightStateTransformer](../wiki/Exports#groupedlightstatetransformer-1)
- [lightEditTransformer](../wiki/Exports#lightedittransformer-1)
- [lightStateTransformer](../wiki/Exports#lightstatetransformer-1)
- [sceneActionEditTransformer](../wiki/Exports#sceneactionedittransformer-1)
- [sceneEditTransformer](../wiki/Exports#sceneedittransformer-1)

## Type aliases

### ApiGroupedLightGet

Ƭ **ApiGroupedLightGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiGroupedLight`](../wiki/ApiGroupedLight)\>

#### Defined in

[src/types/api/grouped_light.ts:13](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/grouped_light.ts#L13)

___

### ApiGroupedLightPut

Ƭ **ApiGroupedLightPut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`GroupedLight`](../wiki/ApiResourceType#groupedlight-1)\>

#### Defined in

[src/types/api/grouped_light.ts:14](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/grouped_light.ts#L14)

___

### ApiLightGet

Ƭ **ApiLightGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiLight`](../wiki/ApiLight)\>

#### Defined in

[src/types/api/light.ts:65](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/light.ts#L65)

___

### ApiLightPut

Ƭ **ApiLightPut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Light`](../wiki/ApiResourceType#light-1)\>

#### Defined in

[src/types/api/light.ts:66](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/light.ts#L66)

___

### ApiReturnDelete

Ƭ **ApiReturnDelete**<`T`\>: [`ApiReturnPut`](../wiki/ApiReturnPut)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/types/api/common.ts:47](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/common.ts#L47)

___

### ApiReturnPost

Ƭ **ApiReturnPost**<`T`\>: [`ApiReturnPut`](../wiki/ApiReturnPut)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/types/api/common.ts:48](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/common.ts#L48)

___

### ApiRoomGet

Ƭ **ApiRoomGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiRoom`](../wiki/ApiRoom)\>

#### Defined in

[src/types/api/room.ts:11](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/room.ts#L11)

___

### ApiRoomPut

Ƭ **ApiRoomPut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Room`](../wiki/ApiResourceType#room-1)\>

#### Defined in

[src/types/api/room.ts:12](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/room.ts#L12)

___

### ApiSceneDelete

Ƭ **ApiSceneDelete**: [`ApiReturnDelete`](../wiki/Exports#apireturndelete-1)<[`Scene`](../wiki/ApiResourceType#scene-1)\>

#### Defined in

[src/types/api/scene.ts:44](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/scene.ts#L44)

___

### ApiSceneGet

Ƭ **ApiSceneGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiScene`](../wiki/ApiScene)\>

#### Defined in

[src/types/api/scene.ts:42](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/scene.ts#L42)

___

### ApiScenePost

Ƭ **ApiScenePost**: [`ApiReturnPost`](../wiki/Exports#apireturnpost-1)<[`Scene`](../wiki/ApiResourceType#scene-1)\>

#### Defined in

[src/types/api/scene.ts:45](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/scene.ts#L45)

___

### ApiScenePut

Ƭ **ApiScenePut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Scene`](../wiki/ApiResourceType#scene-1)\>

#### Defined in

[src/types/api/scene.ts:43](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/scene.ts#L43)

___

### ApiZoneGet

Ƭ **ApiZoneGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiZone`](../wiki/ApiZone)\>

#### Defined in

[src/types/api/zone.ts:11](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/zone.ts#L11)

___

### ApiZonePut

Ƭ **ApiZonePut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Zone`](../wiki/ApiResourceType#zone-1)\>

#### Defined in

[src/types/api/zone.ts:12](https://github.com/S222em/hue.ts/blob/fb52e3f/src/types/api/zone.ts#L12)

___

### GroupedLightResolvable

Ƭ **GroupedLightResolvable**: [`GroupedLight`](../wiki/GroupedLight) \| ``"string"``

#### Defined in

[src/structures/GroupedLight.ts:8](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/GroupedLight.ts#L8)

___

### LightResolvable

Ƭ **LightResolvable**: [`Light`](../wiki/Light) \| `string`

#### Defined in

[src/structures/Light.ts:19](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Light.ts#L19)

___

### RoomResolvable

Ƭ **RoomResolvable**: [`Room`](../wiki/Room) \| `string`

#### Defined in

[src/structures/Room.ts:9](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Room.ts#L9)

___

### RouteLike

Ƭ **RouteLike**: \`/${string}\`

#### Defined in

[src/bridge/rest/Route.ts:3](https://github.com/S222em/hue.ts/blob/fb52e3f/src/bridge/rest/Route.ts#L3)

___

### SceneResolvable

Ƭ **SceneResolvable**: [`Scene`](../wiki/Scene) \| `string`

#### Defined in

[src/structures/Scene.ts:11](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Scene.ts#L11)

___

### ZoneResolvable

Ƭ **ZoneResolvable**: [`Zone`](../wiki/Zone) \| `string`

#### Defined in

[src/structures/Zone.ts:8](https://github.com/S222em/hue.ts/blob/fb52e3f/src/structures/Zone.ts#L8)

## Variables

### BridgeCA

• `Const` **BridgeCA**: `string`

#### Defined in

[src/bridge/Bridge.ts:23](https://github.com/S222em/hue.ts/blob/fb52e3f/src/bridge/Bridge.ts#L23)

___

### Events

• `Const` **Events**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ApiRequest` | ``"apiRequest"`` |
| `ApiResponse` | ``"apiResponse"`` |
| `Debug` | ``"debug"`` |
| `DeviceAdd` | ``"deviceAdd"`` |
| `DeviceDelete` | ``"deviceDelete"`` |
| `DeviceUpdate` | ``"deviceUpdate"`` |
| `Disconnect` | ``"disconnect"`` |
| `Error` | ``"error"`` |
| `GroupedLightAdd` | ``"groupedLightAdd"`` |
| `GroupedLightDelete` | ``"groupedLightDelete"`` |
| `GroupedLightUpdate` | ``"groupedLightUpdate"`` |
| `LightAdd` | ``"lightAdd"`` |
| `LightDelete` | ``"lightDelete"`` |
| `LightUpdate` | ``"lightUpdate"`` |
| `RateLimited` | ``"rateLimited"`` |
| `Raw` | ``"raw"`` |
| `Ready` | ``"ready"`` |
| `RoomAdd` | ``"roomAdd"`` |
| `RoomDelete` | ``"roomDelete"`` |
| `RoomUpdate` | ``"roomUpdate"`` |
| `SceneAdd` | ``"sceneAdd"`` |
| `SceneDelete` | ``"sceneDelete"`` |
| `SceneUpdate` | ``"sceneUpdate"`` |
| `ZoneAdd` | ``"zoneAdd"`` |
| `ZoneDelete` | ``"zoneDelete"`` |
| `ZoneUpdate` | ``"zoneUpdate"`` |

#### Defined in

[src/util/Events.ts:32](https://github.com/S222em/hue.ts/blob/fb52e3f/src/util/Events.ts#L32)

___

### Routes

• `Const` **Routes**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `device` | [`Route`](../wiki/Route) |
| `groupedLight` | [`Route`](../wiki/Route) |
| `light` | [`Route`](../wiki/Route) |
| `resource` | [`Route`](../wiki/Route) |
| `room` | [`Route`](../wiki/Route) |
| `scene` | [`Route`](../wiki/Route) |
| `zone` | [`Route`](../wiki/Route) |

#### Defined in

[src/util/Routes.ts:6](https://github.com/S222em/hue.ts/blob/fb52e3f/src/util/Routes.ts#L6)

## Functions

### deviceEditTransformer

▸ **deviceEditTransformer**(`options`): `ApiDevice`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`DeviceEditOptions`](../wiki/DeviceEditOptions) |

#### Returns

`ApiDevice`

#### Defined in

[src/transformers/DeviceEdit.ts:7](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/DeviceEdit.ts#L7)

___

### groupEditTransformer

▸ **groupEditTransformer**(`options`, `group`): [`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupEditOptions`](../wiki/GroupEditOptions) |
| `group` | [`Group`](../wiki/Group)<[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)\> |

#### Returns

[`ApiRoom`](../wiki/ApiRoom) \| [`ApiZone`](../wiki/ApiZone)

#### Defined in

[src/transformers/GroupEdit.ts:12](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/GroupEdit.ts#L12)

___

### groupedLightStateTransformer

▸ **groupedLightStateTransformer**(`options`): [`ApiGroupedLight`](../wiki/ApiGroupedLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`GroupedLightStateOptions`](../wiki/GroupedLightStateOptions) |

#### Returns

[`ApiGroupedLight`](../wiki/ApiGroupedLight)

#### Defined in

[src/transformers/GroupedLightState.ts:7](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/GroupedLightState.ts#L7)

___

### lightEditTransformer

▸ **lightEditTransformer**(`options`): [`ApiLight`](../wiki/ApiLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightEditOptions`](../wiki/LightEditOptions) |

#### Returns

[`ApiLight`](../wiki/ApiLight)

#### Defined in

[src/transformers/LightEdit.ts:7](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/LightEdit.ts#L7)

___

### lightStateTransformer

▸ **lightStateTransformer**(`options`, `light`): [`ApiLight`](../wiki/ApiLight)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`LightStateOptions`](../wiki/LightStateOptions) |
| `light` | [`Light`](../wiki/Light) |

#### Returns

[`ApiLight`](../wiki/ApiLight)

#### Defined in

[src/transformers/LightState.ts:12](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/LightState.ts#L12)

___

### sceneActionEditTransformer

▸ **sceneActionEditTransformer**(`options`, `light`): [`ApiSceneAction`](../wiki/ApiSceneAction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`SceneActionEditOptions`](../wiki/SceneActionEditOptions) |
| `light` | [`Light`](../wiki/Light) |

#### Returns

[`ApiSceneAction`](../wiki/ApiSceneAction)

#### Defined in

[src/transformers/SceneActionEdit.ts:15](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/SceneActionEdit.ts#L15)

___

### sceneEditTransformer

▸ **sceneEditTransformer**(`options`, `scene`): [`ApiScene`](../wiki/ApiScene)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`SceneEditOptions`](../wiki/SceneEditOptions) |
| `scene` | [`Scene`](../wiki/Scene) |

#### Returns

[`ApiScene`](../wiki/ApiScene)

#### Defined in

[src/transformers/SceneEdit.ts:10](https://github.com/S222em/hue.ts/blob/fb52e3f/src/transformers/SceneEdit.ts#L10)
