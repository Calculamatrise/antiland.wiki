The base structure for user objects.

**extends** [BaseStructure](https://github.com/Calculamatrise/antiland/wiki/BaseStructure)


## Properties
### .activity
The current presence of the user.

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**

### .age
Age of the user.

**Type**: **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)**>

### .blocked • *readonly*
Whether the user has blocked the client user.

**Type**: **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)**

### .displayName
User display name. (includes emoji for sex)

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)**

### .dmChannel • *readonly*
Whether the user has blocked the client user.

**Type**: **[Channel](https://github.com/Calculamatrise/antiland/wiki/Dialogue)**

### .friends
Search for, cache, and perform actions on friends.

**Type**: **[FriendManager](https://github.com/Calculamatrise/antiland/wiki/FriendManager)**

### .gender
Gender of the user.

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)**

### .humanLink • *readonly*
Whether the user has blocked the client user.

**Type**: **[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)**

### .isAdmin • *readonly*
Whether the user is an app moderator.

**Type**: **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)**

### .isInPrison • *readonly*
Whether the user is jailed.

**Type**: **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)**

### .isVIP
Whether the user has super-powers?

**Type**: **[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)**

### .karma
Amount of karma for the user.

**Type**: **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)**

### .minKarma
The minimum amount of karma required to DM the user.

**Type**: **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)**

### .username
The lowercase display name without the emoji for sex.

**Type**: **[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)**


## Methods
### .avatarURL()
The avatar URL for the user.

**Returns**: **[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)**

### .checkRating(options?)
Check the rating for a user profile.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)**>

### .createDM()
Create a private DM with a user.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[Dialogue](https://github.com/Calculamatrise/antiland/wiki/Dialogue)**>

### .fetchDM(options?)
Fetch or create a DM with a user.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[Dialogue](https://github.com/Calculamatrise/antiland/wiki/Dialogue)**>

### .send(content|options?)
Send a message to a user.

**Returns**: **[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)**<**[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)**>