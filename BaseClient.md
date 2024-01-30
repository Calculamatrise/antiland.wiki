The base class for all clients.

**extends** [EventEmitter](https://nodejs.org/dist/latest/docs/api/events.html#events_class_eventemitter)


## Properties
### .options
The options the client was instantiated with

**Type: [ClientOptions](https://github.com/Calculamatrise/antiland/wiki/ClientOptions)**

## Methods

### .destroy()
Destroys all assets used by the base client.

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .login(asr: string | { username: string, password: string })
Logs into the application through the client.

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**

### .reconnect()
Reconnect the client.

**Returns: [void](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/undefined)**