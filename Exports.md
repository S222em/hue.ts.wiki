# hue.ts

## Table of contents

### Namespaces

- [ColorLight](../wiki/ColorLight)
- [Device](../wiki/Device)
- [DimmableLight](../wiki/DimmableLight)
- [GradientLight](../wiki/GradientLight)
- [Group](../wiki/Group)
- [GroupedLight](../wiki/GroupedLight)
- [Light](../wiki/Light)
- [Room](../wiki/Room)
- [Scene](../wiki/Scene)
- [SceneAction](../wiki/SceneAction)
- [TemperatureLight](../wiki/TemperatureLight)
- [Zone](../wiki/Zone)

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
- [ColorLightStateOptions](../wiki/ColorLightStateOptions)
- [DeviceOptions](../wiki/DeviceOptions)
- [DimmableLightStateOptions](../wiki/DimmableLightStateOptions)
- [GamutOptions](../wiki/GamutOptions)
- [GradientLightStateOptions](../wiki/GradientLightStateOptions)
- [GroupOptions](../wiki/GroupOptions)
- [LightOptions](../wiki/LightOptions)
- [LightStateOptions](../wiki/LightStateOptions)
- [ManagerOptions](../wiki/ManagerOptions)
- [ResourceManagerOptions](../wiki/ResourceManagerOptions)
- [RouteOptions](../wiki/RouteOptions)
- [RouteRateLimitOptions](../wiki/RouteRateLimitOptions)
- [SceneActionOptions](../wiki/SceneActionOptions)
- [SceneApplyOptions](../wiki/SceneApplyOptions)
- [SceneOptions](../wiki/SceneOptions)
- [TemperatureLightStateOptions](../wiki/TemperatureLightStateOptions)
- [TransitionOptions](../wiki/TransitionOptions)

### Type Aliases

