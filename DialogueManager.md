The manager for any and all, cached or uncached, dialogues.

**extends** [BaseManager](BaseManager)

## Methods
### .block(dialogueId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Block a chat. (unsure whether this works)

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .editMessage(messageId, content) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Edit an existing message.

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| messageId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| content   | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .fetch(id, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Fetch a user profile.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| id      | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .history(dialogueId, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)<id, [Message](Message)>>
Fetch message history for a dialogue.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .leave(dialogueId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Leave a dialogue.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .random(lastUsers, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Start a private chat with a random user.

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| lastUsers | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)   | Yes      |
| options   | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .send(dialogueId, content, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/object)>
Send a message in a dialogue.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| content    | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .sendAnySticker(dialogueId, stickerId, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](User)>
Send any sticker as an image file.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| stickerId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .sendLove(messageId, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](User)>
Send love to the author of the message for their kind words. (costs 1₭)

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| messageId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .sendMedia(dialogueId, mediaURL, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send a photo or video.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| mediaURL   | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .sendSticker(stickerId, a, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](User)>
Send any sticker as an image file.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| stickerId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .unsend(messageId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Unsend a message.

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| messageId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |