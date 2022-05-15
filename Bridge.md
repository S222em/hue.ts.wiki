# Class: Bridge

Represents a Hue bridge

## Hierarchy

- `EventEmitter`

  ↳ **`Bridge`**

## Table of contents

### Constructors

- [constructor](../wiki/Bridge#constructor-1)

### Properties

- [actions](../wiki/Bridge#actions-1)
- [devices](../wiki/Bridge#devices-1)
- [emit](../wiki/Bridge#emit-1)
- [groupedLights](../wiki/Bridge#groupedlights-1)
- [lights](../wiki/Bridge#lights-1)
- [off](../wiki/Bridge#off-1)
- [on](../wiki/Bridge#on-2)
- [once](../wiki/Bridge#once-2)
- [options](../wiki/Bridge#options-1)
- [removeAllListeners](../wiki/Bridge#removealllisteners-1)
- [rest](../wiki/Bridge#rest-1)
- [rooms](../wiki/Bridge#rooms-1)
- [scenes](../wiki/Bridge#scenes-1)
- [socket](../wiki/Bridge#socket-1)
- [zones](../wiki/Bridge#zones-1)
- [captureRejectionSymbol](../wiki/Bridge#capturerejectionsymbol-1)
- [captureRejections](../wiki/Bridge#capturerejections-1)
- [defaultMaxListeners](../wiki/Bridge#defaultmaxlisteners-1)
- [errorMonitor](../wiki/Bridge#errormonitor-1)

### Methods

- [addListener](../wiki/Bridge#addlistener-1)
- [connect](../wiki/Bridge#connect-1)
- [eventNames](../wiki/Bridge#eventnames-1)
- [getMaxListeners](../wiki/Bridge#getmaxlisteners-1)
- [listenerCount](../wiki/Bridge#listenercount-2)
- [listeners](../wiki/Bridge#listeners-1)
- [prependListener](../wiki/Bridge#prependlistener-1)
- [prependOnceListener](../wiki/Bridge#prependoncelistener-1)
- [rawListeners](../wiki/Bridge#rawlisteners-1)
- [removeListener](../wiki/Bridge#removelistener-1)
- [setMaxListeners](../wiki/Bridge#setmaxlisteners-2)
- [getEventListeners](../wiki/Bridge#geteventlisteners-1)
- [listenerCount](../wiki/Bridge#listenercount-3)
- [on](../wiki/Bridge#on-3)
- [once](../wiki/Bridge#once-3)
- [setMaxListeners](../wiki/Bridge#setmaxlisteners-3)

## Constructors

### constructor

• **new Bridge**(`options`)

**`example`**
const bridge = new Bridge({
  ip: 'some-ip',
  applicationKey: 'some-key'
});

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`BridgeOptions`](../wiki/BridgeOptions) | Options for the bridge |

#### Overrides

EventEmitter.constructor

#### Defined in

[src/bridge/Bridge.ts:124](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L124)

## Properties

### actions

• **actions**: `ActionManager`

Actions to execute when bridge#events receives an event

**`internal`**

#### Defined in

[src/bridge/Bridge.ts:108](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L108)

___

### devices

• **devices**: [`DeviceManager`](../wiki/DeviceManager)

All devices that belong to this bridge

#### Defined in

[src/bridge/Bridge.ts:83](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L83)

___

### emit

• **emit**: <K\>(`event`: `K`, ...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `boolean`

#### Type declaration

▸ <`K`\>(`event`, ...`args`): `boolean`

##### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`BridgeEvents`](../wiki/BridgeEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `K` |
| `...args` | [`BridgeEvents`](../wiki/BridgeEvents)[`K`] |

##### Returns

`boolean`

#### Overrides

EventEmitter.emit

#### Defined in

[src/bridge/Bridge.ts:111](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L111)

___

### groupedLights

• **groupedLights**: [`GroupedLightManager`](../wiki/GroupedLightManager)

All grouped lights that belong to this bridge

#### Defined in

[src/bridge/Bridge.ts:91](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L91)

___

### lights

• **lights**: [`LightManager`](../wiki/LightManager)

All lights that belong to this bridge

#### Defined in

[src/bridge/Bridge.ts:87](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L87)

___

### off

• **off**: <K\>(`event`: `K`, `listener`: (...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `any`) => [`Bridge`](../wiki/Bridge)

#### Type declaration

▸ <`K`\>(`event`, `listener`): [`Bridge`](../wiki/Bridge)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`BridgeEvents`](../wiki/BridgeEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `K` |
| `listener` | (...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `any` |

##### Returns

[`Bridge`](../wiki/Bridge)

#### Overrides

EventEmitter.off

#### Defined in

[src/bridge/Bridge.ts:112](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L112)

___

### on

• **on**: <K\>(`event`: `K`, `listener`: (...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `any`) => [`Bridge`](../wiki/Bridge)

#### Type declaration

▸ <`K`\>(`event`, `listener`): [`Bridge`](../wiki/Bridge)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`BridgeEvents`](../wiki/BridgeEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `K` |
| `listener` | (...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `any` |

##### Returns

[`Bridge`](../wiki/Bridge)

#### Overrides

EventEmitter.on

#### Defined in

[src/bridge/Bridge.ts:109](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L109)

___

### once

• **once**: <K\>(`event`: `K`, `listener`: (...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `any`) => [`Bridge`](../wiki/Bridge)

#### Type declaration

▸ <`K`\>(`event`, `listener`): [`Bridge`](../wiki/Bridge)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`BridgeEvents`](../wiki/BridgeEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `K` |
| `listener` | (...`args`: [`BridgeEvents`](../wiki/BridgeEvents)[`K`]) => `any` |

##### Returns

[`Bridge`](../wiki/Bridge)

#### Overrides

EventEmitter.once

#### Defined in

[src/bridge/Bridge.ts:110](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L110)

___

### options

• **options**: [`BridgeOptions`](../wiki/BridgeOptions)

The options this bridge was instantiated with

#### Defined in

[src/bridge/Bridge.ts:69](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L69)

___

### removeAllListeners

• **removeAllListeners**: <K\>(`event?`: `K`) => [`Bridge`](../wiki/Bridge)

#### Type declaration

▸ <`K`\>(`event?`): [`Bridge`](../wiki/Bridge)

##### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`BridgeEvents`](../wiki/BridgeEvents) |

##### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `K` |

##### Returns

[`Bridge`](../wiki/Bridge)

#### Overrides

EventEmitter.removeAllListeners

#### Defined in

[src/bridge/Bridge.ts:113](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L113)

___

### rest

• **rest**: [`REST`](../wiki/REST)

Manager for requests to the bridge

**`internal`**

#### Defined in

[src/bridge/Bridge.ts:74](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L74)

___

### rooms

• **rooms**: [`RoomManager`](../wiki/RoomManager)

All rooms that belong to this bridge

#### Defined in

[src/bridge/Bridge.ts:95](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L95)

___

### scenes

• **scenes**: [`SceneManager`](../wiki/SceneManager)

All scenes that belong to this bridge

#### Defined in

[src/bridge/Bridge.ts:103](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L103)

___

### socket

• **socket**: `SSE`

Event source for updates from the bridge

**`internal`**

#### Defined in

[src/bridge/Bridge.ts:79](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L79)

___

### zones

• **zones**: [`ZoneManager`](../wiki/ZoneManager)

All zones that belong to this bridge

#### Defined in

[src/bridge/Bridge.ts:99](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L99)

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/Bridge#capturerejectionsymbol-1)

#### Inherited from

EventEmitter.captureRejectionSymbol

#### Defined in

node_modules/@types/node/events.d.ts:301

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Sets or gets the default captureRejection value for all emitters.

#### Inherited from

EventEmitter.captureRejections

#### Defined in

node_modules/@types/node/events.d.ts:306

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

#### Inherited from

EventEmitter.defaultMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:307

___

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/Bridge#errormonitor-1)

This symbol shall be used to install a listener for only monitoring `'error'`
events. Listeners installed using this symbol are called before the regular
`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an
`'error'` event is emitted, therefore the process will still crash if no
regular `'error'` listener is installed.

#### Inherited from

EventEmitter.errorMonitor

#### Defined in

node_modules/@types/node/events.d.ts:300

## Methods

### addListener

▸ **addListener**(`eventName`, `listener`): [`Bridge`](../wiki/Bridge)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Bridge`](../wiki/Bridge)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:327

___

### connect

▸ **connect**(): `Promise`<`void`\>

Initiates a connection with the bridge and fetches all resources

#### Returns

`Promise`<`void`\>

#### Defined in

[src/bridge/Bridge.ts:134](https://github.com/S222em/hue.ts/blob/d4fc174/src/bridge/Bridge.ts#L134)

___

### eventNames

▸ **eventNames**(): (`string` \| `symbol`)[]

Returns an array listing the events for which the emitter has registered
listeners. The values in the array are strings or `Symbol`s.

```js
const EventEmitter = require('events');
const myEE = new EventEmitter();
myEE.on('foo', () => {});
myEE.on('bar', () => {});

const sym = Symbol('symbol');
myEE.on(sym, () => {});

console.log(myEE.eventNames());
// Prints: [ 'foo', 'bar', Symbol(symbol) ]
```

**`since`** v6.0.0

#### Returns

(`string` \| `symbol`)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/@types/node/events.d.ts:642

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/Bridge#defaultmaxlisteners-1).

**`since`** v1.0.0

#### Returns

`number`

#### Inherited from

EventEmitter.getMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:499

___

### listenerCount

▸ **listenerCount**(`eventName`): `number`

Returns the number of listeners listening to the event named `eventName`.

**`since`** v3.2.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event being listened for |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/@types/node/events.d.ts:589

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

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

EventEmitter.listeners

#### Defined in

node_modules/@types/node/events.d.ts:512

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`Bridge`](../wiki/Bridge)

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

**`since`** v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Bridge`](../wiki/Bridge)

#### Inherited from

EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:607

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`Bridge`](../wiki/Bridge)

Adds a **one-time**`listener` function for the event named `eventName` to the_beginning_ of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`Bridge`](../wiki/Bridge)

#### Inherited from

EventEmitter.prependOnceListener

#### Defined in

node_modules/@types/node/events.d.ts:623

___

### rawListeners

▸ **rawListeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`,
including any wrappers (such as those created by `.once()`).

```js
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

**`since`** v9.4.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

EventEmitter.rawListeners

#### Defined in

node_modules/@types/node/events.d.ts:542

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`Bridge`](../wiki/Bridge)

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
time of emitting are called in order. This implies that any`removeListener()` or `removeAllListeners()` calls _after_ emitting and_before_ the last listener finishes execution will
not remove them from`emit()` in progress. Subsequent events behave as expected.

```js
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

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Bridge`](../wiki/Bridge)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:467

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`Bridge`](../wiki/Bridge)

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.3.5

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

[`Bridge`](../wiki/Bridge)

#### Inherited from

EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:493

___

### getEventListeners

▸ `Static` **getEventListeners**(`emitter`, `name`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

For `EventEmitter`s this behaves exactly the same as calling `.listeners` on
the emitter.

For `EventTarget`s this is the only way to get the event listeners for the
event target. This is useful for debugging and diagnostic purposes.

```js
const { getEventListeners, EventEmitter } = require('events');

{
  const ee = new EventEmitter();
  const listener = () => console.log('Events are fun');
  ee.on('foo', listener);
  getEventListeners(ee, 'foo'); // [listener]
}
{
  const et = new EventTarget();
  const listener = () => console.log('Events are fun');
  et.addEventListener('foo', listener);
  getEventListeners(et, 'foo'); // [listener]
}
```

**`since`** v15.2.0, v14.17.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `DOMEventTarget` \| `EventEmitter` |
| `name` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

EventEmitter.getEventListeners

#### Defined in

node_modules/@types/node/events.d.ts:270

___

### listenerCount

▸ `Static` **listenerCount**(`emitter`, `eventName`): `number`

A class method that returns the number of listeners for the given `eventName`registered on the given `emitter`.

```js
const { EventEmitter, listenerCount } = require('events');
const myEmitter = new EventEmitter();
myEmitter.on('event', () => {});
myEmitter.on('event', () => {});
console.log(listenerCount(myEmitter, 'event'));
// Prints: 2
```

**`since`** v0.9.12

**`deprecated`** Since v3.2.0 - Use `listenerCount` instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | The emitter to query |
| `eventName` | `string` \| `symbol` | The event name |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/@types/node/events.d.ts:242

___

### on

▸ `Static` **on**(`emitter`, `eventName`, `options?`): `AsyncIterableIterator`<`any`\>

```js
const { on, EventEmitter } = require('events');

(async () => {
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
})();
```

Returns an `AsyncIterator` that iterates `eventName` events. It will throw
if the `EventEmitter` emits `'error'`. It removes all listeners when
exiting the loop. The `value` returned by each iteration is an array
composed of the emitted event arguments.

An `AbortSignal` can be used to cancel waiting on events:

```js
const { on, EventEmitter } = require('events');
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

**`since`** v13.6.0, v12.16.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | - |
| `eventName` | `string` | The name of the event being listened for |
| `options?` | `StaticEventEmitterOptions` | - |

#### Returns

`AsyncIterableIterator`<`any`\>

that iterates `eventName` events emitted by the `emitter`

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:221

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
const { once, EventEmitter } = require('events');

async function run() {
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
    console.log('error happened', err);
  }
}

run();
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
const { EventEmitter, once } = require('events');

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.log('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
const { EventEmitter, once } = require('events');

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

**`since`** v11.13.0, v10.16.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `NodeEventTarget` |
| `eventName` | `string` \| `symbol` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:157

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `DOMEventTarget` |
| `eventName` | `string` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:162

___

### setMaxListeners

▸ `Static` **setMaxListeners**(`n?`, ...`eventTargets`): `void`

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `EventEmitter.setMaxListeners()` method allows the default limit to be
modified (if eventTargets is empty) or modify the limit specified in every `EventTarget` | `EventEmitter` passed as arguments.
The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

```js
EventEmitter.setMaxListeners(20);
// Equivalent to
EventEmitter.defaultMaxListeners = 20;

const eventTarget = new EventTarget();
// Only way to increase limit for `EventTarget` instances
// as these doesn't expose its own `setMaxListeners` method
EventEmitter.setMaxListeners(20, eventTarget);
```

**`since`** v15.3.0, v14.17.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `n?` | `number` |
| `...eventTargets` | (`DOMEventTarget` \| `EventEmitter`)[] |

#### Returns

`void`

#### Inherited from

EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:290
