The manager for any and all, cached or uncached, group moderators.

**extends** [BaseManager](BaseManager)

## Properties
### .manageable : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Whether the client user can manage moderators for this group chat.

## Methods
### .add(userId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Add a user as a moderator of this group chat.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| userId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .fetch(userId, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Member](Member) | [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String), [Member](Member)> | null>
Fetch any or all active moderators in the chat.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| userId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Yes      |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .remove(userId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>>
Revoke the moderator status of a moderator.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| userId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |