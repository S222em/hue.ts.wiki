# Interface: HueEvents

## Table of contents

### Properties

- [add](../wiki/HueEvents#add)
- [bridgeAdd](../wiki/HueEvents#bridgeadd)
- [bridgeDelete](../wiki/HueEvents#bridgedelete)
- [bridgeUpdate](../wiki/HueEvents#bridgeupdate)
- [debug](../wiki/HueEvents#debug)
- [delete](../wiki/HueEvents#delete)
- [deviceAdd](../wiki/HueEvents#deviceadd)
- [deviceDelete](../wiki/HueEvents#devicedelete)
- [devicePowerAdd](../wiki/HueEvents#devicepoweradd)
- [devicePowerDelete](../wiki/HueEvents#devicepowerdelete)
- [devicePowerUpdate](../wiki/HueEvents#devicepowerupdate)
- [deviceUpdate](../wiki/HueEvents#deviceupdate)
- [error](../wiki/HueEvents#error)
- [groupedLightAdd](../wiki/HueEvents#groupedlightadd)
- [groupedLightDelete](../wiki/HueEvents#groupedlightdelete)
- [groupedLightUpdate](../wiki/HueEvents#groupedlightupdate)
- [lightAdd](../wiki/HueEvents#lightadd)
- [lightDelete](../wiki/HueEvents#lightdelete)
- [lightUpdate](../wiki/HueEvents#lightupdate)
- [motionAdd](../wiki/HueEvents#motionadd)
- [motionDelete](../wiki/HueEvents#motiondelete)
- [motionUpdate](../wiki/HueEvents#motionupdate)
- [raw](../wiki/HueEvents#raw)
- [ready](../wiki/HueEvents#ready)
- [request](../wiki/HueEvents#request)
- [response](../wiki/HueEvents#response)
- [roomAdd](../wiki/HueEvents#roomadd)
- [roomDelete](../wiki/HueEvents#roomdelete)
- [roomUpdate](../wiki/HueEvents#roomupdate)
- [sceneAdd](../wiki/HueEvents#sceneadd)
- [sceneDelete](../wiki/HueEvents#scenedelete)
- [sceneUpdate](../wiki/HueEvents#sceneupdate)
- [update](../wiki/HueEvents#update)
- [zigbeeConnectivityAdd](../wiki/HueEvents#zigbeeconnectivityadd)
- [zigbeeConnectivityDelete](../wiki/HueEvents#zigbeeconnectivitydelete)
- [zigbeeConnectivityUpdate](../wiki/HueEvents#zigbeeconnectivityupdate)
- [zigbeeDeviceDiscoveryAdd](../wiki/HueEvents#zigbeedevicediscoveryadd)
- [zigbeeDeviceDiscoveryDelete](../wiki/HueEvents#zigbeedevicediscoverydelete)
- [zigbeeDeviceDiscoveryUpdate](../wiki/HueEvents#zigbeedevicediscoveryupdate)
- [zoneAdd](../wiki/HueEvents#zoneadd)
- [zoneDelete](../wiki/HueEvents#zonedelete)
- [zoneUpdate](../wiki/HueEvents#zoneupdate)

## Properties

### add

• **add**: [resource: any]

#### Defined in

[src/hue/HueEvents.ts:68](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L68)

___

### bridgeAdd

• **bridgeAdd**: [bridge: Bridge]

#### Defined in

[src/hue/HueEvents.ts:107](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L107)

___

### bridgeDelete

• **bridgeDelete**: [bridge: Bridge]

#### Defined in

[src/hue/HueEvents.ts:109](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L109)

___

### bridgeUpdate

• **bridgeUpdate**: [newBridge: Bridge, oldBridge: Bridge]

#### Defined in

[src/hue/HueEvents.ts:108](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L108)

___

### debug

• **debug**: [debug: string]

#### Defined in

[src/hue/HueEvents.ts:65](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L65)

___

### delete

• **delete**: [`any`]

#### Defined in

[src/hue/HueEvents.ts:70](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L70)

___

### deviceAdd

• **deviceAdd**: [device: Device]

#### Defined in

[src/hue/HueEvents.ts:71](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L71)

___

### deviceDelete

• **deviceDelete**: [device: Device]

#### Defined in

[src/hue/HueEvents.ts:73](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L73)

___

### devicePowerAdd

• **devicePowerAdd**: [devicePower: DevicePower]

#### Defined in

[src/hue/HueEvents.ts:89](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L89)

___

### devicePowerDelete

• **devicePowerDelete**: [devicePower: DevicePower]

#### Defined in

[src/hue/HueEvents.ts:91](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L91)

___

### devicePowerUpdate

• **devicePowerUpdate**: [newDevicePower: DevicePower, oldDevicePower: DevicePower]

#### Defined in

[src/hue/HueEvents.ts:90](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L90)

___

### deviceUpdate

• **deviceUpdate**: [newDevice: Device, oldDevice: Device]

#### Defined in

[src/hue/HueEvents.ts:72](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L72)

___

### error

• **error**: [error: Error]

#### Defined in

[src/hue/HueEvents.ts:63](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L63)

___

### groupedLightAdd

• **groupedLightAdd**: [groupedLight: GroupedLight]

#### Defined in

[src/hue/HueEvents.ts:74](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L74)

___

### groupedLightDelete

• **groupedLightDelete**: [groupedLight: GroupedLight]

#### Defined in

[src/hue/HueEvents.ts:76](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L76)

___

### groupedLightUpdate

• **groupedLightUpdate**: [newGroupedLight: GroupedLight, oldGroupedLight: GroupedLight]

#### Defined in

[src/hue/HueEvents.ts:75](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L75)

___

### lightAdd

• **lightAdd**: [light: Light]

#### Defined in

[src/hue/HueEvents.ts:77](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L77)

___

### lightDelete

• **lightDelete**: [light: Light]

#### Defined in

[src/hue/HueEvents.ts:79](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L79)

___

### lightUpdate

• **lightUpdate**: [newLight: Light, oldLight: Light]

#### Defined in

[src/hue/HueEvents.ts:78](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L78)

___

### motionAdd

• **motionAdd**: [motion: Motion]

#### Defined in

[src/hue/HueEvents.ts:92](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L92)

___

### motionDelete

• **motionDelete**: [motion: Motion]

#### Defined in

[src/hue/HueEvents.ts:94](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L94)

___

### motionUpdate

• **motionUpdate**: [newMotion: Motion, oldMotion: Motion]

#### Defined in

[src/hue/HueEvents.ts:93](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L93)

___

### raw

• **raw**: [data: Record<string, any\>]

#### Defined in

[src/hue/HueEvents.ts:64](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L64)

___

### ready

• **ready**: [bridge: Hue]

#### Defined in

[src/hue/HueEvents.ts:62](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L62)

___

### request

• **request**: [request: Request]

#### Defined in

[src/hue/HueEvents.ts:66](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L66)

___

### response

• **response**: [response: Response]

#### Defined in

[src/hue/HueEvents.ts:67](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L67)

___

### roomAdd

• **roomAdd**: [room: Room]

#### Defined in

[src/hue/HueEvents.ts:80](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L80)

___

### roomDelete

• **roomDelete**: [room: Room]

#### Defined in

[src/hue/HueEvents.ts:82](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L82)

___

### roomUpdate

• **roomUpdate**: [newRoom: Room, oldRoom: Room]

#### Defined in

[src/hue/HueEvents.ts:81](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L81)

___

### sceneAdd

• **sceneAdd**: [scene: Scene]

#### Defined in

[src/hue/HueEvents.ts:83](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L83)

___

### sceneDelete

• **sceneDelete**: [scene: Scene]

#### Defined in

[src/hue/HueEvents.ts:85](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L85)

___

### sceneUpdate

• **sceneUpdate**: [newScene: Scene, oldScene: Scene]

#### Defined in

[src/hue/HueEvents.ts:84](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L84)

___

### update

• **update**: [newResource: any, oldResource: any]

#### Defined in

[src/hue/HueEvents.ts:69](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L69)

___

### zigbeeConnectivityAdd

• **zigbeeConnectivityAdd**: [zigbeeConnectivity: ZigbeeConnectivity]

#### Defined in

[src/hue/HueEvents.ts:95](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L95)

___

### zigbeeConnectivityDelete

• **zigbeeConnectivityDelete**: [zigbeeConnectivity: ZigbeeConnectivity]

#### Defined in

[src/hue/HueEvents.ts:100](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L100)

___

### zigbeeConnectivityUpdate

• **zigbeeConnectivityUpdate**: [newZigbeeConnectivity: ZigbeeConnectivity, oldZigbeeConnectivity: ZigbeeConnectivity]

#### Defined in

[src/hue/HueEvents.ts:96](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L96)

___

### zigbeeDeviceDiscoveryAdd

• **zigbeeDeviceDiscoveryAdd**: [zigbeeDeviceDiscovery: ZigbeeDeviceDiscovery]

#### Defined in

[src/hue/HueEvents.ts:101](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L101)

___

### zigbeeDeviceDiscoveryDelete

• **zigbeeDeviceDiscoveryDelete**: [zigbeeDeviceDiscovery: ZigbeeDeviceDiscovery]

#### Defined in

[src/hue/HueEvents.ts:106](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L106)

___

### zigbeeDeviceDiscoveryUpdate

• **zigbeeDeviceDiscoveryUpdate**: [newZigbeeDeviceDiscovery: ZigbeeDeviceDiscovery, oldZigbeeDeviceDiscovery: ZigbeeDeviceDiscovery]

#### Defined in

[src/hue/HueEvents.ts:102](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L102)

___

### zoneAdd

• **zoneAdd**: [zone: Zone]

#### Defined in

[src/hue/HueEvents.ts:86](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L86)

___

### zoneDelete

• **zoneDelete**: [zone: Zone]

#### Defined in

[src/hue/HueEvents.ts:88](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L88)

___

### zoneUpdate

• **zoneUpdate**: [newZone: Zone, oldZone: Zone]

#### Defined in

[src/hue/HueEvents.ts:87](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/HueEvents.ts#L87)
