The base class for all clients.

**extends** [EventEmitter](https://nodejs.org/dist/latest/docs/api/events.html#events_class_eventemitter)

## Constructor
### constructor(options?)
| Name    | Type                                                                           | Optional |
| ------- | ------------------------------------------------------------------------------ | -------- |
| options | [ClientOptions](https://github.com/Calculamatrise/antiland/wiki/ClientOptions) | Yes      |

## Properties
### .options : [ClientOptions](https://github.com/Calculamatrise/antiland/wiki/ClientOptions)
The options the client was instantiated with

## Methods
### .destroy() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)>
Destroys all assets used by the base client.

### .login(token: string | { username: string, password: string }) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)>
Logs into the application through the client.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| token   | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Yes      |
| options | [LoginOptions](https://github.com/Calculamatrise/antiland/wiki/LoginOptions)                      | Yes      |

### .reconnect() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)>
Reconnect the client.

### .subscribe() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)>
Subscribe to events from a channel.

### .unsubscribe() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)>
Unsubscribe from events from a channel.