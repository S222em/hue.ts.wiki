# Interface: BridgeEvents

## Table of contents

### Properties

- [add](../wiki/BridgeEvents#add)
- [debug](../wiki/BridgeEvents#debug)
- [delete](../wiki/BridgeEvents#delete)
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
- [raw](../wiki/BridgeEvents#raw)
- [ready](../wiki/BridgeEvents#ready)
- [request](../wiki/BridgeEvents#request)
- [response](../wiki/BridgeEvents#response)
- [roomAdd](../wiki/BridgeEvents#roomadd)
- [roomDelete](../wiki/BridgeEvents#roomdelete)
- [roomUpdate](../wiki/BridgeEvents#roomupdate)
- [sceneAdd](../wiki/BridgeEvents#sceneadd)
- [sceneDelete](../wiki/BridgeEvents#scenedelete)
- [sceneUpdate](../wiki/BridgeEvents#sceneupdate)
- [update](../wiki/BridgeEvents#update)
- [zoneAdd](../wiki/BridgeEvents#zoneadd)
- [zoneDelete](../wiki/BridgeEvents#zonedelete)
- [zoneUpdate](../wiki/BridgeEvents#zoneupdate)

## Properties

### add

• **add**: [resource: any]

#### Defined in

[src/bridge/BridgeEvents.ts:48](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L48)

___

### debug

• **debug**: [debug: string]

#### Defined in

[src/bridge/BridgeEvents.ts:45](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L45)

___

### delete

• **delete**: [`any`]

#### Defined in

[src/bridge/BridgeEvents.ts:50](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L50)

___

### deviceAdd

• **deviceAdd**: [device: Device]

#### Defined in

[src/bridge/BridgeEvents.ts:51](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L51)

___

### deviceDelete

• **deviceDelete**: [device: Device]

#### Defined in

[src/bridge/BridgeEvents.ts:53](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L53)

___

### deviceUpdate

• **deviceUpdate**: [newDevice: Device, oldDevice: Device]

#### Defined in

[src/bridge/BridgeEvents.ts:52](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L52)

___

### error

• **error**: [error: Error]

#### Defined in

[src/bridge/BridgeEvents.ts:43](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L43)

___

### groupedLightAdd

• **groupedLightAdd**: [groupedLight: GroupedLight]

#### Defined in

[src/bridge/BridgeEvents.ts:54](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L54)

___

### groupedLightDelete

• **groupedLightDelete**: [groupedLight: GroupedLight]

#### Defined in

[src/bridge/BridgeEvents.ts:56](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L56)

___

### groupedLightUpdate

• **groupedLightUpdate**: [newGroupedLight: GroupedLight, oldGroupedLight: GroupedLight]

#### Defined in

[src/bridge/BridgeEvents.ts:55](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L55)

___

### lightAdd

• **lightAdd**: [light: Light]

#### Defined in

[src/bridge/BridgeEvents.ts:57](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L57)

___

### lightDelete

• **lightDelete**: [light: Light]

#### Defined in

[src/bridge/BridgeEvents.ts:59](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L59)

___

### lightUpdate

• **lightUpdate**: [newLight: Light, oldLight: Light]

#### Defined in

[src/bridge/BridgeEvents.ts:58](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L58)

___

### raw

• **raw**: [data: Record<string, any\>]

#### Defined in

[src/bridge/BridgeEvents.ts:44](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L44)

___

### ready

• **ready**: [bridge: Bridge]

#### Defined in

[src/bridge/BridgeEvents.ts:42](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L42)

___

### request

• **request**: [request: Request]

#### Defined in

[src/bridge/BridgeEvents.ts:46](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L46)

___

### response

• **response**: [response: Response]

#### Defined in

[src/bridge/BridgeEvents.ts:47](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L47)

___

### roomAdd

• **roomAdd**: [room: Room]

#### Defined in

[src/bridge/BridgeEvents.ts:60](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L60)

___

### roomDelete

• **roomDelete**: [room: Room]

#### Defined in

[src/bridge/BridgeEvents.ts:62](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L62)

___

### roomUpdate

• **roomUpdate**: [newRoom: Room, oldRoom: Room]

#### Defined in

[src/bridge/BridgeEvents.ts:61](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L61)

___

### sceneAdd

• **sceneAdd**: [scene: Scene]

#### Defined in

[src/bridge/BridgeEvents.ts:63](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L63)

___

### sceneDelete

• **sceneDelete**: [scene: Scene]

#### Defined in

[src/bridge/BridgeEvents.ts:65](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L65)

___

### sceneUpdate

• **sceneUpdate**: [newScene: Scene, oldScene: Scene]

#### Defined in

[src/bridge/BridgeEvents.ts:64](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L64)

___

### update

• **update**: [newResource: any, oldResource: any]

#### Defined in

[src/bridge/BridgeEvents.ts:49](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L49)

___

### zoneAdd

• **zoneAdd**: [zone: Zone]

#### Defined in

[src/bridge/BridgeEvents.ts:66](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L66)

___

### zoneDelete

• **zoneDelete**: [zone: Zone]

#### Defined in

[src/bridge/BridgeEvents.ts:68](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L68)

___

### zoneUpdate

• **zoneUpdate**: [newZone: Room, oldZone: Zone]

#### Defined in

[src/bridge/BridgeEvents.ts:67](https://github.com/S222em/hue.ts/blob/f481e87/src/bridge/BridgeEvents.ts#L67)
