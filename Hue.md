# Class: Hue

## Hierarchy

- `EventEmitter`

  ↳ **`Hue`**

## Table of contents

### Constructors

- [constructor](../wiki/Hue#constructor)

### Properties

- [\_rest](../wiki/Hue#_rest)
- [\_sse](../wiki/Hue#_sse)
- [bridges](../wiki/Hue#bridges)
- [devicePowers](../wiki/Hue#devicepowers)
- [devices](../wiki/Hue#devices)
- [groupedLights](../wiki/Hue#groupedlights)
- [lights](../wiki/Hue#lights)
- [motions](../wiki/Hue#motions)
- [off](../wiki/Hue#off)
- [on](../wiki/Hue#on)
- [once](../wiki/Hue#once)
- [options](../wiki/Hue#options)
- [removeAllListeners](../wiki/Hue#removealllisteners)
- [rooms](../wiki/Hue#rooms)
- [scenes](../wiki/Hue#scenes)
- [zigbeeConnectivities](../wiki/Hue#zigbeeconnectivities)
- [zigbeeDeviceDiscoveries](../wiki/Hue#zigbeedevicediscoveries)
- [zones](../wiki/Hue#zones)
- [captureRejectionSymbol](../wiki/Hue#capturerejectionsymbol)
- [captureRejections](../wiki/Hue#capturerejections)
- [defaultMaxListeners](../wiki/Hue#defaultmaxlisteners)
- [errorMonitor](../wiki/Hue#errormonitor)

### Accessors

- [\_url](../wiki/Hue#_url)

### Methods

- [\_create](../wiki/Hue#_create)
- [addListener](../wiki/Hue#addlistener)
- [connect](../wiki/Hue#connect)
- [emit](../wiki/Hue#emit)
- [eventNames](../wiki/Hue#eventnames)
- [getMaxListeners](../wiki/Hue#getmaxlisteners)
- [listenerCount](../wiki/Hue#listenercount)
- [listeners](../wiki/Hue#listeners)
- [prependListener](../wiki/Hue#prependlistener)
- [prependOnceListener](../wiki/Hue#prependoncelistener)
- [rawListeners](../wiki/Hue#rawlisteners)
- [removeListener](../wiki/Hue#removelistener)
- [setMaxListeners](../wiki/Hue#setmaxlisteners)
- [getEventListeners](../wiki/Hue#geteventlisteners)
- [listenerCount](../wiki/Hue#listenercount-1)
- [on](../wiki/Hue#on-1)
- [once](../wiki/Hue#once-1)
- [setMaxListeners](../wiki/Hue#setmaxlisteners-1)

## Constructors

### constructor

• **new Hue**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`HueOptions`](../wiki/HueOptions) |

#### Defined in

[src/hue/Hue.ts:74](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L74)

## Properties

### \_rest

• `Readonly` **\_rest**: [`Rest`](../wiki/Rest)

#### Defined in

[src/hue/Hue.ts:71](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L71)

___

### \_sse

• `Readonly` **\_sse**: [`Sse`](../wiki/Sse)

#### Defined in

[src/hue/Hue.ts:72](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L72)

___

### bridges

• `Readonly` **bridges**: `BridgeManager`

#### Defined in

[src/hue/Hue.ts:70](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L70)

___

### devicePowers

• `Readonly` **devicePowers**: [`DevicePowerManager`](../wiki/DevicePowerManager)

#### Defined in

[src/hue/Hue.ts:65](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L65)

___

### devices

• `Readonly` **devices**: [`DeviceManager`](../wiki/DeviceManager)

#### Defined in

[src/hue/Hue.ts:61](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L61)

___

### groupedLights

• `Readonly` **groupedLights**: [`GroupedLightManager`](../wiki/GroupedLightManager)

#### Defined in

[src/hue/Hue.ts:64](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L64)

___

### lights

• `Readonly` **lights**: [`LightManager`](../wiki/LightManager)

#### Defined in

[src/hue/Hue.ts:60](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L60)

___

### motions

• `Readonly` **motions**: [`MotionManager`](../wiki/MotionManager)

#### Defined in

[src/hue/Hue.ts:67](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L67)

___

### off

• **off**: <T\>(`event`: `T`, `listener`: (...`args`: [`HueEvents`](../wiki/HueEvents)[`T`]) => `any`) => [`Hue`](../wiki/Hue)

#### Type declaration

▸ <`T`\>(`event`, `listener`): [`Hue`](../wiki/Hue)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`HueEvents`](../wiki/HueEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `listener` | (...`args`: [`HueEvents`](../wiki/HueEvents)[`T`]) => `any` |

##### Returns

[`Hue`](../wiki/Hue)

#### Defined in

[src/hue/Hue.ts:54](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L54)

___

### on

• **on**: <T\>(`event`: `T`, `listener`: (...`args`: [`HueEvents`](../wiki/HueEvents)[`T`]) => `any`) => [`Hue`](../wiki/Hue)

#### Type declaration

▸ <`T`\>(`event`, `listener`): [`Hue`](../wiki/Hue)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`HueEvents`](../wiki/HueEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `listener` | (...`args`: [`HueEvents`](../wiki/HueEvents)[`T`]) => `any` |

##### Returns

[`Hue`](../wiki/Hue)

#### Defined in

[src/hue/Hue.ts:52](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L52)

___

### once

• **once**: <T\>(`event`: `T`, `listener`: (...`args`: [`HueEvents`](../wiki/HueEvents)[`T`]) => `any`) => [`Hue`](../wiki/Hue)

#### Type declaration

▸ <`T`\>(`event`, `listener`): [`Hue`](../wiki/Hue)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`HueEvents`](../wiki/HueEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `listener` | (...`args`: [`HueEvents`](../wiki/HueEvents)[`T`]) => `any` |

##### Returns

[`Hue`](../wiki/Hue)

#### Defined in

[src/hue/Hue.ts:53](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L53)

___

### options

• `Readonly` **options**: [`HueOptions`](../wiki/HueOptions)

#### Defined in

[src/hue/Hue.ts:59](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L59)

___

### removeAllListeners

• **removeAllListeners**: <T\>(`event?`: `T`) => [`Hue`](../wiki/Hue)

#### Type declaration

▸ <`T`\>(`event?`): [`Hue`](../wiki/Hue)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`HueEvents`](../wiki/HueEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `T` |

##### Returns

[`Hue`](../wiki/Hue)

#### Defined in

[src/hue/Hue.ts:55](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L55)

___

### rooms

• `Readonly` **rooms**: [`RoomManager`](../wiki/RoomManager)

#### Defined in

[src/hue/Hue.ts:62](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L62)

___

### scenes

• `Readonly` **scenes**: [`SceneManager`](../wiki/SceneManager)

#### Defined in

[src/hue/Hue.ts:66](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L66)

___

### zigbeeConnectivities

• `Readonly` **zigbeeConnectivities**: `ZigbeeConnectivityManager`

#### Defined in

[src/hue/Hue.ts:68](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L68)

___

### zigbeeDeviceDiscoveries

• `Readonly` **zigbeeDeviceDiscoveries**: `ZigbeeDeviceDiscoveryManager`

#### Defined in

[src/hue/Hue.ts:69](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L69)

___

### zones

• `Readonly` **zones**: [`ZoneManager`](../wiki/ZoneManager)

#### Defined in

[src/hue/Hue.ts:63](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L63)

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/Hue#capturerejectionsymbol)

Value: `Symbol.for('nodejs.rejection')`

See how to write a custom `rejection handler`.

**`Since`**

v13.4.0, v12.16.0

#### Defined in

node_modules/@types/node/events.d.ts:326

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Value: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Boolean_type)

Change the default `captureRejections` option on all new `EventEmitter` objects.

**`Since`**

v13.4.0, v12.16.0

#### Defined in

node_modules/@types/node/events.d.ts:333

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

By default, a maximum of `10` listeners can be registered for any single
event. This limit can be changed for individual `EventEmitter` instances
using the `emitter.setMaxListeners(n)` method. To change the default
for _all_`EventEmitter` instances, the `events.defaultMaxListeners`property can be used. If this value is not a positive number, a `RangeError`is thrown.

Take caution when setting the `events.defaultMaxListeners` because the
change affects _all_`EventEmitter` instances, including those created before
the change is made. However, calling `emitter.setMaxListeners(n)` still has
precedence over `events.defaultMaxListeners`.

This is not a hard limit. The `EventEmitter` instance will allow
more listeners to be added but will output a trace warning to stderr indicating
that a "possible EventEmitter memory leak" has been detected. For any single`EventEmitter`, the `emitter.getMaxListeners()` and `emitter.setMaxListeners()`methods can be used to
temporarily avoid this warning:

```js
import { EventEmitter } from 'node:events';
const emitter = new EventEmitter();
emitter.setMaxListeners(emitter.getMaxListeners() + 1);
emitter.once('event', () => {
  // do stuff
  emitter.setMaxListeners(Math.max(emitter.getMaxListeners() - 1, 0));
});
```

The `--trace-warnings` command-line flag can be used to display the
stack trace for such warnings.

The emitted warning can be inspected with `process.on('warning')` and will
have the additional `emitter`, `type`, and `count` properties, referring to
the event emitter instance, the event's name and the number of attached
listeners, respectively.
Its `name` property is set to `'MaxListenersExceededWarning'`.

**`Since`**

v0.11.2

#### Defined in

node_modules/@types/node/events.d.ts:370

___

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/Hue#errormonitor)

This symbol shall be used to install a listener for only monitoring `'error'`events. Listeners installed using this symbol are called before the regular`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an`'error'` event is emitted. Therefore, the process will still crash if no
regular `'error'` listener is installed.

**`Since`**

v13.6.0, v12.17.0

#### Defined in

node_modules/@types/node/events.d.ts:319

## Accessors

### \_url

• `get` **_url**(): `string`

#### Returns

`string`

#### Defined in

[src/hue/Hue.ts:79](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L79)

## Methods

### \_create

▸ **_create**(`data`): `undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |

#### Returns

`undefined` \| [`NarrowResource`](../wiki/Exports#narrowresource)

#### Defined in

[src/hue/Hue.ts:96](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L96)

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`Hue`](../wiki/Hue)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Hue`](../wiki/Hue)

#### Defined in

node_modules/@types/node/events.d.ts:390

___

### connect

▸ **connect**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/hue/Hue.ts:84](https://github.com/S222em/hue.ts/blob/7597b9c/src/hue/Hue.ts#L84)

___

### emit

▸ **emit**(`eventName`, `...args`): `boolean`

Synchronously calls each of the listeners registered for the event named`eventName`, in the order they were registered, passing the supplied arguments
to each.

Returns `true` if the event had listeners, `false` otherwise.

```js
import { EventEmitter } from 'node:events';
const myEmitter = new EventEmitter();

// First listener
myEmitter.on('event', function firstListener() {
  console.log('Helloooo! first listener');
});
// Second listener
myEmitter.on('event', function secondListener(arg1, arg2) {
  console.log(`event with parameters ${arg1}, ${arg2} in second listener`);
});
// Third listener
myEmitter.on('event', function thirdListener(...args) {
  const parameters = args.join(', ');
  console.log(`event with parameters ${parameters} in third listener`);
});

console.log(myEmitter.listeners('event'));

myEmitter.emit('event', 1, 2, 3, 4, 5);

// Prints:
// [
//   [Function: firstListener],
//   [Function: secondListener],
//   [Function: thirdListener]
// ]
// Helloooo! first listener
// event with parameters 1, 2 in second listener
// event with parameters 1, 2, 3, 4, 5 in third listener
```

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `...args` | `any`[] |

#### Returns

`boolean`

#### Defined in

node_modules/@types/node/events.d.ts:652

___

### eventNames

▸ **eventNames**(): (`string` \| `symbol`)[]

Returns an array listing the events for which the emitter has registered
listeners. The values in the array are strings or `Symbol`s.

```js
import { EventEmitter } from 'node:events';

const myEE = new EventEmitter();
myEE.on('foo', () => {});
myEE.on('bar', () => {});

const sym = Symbol('symbol');
myEE.on(sym, () => {});

console.log(myEE.eventNames());
// Prints: [ 'foo', 'bar', Symbol(symbol) ]
```

**`Since`**

v6.0.0

#### Returns

(`string` \| `symbol`)[]

#### Defined in

node_modules/@types/node/events.d.ts:715

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/Hue#defaultmaxlisteners).

**`Since`**

v1.0.0

#### Returns

`number`

#### Defined in

node_modules/@types/node/events.d.ts:567

___

### listenerCount

▸ **listenerCount**(`eventName`, `listener?`): `number`

Returns the number of listeners listening for the event named `eventName`.
If `listener` is provided, it will return how many times the listener is found
in the list of the listeners of the event.

**`Since`**

v3.2.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event being listened for |
| `listener?` | `Function` | The event handler function |

#### Returns

`number`

#### Defined in

node_modules/@types/node/events.d.ts:661

___

### listeners

▸ **listeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
console.log(util.inspect(server.listeners('connection')));
// Prints: [ [Function] ]
```

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Defined in

node_modules/@types/node/events.d.ts:580

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`Hue`](../wiki/Hue)

Adds the `listener` function to the _beginning_ of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName`and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.prependListener('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Hue`](../wiki/Hue)

#### Defined in

node_modules/@types/node/events.d.ts:679

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`Hue`](../wiki/Hue)

Adds a **one-time**`listener` function for the event named `eventName` to the _beginning_ of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Hue`](../wiki/Hue)

#### Defined in

node_modules/@types/node/events.d.ts:695

___

### rawListeners

▸ **rawListeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`,
including any wrappers (such as those created by `.once()`).

```js
import { EventEmitter } from 'node:events';
const emitter = new EventEmitter();
emitter.once('log', () => console.log('log once'));

// Returns a new Array with a function `onceWrapper` which has a property
// `listener` which contains the original listener bound above
const listeners = emitter.rawListeners('log');
const logFnWrapper = listeners[0];

// Logs "log once" to the console and does not unbind the `once` event
logFnWrapper.listener();

// Logs "log once" to the console and removes the listener
logFnWrapper();

emitter.on('log', () => console.log('log persistently'));
// Will return a new Array with a single function bound by `.on()` above
const newListeners = emitter.rawListeners('log');

// Logs "log persistently" twice
newListeners[0]();
emitter.emit('log');
```

**`Since`**

v9.4.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Defined in

node_modules/@types/node/events.d.ts:611

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`Hue`](../wiki/Hue)

Removes the specified `listener` from the listener array for the event named`eventName`.

```js
const callback = (stream) => {
  console.log('someone connected!');
};
server.on('connection', callback);
// ...
server.removeListener('connection', callback);
```

`removeListener()` will remove, at most, one instance of a listener from the
listener array. If any single listener has been added multiple times to the
listener array for the specified `eventName`, then `removeListener()` must be
called multiple times to remove each instance.

Once an event is emitted, all listeners attached to it at the
time of emitting are called in order. This implies that any`removeListener()` or `removeAllListeners()` calls _after_ emitting and _before_ the last listener finishes execution
will not remove them from`emit()` in progress. Subsequent events behave as expected.

```js
import { EventEmitter } from 'node:events';
class MyEmitter extends EventEmitter {}
const myEmitter = new MyEmitter();

const callbackA = () => {
  console.log('A');
  myEmitter.removeListener('event', callbackB);
};

const callbackB = () => {
  console.log('B');
};

myEmitter.on('event', callbackA);

myEmitter.on('event', callbackB);

// callbackA removes listener callbackB but it will still be called.
// Internal listener array at time of emit [callbackA, callbackB]
myEmitter.emit('event');
// Prints:
//   A
//   B

// callbackB is now removed.
// Internal listener array [callbackA]
myEmitter.emit('event');
// Prints:
//   A
```

Because listeners are managed using an internal array, calling this will
change the position indices of any listener registered _after_ the listener
being removed. This will not impact the order in which listeners are called,
but it means that any copies of the listener array as returned by
the `emitter.listeners()` method will need to be recreated.

When a single function has been added as a handler multiple times for a single
event (as in the example below), `removeListener()` will remove the most
recently added instance. In the example the `once('ping')`listener is removed:

```js
import { EventEmitter } from 'node:events';
const ee = new EventEmitter();

function pong() {
  console.log('pong');
}

ee.on('ping', pong);
ee.once('ping', pong);
ee.removeListener('ping', pong);

ee.emit('ping');
ee.emit('ping');
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Hue`](../wiki/Hue)

#### Defined in

node_modules/@types/node/events.d.ts:535

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`Hue`](../wiki/Hue)

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v0.3.5

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

[`Hue`](../wiki/Hue)

#### Defined in

node_modules/@types/node/events.d.ts:561

___

### getEventListeners

▸ `Static` **getEventListeners**(`emitter`, `name`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

For `EventEmitter`s this behaves exactly the same as calling `.listeners` on
the emitter.

For `EventTarget`s this is the only way to get the event listeners for the
event target. This is useful for debugging and diagnostic purposes.

```js
import { getEventListeners, EventEmitter } from 'node:events';

{
  const ee = new EventEmitter();
  const listener = () => console.log('Events are fun');
  ee.on('foo', listener);
  console.log(getEventListeners(ee, 'foo')); // [ [Function: listener] ]
}
{
  const et = new EventTarget();
  const listener = () => console.log('Events are fun');
  et.addEventListener('foo', listener);
  console.log(getEventListeners(et, 'foo')); // [ [Function: listener] ]
}
```

**`Since`**

v15.2.0, v14.17.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `EventEmitter` \| `_DOMEventTarget` |
| `name` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Defined in

node_modules/@types/node/events.d.ts:296

___

### listenerCount

▸ `Static` **listenerCount**(`emitter`, `eventName`): `number`

A class method that returns the number of listeners for the given `eventName`registered on the given `emitter`.

```js
import { EventEmitter, listenerCount } from 'node:events';

const myEmitter = new EventEmitter();
myEmitter.on('event', () => {});
myEmitter.on('event', () => {});
console.log(listenerCount(myEmitter, 'event'));
// Prints: 2
```

**`Since`**

v0.9.12

**`Deprecated`**

Since v3.2.0 - Use `listenerCount` instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | The emitter to query |
| `eventName` | `string` \| `symbol` | The event name |

#### Returns

`number`

#### Defined in

node_modules/@types/node/events.d.ts:268

___

### on

▸ `Static` **on**(`emitter`, `eventName`, `options?`): `AsyncIterableIterator`<`any`\>

```js
import { on, EventEmitter } from 'node:events';
import process from 'node:process';

const ee = new EventEmitter();

// Emit later on
process.nextTick(() => {
  ee.emit('foo', 'bar');
  ee.emit('foo', 42);
});

for await (const event of on(ee, 'foo')) {
  // The execution of this inner block is synchronous and it
  // processes one event at a time (even with await). Do not use
  // if concurrent execution is required.
  console.log(event); // prints ['bar'] [42]
}
// Unreachable here
```

Returns an `AsyncIterator` that iterates `eventName` events. It will throw
if the `EventEmitter` emits `'error'`. It removes all listeners when
exiting the loop. The `value` returned by each iteration is an array
composed of the emitted event arguments.

An `AbortSignal` can be used to cancel waiting on events:

```js
import { on, EventEmitter } from 'node:events';
import process from 'node:process';

const ac = new AbortController();

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo', { signal: ac.signal })) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();

process.nextTick(() => ac.abort());
```

**`Since`**

v13.6.0, v12.16.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | - |
| `eventName` | `string` | The name of the event being listened for |
| `options?` | `StaticEventEmitterOptions` | - |

#### Returns

`AsyncIterableIterator`<`any`\>

that iterates `eventName` events emitted by the `emitter`

#### Defined in

node_modules/@types/node/events.d.ts:250

___

### once

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

Creates a `Promise` that is fulfilled when the `EventEmitter` emits the given
event or that is rejected if the `EventEmitter` emits `'error'` while waiting.
The `Promise` will resolve with an array of all the arguments emitted to the
given event.

This method is intentionally generic and works with the web platform [EventTarget](https://dom.spec.whatwg.org/#interface-eventtarget) interface, which has no special`'error'` event
semantics and does not listen to the `'error'` event.

```js
import { once, EventEmitter } from 'node:events';
import process from 'node:process';

const ee = new EventEmitter();

process.nextTick(() => {
  ee.emit('myevent', 42);
});

const [value] = await once(ee, 'myevent');
console.log(value);

const err = new Error('kaboom');
process.nextTick(() => {
  ee.emit('error', err);
});

try {
  await once(ee, 'myevent');
} catch (err) {
  console.error('error happened', err);
}
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.error('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();
const ac = new AbortController();

async function foo(emitter, event, signal) {
  try {
    await once(emitter, event, { signal });
    console.log('event emitted!');
  } catch (error) {
    if (error.name === 'AbortError') {
      console.error('Waiting for the event was canceled!');
    } else {
      console.error('There was an error', error.message);
    }
  }
}

foo(ee, 'foo', ac.signal);
ac.abort(); // Abort waiting for the event
ee.emit('foo'); // Prints: Waiting for the event was canceled!
```

**`Since`**

v11.13.0, v10.16.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `_NodeEventTarget` |
| `eventName` | `string` \| `symbol` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Defined in

node_modules/@types/node/events.d.ts:189

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `_DOMEventTarget` |
| `eventName` | `string` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Defined in

node_modules/@types/node/events.d.ts:190

___

### setMaxListeners

▸ `Static` **setMaxListeners**(`n?`, `...eventTargets`): `void`

```js
import { setMaxListeners, EventEmitter } from 'node:events';

const target = new EventTarget();
const emitter = new EventEmitter();

setMaxListeners(5, target, emitter);
```

**`Since`**

v15.4.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `n?` | `number` | A non-negative number. The maximum number of listeners per `EventTarget` event. |
| `...eventTargets` | (`EventEmitter` \| `_DOMEventTarget`)[] | - |

#### Returns

`void`

#### Defined in

node_modules/@types/node/events.d.ts:311
