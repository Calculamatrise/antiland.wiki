The main hub for interacting with the AntiLand API, and the starting point for any bot.

**extends** [BaseClient](https://github.com/Calculamatrise/antiland/wiki/BaseClient)


## Properties
### .calls : [CallManager](https://github.com/Calculamatrise/antiland/wiki/CallManager)
Manage all calls

### .dialogues : [DialogueManager](https://github.com/Calculamatrise/antiland/wiki/DialogueManager)
Search for, cache, and perform actions on dialogues

### .groups : [GroupManager](https://github.com/Calculamatrise/antiland/wiki/GroupManager)
Search for, cache, and perform actions on groups

### .stickers : [StickerManager](https://github.com/Calculamatrise/antiland/wiki/StickerManager)
Search for, cache, and perform actions on stickers

### .user : ?[ClientUser](https://github.com/Calculamatrise/antiland/wiki/ClientUser)
User that the client is logged in as

### .users : [UserManager](https://github.com/Calculamatrise/antiland/wiki/UserManager)
Search for, cache, and perform actions on users

## Methods
### .editMessage(messageId, content) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Edit an existing message.

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| messageId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| content   | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .likeMessage(messageId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send love to another user for their message. (costs 1K)

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| messageId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .sendAnySticker(dialogueId, stickerId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send any sticker as an image.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| stickerId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .sendMedia(dialogueId, mediaURL, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send a photo or video.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| mediaURL   | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .sendMessage(dialogueId, content, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send a message as text.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| content    | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .sendSticker(dialogueId, stickerId, options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send a sticker. (must own sticker pack)

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| dialogueId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| stickerId  | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .unsendMessage(messageId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Unsend a message.

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| messageId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |