# Interface: BridgeEvents

## Table of contents

### Properties

- [apiRequest](../wiki/BridgeEvents#apirequest)
- [apiResponse](../wiki/BridgeEvents#apiresponse)
- [debug](../wiki/BridgeEvents#debug)
- [deviceAdd](../wiki/BridgeEvents#deviceadd)
- [deviceDelete](../wiki/BridgeEvents#devicedelete)
- [deviceUpdate](../wiki/BridgeEvents#deviceupdate)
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

[src/types/events.ts:18](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L18)

___

### apiResponse

• **apiResponse**: [response: ResponseData, route: Route]

#### Defined in

[src/types/events.ts:23](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L23)

___

### debug

• **debug**: [debug: string]

#### Defined in

[src/types/events.ts:15](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L15)

___

### deviceAdd

• **deviceAdd**: [device: Device]

#### Defined in

[src/types/events.ts:31](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L31)

___

### deviceDelete

• **deviceDelete**: [device: Device]

#### Defined in

[src/types/events.ts:33](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L33)

___

### deviceUpdate

• **deviceUpdate**: [oldDevice: Device, newDevice: Device]

#### Defined in

[src/types/events.ts:32](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L32)

___

### error

• **error**: [message: string]

#### Defined in

[src/types/events.ts:28](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L28)

___

### groupedLightAdd

• **groupedLightAdd**: [groupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:41](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L41)

___

### groupedLightDelete

• **groupedLightDelete**: [groupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:43](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L43)

___

### groupedLightUpdate

• **groupedLightUpdate**: [oldGroupedLight: GroupedLight, newGroupedLight: GroupedLight]

#### Defined in

[src/types/events.ts:42](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L42)

___

### lightAdd

• **lightAdd**: [light: Light]

#### Defined in

[src/types/events.ts:36](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L36)

___

### lightDelete

• **lightDelete**: [light: Light]

#### Defined in

[src/types/events.ts:38](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L38)

___

### lightUpdate

• **lightUpdate**: [oldLight: Light, newLight: Light]

#### Defined in

[src/types/events.ts:37](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L37)

___

### ratelimit

• **ratelimit**: [until: Date, route: Route]

#### Defined in

[src/types/events.ts:24](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L24)

___

### raw

• **raw**: [raw: Record<string, any\>[]]

#### Defined in

[src/types/events.ts:27](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L27)

___

### ready

• **ready**: [bridge: Bridge]

#### Defined in

[src/types/events.ts:14](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L14)

___

### roomAdd

• **roomAdd**: [room: Room]

#### Defined in

[src/types/events.ts:46](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L46)

___

### roomDelete

• **roomDelete**: [room: Room]

#### Defined in

[src/types/events.ts:48](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L48)

___

### roomUpdate

• **roomUpdate**: [oldRoom: Room, newRoom: Room]

#### Defined in

[src/types/events.ts:47](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L47)

___

### sceneAdd

• **sceneAdd**: [scene: Scene]

#### Defined in

[src/types/events.ts:56](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L56)

___

### sceneDelete

• **sceneDelete**: [scene: Scene]

#### Defined in

[src/types/events.ts:58](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L58)

___

### sceneUpdate

• **sceneUpdate**: [oldScene: Scene, newScene: Scene]

#### Defined in

[src/types/events.ts:57](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L57)

___

### zoneAdd

• **zoneAdd**: [zone: Zone]

#### Defined in

[src/types/events.ts:51](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L51)

___

### zoneDelete

• **zoneDelete**: [zone: Zone]

#### Defined in

[src/types/events.ts:53](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L53)

___

### zoneUpdate

• **zoneUpdate**: [oldZone: Zone, newZone: Zone]

#### Defined in

[src/types/events.ts:52](https://github.com/S222em/hue.ts/blob/0bd39f8/src/types/events.ts#L52)
