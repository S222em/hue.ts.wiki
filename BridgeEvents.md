# Interface: BridgeEvents

## Table of contents

### Properties

- [apiRequest](../wiki/BridgeEvents#apirequest-1)
- [apiResponse](../wiki/BridgeEvents#apiresponse-1)
- [debug](../wiki/BridgeEvents#debug-1)
- [deviceAdd](../wiki/BridgeEvents#deviceadd-1)
- [deviceDelete](../wiki/BridgeEvents#devicedelete-1)
- [deviceUpdate](../wiki/BridgeEvents#deviceupdate-1)
- [disconnect](../wiki/BridgeEvents#disconnect-1)
- [error](../wiki/BridgeEvents#error-1)
- [groupedLightAdd](../wiki/BridgeEvents#groupedlightadd-1)
- [groupedLightDelete](../wiki/BridgeEvents#groupedlightdelete-1)
- [groupedLightUpdate](../wiki/BridgeEvents#groupedlightupdate-1)
- [lightAdd](../wiki/BridgeEvents#lightadd-1)
- [lightDelete](../wiki/BridgeEvents#lightdelete-1)
- [lightUpdate](../wiki/BridgeEvents#lightupdate-1)
- [rateLimited](../wiki/BridgeEvents#ratelimited-1)
- [raw](../wiki/BridgeEvents#raw-1)
- [ready](../wiki/BridgeEvents#ready-1)
- [roomAdd](../wiki/BridgeEvents#roomadd-1)
- [roomDelete](../wiki/BridgeEvents#roomdelete-1)
- [roomUpdate](../wiki/BridgeEvents#roomupdate-1)
- [sceneAdd](../wiki/BridgeEvents#sceneadd-1)
- [sceneDelete](../wiki/BridgeEvents#scenedelete-1)
- [sceneUpdate](../wiki/BridgeEvents#sceneupdate-1)
- [zoneAdd](../wiki/BridgeEvents#zoneadd-1)
- [zoneDelete](../wiki/BridgeEvents#zonedelete-1)
- [zoneUpdate](../wiki/BridgeEvents#zoneupdate-1)

## Properties

### apiRequest

• **apiRequest**: [request: Object & Omit<RequestOptions, "origin" \| "path" \| "method"\> & Partial<Pick<RequestOptions, "method"\>\>, route: Route]

#### Defined in

[src/types/events.ts:18](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L18)

___

### apiResponse

• **apiResponse**: [response: ResponseData, route: Route]

#### Defined in

[src/types/events.ts:23](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L23)

___

### debug

• **debug**: [debug: string]

#### Defined in

[src/types/events.ts:15](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L15)

___

### deviceAdd

• **deviceAdd**: [device: Device]

#### Defined in

[src/types/events.ts:32](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L32)

___

### deviceDelete

• **deviceDelete**: [device: Device]

#### Defined in

[src/types/events.ts:34](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L34)

___

### deviceUpdate

• **deviceUpdate**: [oldDevice: Device, newDevice: Device]

#### Defined in

[src/types/events.ts:33](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L33)

___

### disconnect

• **disconnect**: []

#### Defined in

[src/types/events.ts:28](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L28)

___

### error

• **error**: [message: string]

#### Defined in

[src/types/events.ts:29](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L29)

___

### groupedLightAdd

• **groupedLightAdd**: [groupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:42](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L42)

___

### groupedLightDelete

• **groupedLightDelete**: [groupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:44](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L44)

___

### groupedLightUpdate

• **groupedLightUpdate**: [oldGroupedLight: GroupedLight, newGroupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:43](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L43)

___

### lightAdd

• **lightAdd**: [light: Light]

#### Defined in

[src/types/events.ts:37](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L37)

___

### lightDelete

• **lightDelete**: [light: Light]

#### Defined in

[src/types/events.ts:39](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L39)

___

### lightUpdate

• **lightUpdate**: [oldLight: Light, newLight: Light]

#### Defined in

[src/types/events.ts:38](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L38)

___

### rateLimited

• **rateLimited**: [until: Date, route: Route]

#### Defined in

[src/types/events.ts:24](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L24)

___

### raw

• **raw**: [raw: Record<string, any\>[]]

#### Defined in

[src/types/events.ts:27](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L27)

___

### ready

• **ready**: [bridge: Bridge]

#### Defined in

[src/types/events.ts:14](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L14)

___

### roomAdd

• **roomAdd**: [room: Room]

#### Defined in

[src/types/events.ts:47](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L47)

___

### roomDelete

• **roomDelete**: [room: Room]

#### Defined in

[src/types/events.ts:49](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L49)

___

### roomUpdate

• **roomUpdate**: [oldRoom: Room, newRoom: Room]

#### Defined in

[src/types/events.ts:48](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L48)

___

### sceneAdd

• **sceneAdd**: [scene: Scene]

#### Defined in

[src/types/events.ts:57](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L57)

___

### sceneDelete

• **sceneDelete**: [scene: Scene]

#### Defined in

[src/types/events.ts:59](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L59)

___

### sceneUpdate

• **sceneUpdate**: [oldScene: Scene, newScene: Scene]

#### Defined in

[src/types/events.ts:58](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L58)

___

### zoneAdd

• **zoneAdd**: [zone: Zone]

#### Defined in

[src/types/events.ts:52](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L52)

___

### zoneDelete

• **zoneDelete**: [zone: Zone]

#### Defined in

[src/types/events.ts:54](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L54)

___

### zoneUpdate

• **zoneUpdate**: [oldZone: Zone, newZone: Zone]

#### Defined in

[src/types/events.ts:53](https://github.com/S222em/hue.ts/blob/d5a8f26/src/types/events.ts#L53)
