The base structure for call rooms.

**extends** [BaseStructure](BaseStructure)

## Properties
### .participants : [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), [User](User)>
A list of participants in the call.

## Methods
### .createConnection() : [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
Create a connection to the call.