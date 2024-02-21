The main hub for interacting with the AntiLand API, and the starting point for any bot.

**extends** [BaseClient](https://github.com/Calculamatrise/antiland/wiki/BaseClient)


## Properties
### .calls
Manage all calls

**Type: [CallManager](https://github.com/Calculamatrise/antiland/wiki/CallManager)**

### .dialogues
Search for, cache, and perform actions on dialogues

**Type: [DialogueManager](https://github.com/Calculamatrise/antiland/wiki/DialogueManager)**

### .groups
Search for, cache, and perform actions on groups

**Type: [GroupManager](https://github.com/Calculamatrise/antiland/wiki/GroupManager)**

### .stickers
Search for, cache, and perform actions on stickers

**Type: [StickerManager](https://github.com/Calculamatrise/antiland/wiki/StickerManager)**

### .user
User that the client is logged in as

**Type: ?[ClientUser](https://github.com/Calculamatrise/antiland/wiki/ClientUser)**

### .users
Search for, cache, and perform actions on users

**Type: [UserManager](https://github.com/Calculamatrise/antiland/wiki/UserManager)**

## Methods
### .editMessage(messageId, content)
Edit an existing message.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .likeMessage(messageId)
Send love to another user for their message. (costs 1K)

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**


### .sendAnySticker(dialogueId, stickerId)
Send any sticker as an image.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .sendMedia(dialogueId, mediaURL, options?)
Send a photo or video.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .sendMessage(dialogueId, content, options?)
Send a message as text.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .sendSticker(dialogueId, stickerId, options?)
Send a sticker. (must own sticker pack)

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .unsendMessage(messageId)
Unsend a message.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>**