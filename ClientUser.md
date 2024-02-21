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

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>


### .fetchSecuritySettings(options?)
Account based security settings.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>

### .fetchVisitors(options?)
Fetch recent profile visitors. (costs 25K)

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>

### .generateToken()
Unsure what this does.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**\<unknown\>

### .getHumanLink(options?)
Get the client user vanity URL.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>

### .purchaseSuperPowers()
Purchase a one month super power trial. (costs 10000K)

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**>

### .setAccessories(accessories)
Set avatar accessories.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)**>

### .setAvatar(avatarId)
Set avatar.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setGenderAndAge(options?)
Set sex and age. (age can only be modified once per month)

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setInterestAndLanguage(options?)
Set interest(s) and language.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setMood(moodId)
Set interest(s) and language.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setPassword(password)
Set user password.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setSecuritySettings(options?)
Set security settings.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setSuperPowers(options?)
Configurate super-powers.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setUserData(options?)
Set user data.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .softDelete()
Schedule account for deletion? Unsure what this does, use it at your own risk.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .update(options?)
Update user data.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .updatePrivateChannel(rollback?)
Update private channel ID. (rollback uses user ID)

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)**>

### .setHumanLink(vanity)
Set the vanity URL for your profile. (requires approval)

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>

### .unsetHumanLink(vanity)
Unset the vanity URL for your profile.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>