- [ApiGroupedLightGet](../wiki/Exports#apigroupedlightget)
- [ApiGroupedLightPut](../wiki/Exports#apigroupedlightput)
- [ApiLightGet](../wiki/Exports#apilightget)
- [ApiLightPut](../wiki/Exports#apilightput)
- [ApiReturnDelete](../wiki/Exports#apireturndelete)
- [ApiReturnPost](../wiki/Exports#apireturnpost)
- [ApiRoomGet](../wiki/Exports#apiroomget)
- [ApiRoomPut](../wiki/Exports#apiroomput)
- [ApiSceneDelete](../wiki/Exports#apiscenedelete)
- [ApiSceneGet](../wiki/Exports#apisceneget)
- [ApiScenePost](../wiki/Exports#apiscenepost)
- [ApiScenePut](../wiki/Exports#apisceneput)
- [ApiZoneGet](../wiki/Exports#apizoneget)
- [ApiZonePut](../wiki/Exports#apizoneput)
- [ColorLightResolvable](../wiki/Exports#colorlightresolvable)
- [DeviceResolvable](../wiki/Exports#deviceresolvable)
- [DimmableLightResolvable](../wiki/Exports#dimmablelightresolvable)
- [GradientLightResolvable](../wiki/Exports#gradientlightresolvable)
- [GroupStateOptions](../wiki/Exports#groupstateoptions)
- [GroupedLightResolvable](../wiki/Exports#groupedlightresolvable)
- [GroupedLightStateOptions](../wiki/Exports#groupedlightstateoptions)
- [LightResolvable](../wiki/Exports#lightresolvable)
- [RoomOptions](../wiki/Exports#roomoptions)
- [RoomResolvable](../wiki/Exports#roomresolvable)
- [RoomStateOptions](../wiki/Exports#roomstateoptions)
- [RouteLike](../wiki/Exports#routelike)
- [SceneActionResolvable](../wiki/Exports#sceneactionresolvable)
- [SceneResolvable](../wiki/Exports#sceneresolvable)
- [TemperatureLightResolvable](../wiki/Exports#temperaturelightresolvable)
- [ZoneOptions](../wiki/Exports#zoneoptions)
- [ZoneResolvable](../wiki/Exports#zoneresolvable)
- [ZoneStateOptions](../wiki/Exports#zonestateoptions)

### Variables

- [BridgeCA](../wiki/Exports#bridgeca)
- [Events](../wiki/Exports#events)
- [Routes](../wiki/Exports#routes)

## Type Aliases

### ApiGroupedLightGet

Ƭ **ApiGroupedLightGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiGroupedLight`](../wiki/ApiGroupedLight)\>

#### Defined in

[src/types/api/grouped_light.ts:13](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/grouped_light.ts#L13)

___

### ApiGroupedLightPut

Ƭ **ApiGroupedLightPut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`GroupedLight`](../wiki/ApiResourceType#groupedlight)\>

#### Defined in

[src/types/api/grouped_light.ts:14](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/grouped_light.ts#L14)

___

### ApiLightGet

Ƭ **ApiLightGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiLight`](../wiki/ApiLight)\>

#### Defined in

[src/types/api/light.ts:65](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/light.ts#L65)

___

### ApiLightPut

Ƭ **ApiLightPut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Light`](../wiki/ApiResourceType#light)\>

#### Defined in

[src/types/api/light.ts:66](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/light.ts#L66)

___

### ApiReturnDelete

Ƭ **ApiReturnDelete**<`T`\>: [`ApiReturnPut`](../wiki/ApiReturnPut)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/types/api/common.ts:47](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/common.ts#L47)

___

### ApiReturnPost

Ƭ **ApiReturnPost**<`T`\>: [`ApiReturnPut`](../wiki/ApiReturnPut)<`T`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ApiResourceType`](../wiki/ApiResourceType) |

#### Defined in

[src/types/api/common.ts:48](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/common.ts#L48)

___

### ApiRoomGet

Ƭ **ApiRoomGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiRoom`](../wiki/ApiRoom)\>

#### Defined in

[src/types/api/room.ts:11](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/room.ts#L11)

___

### ApiRoomPut

Ƭ **ApiRoomPut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Room`](../wiki/ApiResourceType#room)\>

#### Defined in

[src/types/api/room.ts:12](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/room.ts#L12)

___

### ApiSceneDelete

Ƭ **ApiSceneDelete**: [`ApiReturnDelete`](../wiki/Exports#apireturndelete)<[`Scene`](../wiki/ApiResourceType#scene)\>

#### Defined in

[src/types/api/scene.ts:44](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/scene.ts#L44)

___

### ApiSceneGet

Ƭ **ApiSceneGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiScene`](../wiki/ApiScene)\>

#### Defined in

[src/types/api/scene.ts:42](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/scene.ts#L42)

___

### ApiScenePost

Ƭ **ApiScenePost**: [`ApiReturnPost`](../wiki/Exports#apireturnpost)<[`Scene`](../wiki/ApiResourceType#scene)\>

#### Defined in

[src/types/api/scene.ts:45](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/scene.ts#L45)

___

### ApiScenePut

Ƭ **ApiScenePut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Scene`](../wiki/ApiResourceType#scene)\>

#### Defined in

[src/types/api/scene.ts:43](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/scene.ts#L43)

___

### ApiZoneGet

Ƭ **ApiZoneGet**: [`ApiReturnGet`](../wiki/ApiReturnGet)<[`ApiZone`](../wiki/ApiZone)\>

#### Defined in

[src/types/api/zone.ts:11](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/zone.ts#L11)

___

### ApiZonePut

Ƭ **ApiZonePut**: [`ApiReturnPut`](../wiki/ApiReturnPut)<[`Zone`](../wiki/ApiResourceType#zone)\>

#### Defined in

[src/types/api/zone.ts:12](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/types/api/zone.ts#L12)

___

### ColorLightResolvable

Ƭ **ColorLightResolvable**: [`ColorLight`](../wiki/ColorLight) \| `string`

#### Defined in

[src/structures/ColorLight.ts:52](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/ColorLight.ts#L52)

___

### DeviceResolvable

Ƭ **DeviceResolvable**: [`Device`](../wiki/Device) \| `string`

#### Defined in

[src/structures/Device.ts:79](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Device.ts#L79)

___

### DimmableLightResolvable

Ƭ **DimmableLightResolvable**: [`DimmableLight`](../wiki/DimmableLight) \| `string`

#### Defined in

[src/structures/DimmableLight.ts:43](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/DimmableLight.ts#L43)

___

### GradientLightResolvable

Ƭ **GradientLightResolvable**: [`GradientLight`](../wiki/GradientLight) \| `string`

#### Defined in

[src/structures/GradientLight.ts:52](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/GradientLight.ts#L52)

___

### GroupStateOptions

Ƭ **GroupStateOptions**: [`StateOptions`](../wiki/Light#stateoptions)

#### Defined in

[src/structures/Group.ts:166](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Group.ts#L166)

___

### GroupedLightResolvable

Ƭ **GroupedLightResolvable**: [`GroupedLight`](../wiki/GroupedLight) \| ``"string"``

#### Defined in

[src/structures/GroupedLight.ts:104](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/GroupedLight.ts#L104)

___

### GroupedLightStateOptions

Ƭ **GroupedLightStateOptions**: [`StateOptions`](../wiki/Light#stateoptions)

#### Defined in

[src/structures/GroupedLight.ts:106](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/GroupedLight.ts#L106)

___

### LightResolvable

Ƭ **LightResolvable**: [`Light`](../wiki/Light) \| `string`

#### Defined in

[src/structures/Light.ts:267](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Light.ts#L267)

___

### RoomOptions

Ƭ **RoomOptions**: [`Options`](../wiki/Group#options)

#### Defined in

[src/structures/Room.ts:65](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Room.ts#L65)

___

### RoomResolvable

Ƭ **RoomResolvable**: [`Room`](../wiki/Room) \| `string`

#### Defined in

[src/structures/Room.ts:63](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Room.ts#L63)

___

### RoomStateOptions

Ƭ **RoomStateOptions**: [`StateOptions`](../wiki/Group#stateoptions)

#### Defined in

[src/structures/Room.ts:67](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Room.ts#L67)

___

### RouteLike

Ƭ **RouteLike**: \`/${string}\`

#### Defined in

[src/bridge/rest/Route.ts:3](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/bridge/rest/Route.ts#L3)

___

### SceneActionResolvable

Ƭ **SceneActionResolvable**: [`SceneAction`](../wiki/SceneAction) \| `string`

#### Defined in

[src/structures/SceneAction.ts:119](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/SceneAction.ts#L119)

___

### SceneResolvable

Ƭ **SceneResolvable**: [`Scene`](../wiki/Scene) \| `string`

#### Defined in

[src/structures/Scene.ts:110](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Scene.ts#L110)

___

### TemperatureLightResolvable

Ƭ **TemperatureLightResolvable**: [`TemperatureLight`](../wiki/TemperatureLight) \| `string`

#### Defined in

[src/structures/TemperatureLight.ts:44](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/TemperatureLight.ts#L44)

___

### ZoneOptions

Ƭ **ZoneOptions**: [`Options`](../wiki/Group#options)

#### Defined in

[src/structures/Zone.ts:51](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Zone.ts#L51)

___

### ZoneResolvable

Ƭ **ZoneResolvable**: [`Zone`](../wiki/Zone) \| `string`

#### Defined in

[src/structures/Zone.ts:49](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Zone.ts#L49)

___

### ZoneStateOptions

Ƭ **ZoneStateOptions**: [`StateOptions`](../wiki/Group#stateoptions)

#### Defined in

[src/structures/Zone.ts:53](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/structures/Zone.ts#L53)

## Variables

### BridgeCA

• `Const` **BridgeCA**: `string`

#### Defined in

[src/bridge/Bridge.ts:23](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/bridge/Bridge.ts#L23)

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
| `Ratelimit` | ``"ratelimit"`` |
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

[src/util/Events.ts:32](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/util/Events.ts#L32)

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

[src/util/Routes.ts:6](https://github.com/S222em/hue.ts/blob/ce1e6ee/src/util/Routes.ts#L6)
