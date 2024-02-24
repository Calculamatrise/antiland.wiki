The manager for any and all, cached or uncached, favourited chats.

**extends** [BaseManager](BaseManager)

## Methods
### .add(userId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Add a user DM to favourites.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .backup(favourites?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[ClientUser](ClientUser)>
Backup your favourites.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| favourites | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .fetch(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Fetch and cache a your favourites.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .remove(userId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Remove a user DM from your favourites.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |