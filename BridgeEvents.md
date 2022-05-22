# Interface: BridgeEvents

## Table of contents

### Properties

- [apiRequest](../wiki/BridgeEvents#apirequest)
- [apiResponse](../wiki/BridgeEvents#apiresponse)
- [debug](../wiki/BridgeEvents#debug)
- [deviceAdd](../wiki/BridgeEvents#deviceadd)
- [deviceDelete](../wiki/BridgeEvents#devicedelete)
- [deviceUpdate](../wiki/BridgeEvents#deviceupdate)
- [disconnect](../wiki/BridgeEvents#disconnect)
- [error](../wiki/BridgeEvents#error)
- [groupedLightAdd](../wiki/BridgeEvents#groupedlightadd)
- [groupedLightDelete](../wiki/BridgeEvents#groupedlightdelete)
- [groupedLightUpdate](../wiki/BridgeEvents#groupedlightupdate)
- [lightAdd](../wiki/BridgeEvents#lightadd)
- [lightDelete](../wiki/BridgeEvents#lightdelete)
- [lightUpdate](../wiki/BridgeEvents#lightupdate)
- [ratelimit](../wiki/BridgeEvents#ratelimit)
- [raw](../wiki/BridgeEvents#raw)
- [ready](../wiki/BridgeEvents#ready)
- [roomAdd](../wiki/BridgeEvents#roomadd)
- [roomDelete](../wiki/BridgeEvents#roomdelete)
- [roomUpdate](../wiki/BridgeEvents#roomupdate)
- [sceneAdd](../wiki/BridgeEvents#sceneadd)
- [sceneDelete](../wiki/BridgeEvents#scenedelete)
- [sceneUpdate](../wiki/BridgeEvents#sceneupdate)
- [zoneAdd](../wiki/BridgeEvents#zoneadd)
- [zoneDelete](../wiki/BridgeEvents#zonedelete)
- [zoneUpdate](../wiki/BridgeEvents#zoneupdate)

## Properties

### apiRequest

• **apiRequest**: [request: Object & Omit<RequestOptions, "origin" \| "path" \| "method"\> & Partial<Pick<RequestOptions, "method"\>\>, route: Route]

#### Defined in

[src/types/events.ts:18](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L18)

___

### apiResponse

• **apiResponse**: [response: ResponseData, route: Route]

#### Defined in

[src/types/events.ts:23](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L23)

___

### debug

• **debug**: [debug: string]

#### Defined in

[src/types/events.ts:15](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L15)

___

### deviceAdd

• **deviceAdd**: [device: Device]

#### Defined in

[src/types/events.ts:32](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L32)

___

### deviceDelete

• **deviceDelete**: [device: Device]

#### Defined in

[src/types/events.ts:34](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L34)

___

### deviceUpdate

• **deviceUpdate**: [oldDevice: Device, newDevice: Device]

#### Defined in

[src/types/events.ts:33](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L33)

___

### disconnect

• **disconnect**: []

#### Defined in

[src/types/events.ts:28](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L28)

___

### error

• **error**: [message: string]

#### Defined in

[src/types/events.ts:29](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L29)

___

### groupedLightAdd

• **groupedLightAdd**: [groupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:42](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L42)

___

### groupedLightDelete

• **groupedLightDelete**: [groupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:44](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L44)

___

### groupedLightUpdate

• **groupedLightUpdate**: [oldGroupedLight: GroupedLight, newGroupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:43](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L43)

___

### lightAdd

• **lightAdd**: [light: Light]

#### Defined in

[src/types/events.ts:37](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L37)

___

### lightDelete

• **lightDelete**: [light: Light]

#### Defined in

[src/types/events.ts:39](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L39)

___

### lightUpdate

• **lightUpdate**: [oldLight: Light, newLight: Light]

#### Defined in

[src/types/events.ts:38](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L38)

___

### ratelimit

• **ratelimit**: [until: Date, route: Route]

#### Defined in

[src/types/events.ts:24](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L24)

___

### raw

• **raw**: [raw: Record<string, any\>[]]

#### Defined in

[src/types/events.ts:27](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L27)

___

### ready

• **ready**: [bridge: Bridge]

#### Defined in

[src/types/events.ts:14](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L14)

___

### roomAdd

• **roomAdd**: [room: Room]

#### Defined in

[src/types/events.ts:47](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L47)

___

### roomDelete

• **roomDelete**: [room: Room]

#### Defined in

[src/types/events.ts:49](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L49)

___

### roomUpdate

• **roomUpdate**: [oldRoom: Room, newRoom: Room]

#### Defined in

[src/types/events.ts:48](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L48)

___

### sceneAdd

• **sceneAdd**: [scene: Scene]

#### Defined in

[src/types/events.ts:57](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L57)

___

### sceneDelete

• **sceneDelete**: [scene: Scene]

#### Defined in

[src/types/events.ts:59](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L59)

___

### sceneUpdate

• **sceneUpdate**: [oldScene: Scene, newScene: Scene]

#### Defined in

[src/types/events.ts:58](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L58)

___

### zoneAdd

• **zoneAdd**: [zone: Zone]

#### Defined in

[src/types/events.ts:52](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L52)

___

### zoneDelete

• **zoneDelete**: [zone: Zone]

#### Defined in

[src/types/events.ts:54](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L54)

___

### zoneUpdate

• **zoneUpdate**: [oldZone: Zone, newZone: Zone]

#### Defined in

[src/types/events.ts:53](https://github.com/S222em/hue.ts/blob/0d2af14/src/types/events.ts#L53)
