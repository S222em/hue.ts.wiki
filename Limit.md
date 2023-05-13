# Class: Limit

## Hierarchy

- `AsyncQueue`

  ↳ **`Limit`**

## Table of contents

### Constructors

- [constructor](../wiki/Limit#constructor)

### Properties

- [rateLimit](../wiki/Limit#ratelimit)

### Accessors

- [remaining](../wiki/Limit#remaining)

### Methods

- [shift](../wiki/Limit#shift)
- [wait](../wiki/Limit#wait)

## Constructors

### constructor

• **new Limit**(`rest`, `route`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `rest` | [`Rest`](../wiki/Rest) |
| `route` | `string` |

#### Overrides

AsyncQueue.constructor

#### Defined in

[src/connections/Limit.ts:16](https://github.com/S222em/hue.ts/blob/aaadaef/src/connections/Limit.ts#L16)

## Properties

### rateLimit

• **rateLimit**: `number`

#### Defined in

[src/connections/Limit.ts:14](https://github.com/S222em/hue.ts/blob/aaadaef/src/connections/Limit.ts#L14)

## Accessors

### remaining

• `get` **remaining**(): `number`

The remaining amount of queued promises

#### Returns

`number`

#### Inherited from

AsyncQueue.remaining

#### Defined in

node_modules/@sapphire/async-queue/dist/lib/AsyncQueue.d.ts:8

## Methods

### shift

▸ **shift**(): `void`

#### Returns

`void`

#### Overrides

AsyncQueue.shift

#### Defined in

[src/connections/Limit.ts:21](https://github.com/S222em/hue.ts/blob/aaadaef/src/connections/Limit.ts#L21)

___

### wait

▸ **wait**(): `Promise`<`void`\>

Waits for last promise and queues a new one

**`example`**
```typescript
const queue = new AsyncQueue();
async function request(url, options) {
    await queue.wait();
    try {
        const result = await fetch(url, options);
        // Do some operations with 'result'
    } finally {
        // Remove first entry from the queue and resolve for the next entry
        queue.shift();
    }
}

request(someUrl1, someOptions1); // Will call fetch() immediately
request(someUrl2, someOptions2); // Will call fetch() after the first finished
request(someUrl3, someOptions3); // Will call fetch() after the second finished
```

#### Returns

`Promise`<`void`\>

#### Inherited from

AsyncQueue.wait

#### Defined in

node_modules/@sapphire/async-queue/dist/lib/AsyncQueue.d.ts:34
