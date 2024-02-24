The manager for any and all, cached or uncached, favourited chats.

**extends** [BaseManager](BaseManager)

## Methods
### .add(channelId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Add a chat to favourites.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .backup(favourites?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[ClientUser](ClientUser)>
Backup your favourites.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| favourites | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .fetch(id, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Fetch and cache a your favourites.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| id      | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .remove(channelId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Remove a chat from your favourites.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |