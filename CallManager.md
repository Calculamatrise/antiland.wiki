The manager for any and all, cached or uncached, incoming and outgoing calls.

**extends** [BaseManager](BaseManager)

## Properties
### .incoming : [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
Responsible for caching incoming calls.

### .outgoing : [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
Responsible for caching outgoing calls.

## Methods
### .accept(callerId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[CallRoom](CallRoom)>
Accept an incoming call.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| callerId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .cancel(recipientId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Cancel an outgoing call.

| Name        | Type                                                                                              | Optional |
| ----------- | ------------------------------------------------------------------------------------------------- | -------- |
| recipientId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .rate(callId, rating, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Rate a call.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| callId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| rating  | [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | No       |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .reject(callerId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Reject an incoming call.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| callerId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .start(userId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[CallRoom](CallRoom)>
Start a private call with another user.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |