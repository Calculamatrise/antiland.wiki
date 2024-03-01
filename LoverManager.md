The manager for any and all, cached or uncached, message lovers.

**extends** [BaseManager](BaseManager)

## Methods
### .fetch(userId, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](User) | [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), [User](User)> | null>
Fetch the users that sent love to this message.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| userId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Yes      |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |