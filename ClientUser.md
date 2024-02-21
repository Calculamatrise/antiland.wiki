The client account which has been authenticated.

**extends** [User](https://github.com/Calculamatrise/antiland/wiki/User)


## Properties
### .accentColor
The accent colour of the client user.

**Type**: **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)**

### .blockedBy
A list of users that have blocked the client user.

**Type**: **[Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)**<**[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**>

### .channelId
The ID of the private channel for the client user.

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .contacts
Search for, cache, and perform actions on contacts.

**Type**: **[ContactManager](https://github.com/Calculamatrise/antiland/wiki/ContactManager)**

### .favorites
Search for, cache, and perform actions on favourites.

**Type**: **[FavoriteManager](https://github.com/Calculamatrise/antiland/wiki/FavoriteManager)**

### .friends
Search for, cache, and perform actions on friends.

**Type**: **[ClientFriendManager](https://github.com/Calculamatrise/antiland/wiki/ClientFriendManager)**

### .hexAccentColor
Client user accent colour hex value.

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .messages
Search for, cache, and perform actions on direct messages.

**Type**: **[MessageManager](https://github.com/Calculamatrise/antiland/wiki/MessageManager)**

### .referrerId • *readonly*
Search for, cache, and perform actions on direct messages.

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .stickers
Search for, cache, and perform actions on purchased/owned sticker packs.

**Type**: **[ClientStickerManager](https://github.com/Calculamatrise/antiland/wiki/ClientStickerManager)**

### .tasks
Search for, cache, and perform actions on direct messages.

**Type**: **[TaskManager](https://github.com/Calculamatrise/antiland/wiki/TaskManager)**

## Methods
### .fetchContentSettings(options?)
Account based content preferences.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**


### .fetchSecuritySettings(options?)
Account based security settings.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .fetchVisitors(options?)
Fetch recent profile visitors. (costs 25K)

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .generateToken(dialogueId, content, options?)
Send a message as text.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .sendSticker(dialogueId, stickerId, options?)
Send a sticker. (must own sticker pack)

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>**

### .unsendMessage(messageId)
Unsend a message.

**Returns: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>**