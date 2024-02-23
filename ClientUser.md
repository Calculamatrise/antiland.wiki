The client account which has been authenticated.

**extends** [User](https://github.com/Calculamatrise/antiland/wiki/User)


## Properties
### .accentColor : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
The accent colour of the client user.

### .blockedBy : [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>
A list of users that have blocked the client user.

### .channelId : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The ID of the private channel for the client user.

### .contacts : [ContactManager](https://github.com/Calculamatrise/antiland/wiki/ContactManager)<id, [User](https://github.com/Calculamatrise/antiland/wiki/User)>
Search for, cache, and perform actions on contacts.

### .favorites : [FavoriteManager](https://github.com/Calculamatrise/antiland/wiki/FavoriteManager)<id, [User](https://github.com/Calculamatrise/antiland/wiki/User)>
Search for, cache, and perform actions on favourites.

### .friends : [ClientFriendManager](https://github.com/Calculamatrise/antiland/wiki/ClientFriendManager)<id, [User](https://github.com/Calculamatrise/antiland/wiki/User)>
Search for, cache, and perform actions on friends.

### .hexAccentColor : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
Client user accent colour hex value.

### .messages : [MessageManager](https://github.com/Calculamatrise/antiland/wiki/MessageManager)<id, [Message](https://github.com/Calculamatrise/antiland/wiki/Message)>
Search for, cache, and perform actions on direct messages.

### .referrerId : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) • *readonly*
Referrer ID if applicable.

### .stickers : [ClientStickerManager](https://github.com/Calculamatrise/antiland/wiki/ClientStickerManager)<id, [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Search for, cache, and perform actions on purchased/owned sticker packs.

### .tasks : [TaskManager](https://github.com/Calculamatrise/antiland/wiki/TaskManager)<id, [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Search for, cache, and perform actions on direct messages.

## Methods
### .fetchContentSettings(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Account based content preferences.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .fetchSecuritySettings(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Account based security settings.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .fetchVisitors(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Fetch recent profile visitors. (costs 25K)

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .generateToken() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<*unknown*\>
Unsure what this does.

### .getHumanLink(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Get the client user vanity URL.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .purchaseSuperPowers() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Purchase a one month super power trial. (costs 10000K)

### .setAccessories(accessories) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)>
Set avatar accessories.

| Name | Type | Optional |
| ---- | ---- | -------- |
| accessories | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) \| [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) | No |

### .setAvatar(avatarId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set avatar.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| avatarId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .setGenderAndAge(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set sex and age. (age can only be modified once per month)

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .setInterestAndLanguage(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set interest(s) and language.

| Name       | Type                                                                                              | Optional |
| ---------- | ------------------------------------------------------------------------------------------------- | -------- |
| options    | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .setMood(moodId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set interest(s) and language.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| moodId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .setPassword(password) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set user password.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| password | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .setSecuritySettings(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set security settings.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| options  | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .setSuperPowers(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Configurate super-powers.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| options  | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .setUserData(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Set user data.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| options  | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .softDelete() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<*unknown*\>
Schedule account for deletion? Unsure what this does, use it at your own risk.

### .update(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Update user data.

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| options  | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .updatePrivateChannel(rollback?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)>
Update private channel ID. (rollback uses user ID)

| Name     | Type                                                                                                | Optional |
| -------- | --------------------------------------------------------------------------------------------------- | -------- |
| rollback | [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean) | No       |

### .setHumanLink(vanity) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Set the vanity URL for your profile. (requires approval)

| Name     | Type                                                                                              | Optional |
| -------- | ------------------------------------------------------------------------------------------------- | -------- |
| vanity   | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .unsetHumanLink() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Unset the vanity URL for your profile.