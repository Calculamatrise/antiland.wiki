The base structure for user objects.

**extends** [BaseStructure](BaseStructure)

## Properties
### .activity : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The current presence of the user.

### .age : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)
Age of the user.

### .blocked : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean) • *readonly*
Whether the user has blocked the client user.

### .displayName : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)
User display name. (includes emoji for sex)

### .dmChannel : [Dialogue](Dialogue) • *readonly*
Whether the user has blocked the client user.

### .friends : [FriendManager](FriendManager)
Search for, cache, and perform actions on friends.

### .gender : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)
Gender of the user.

### .humanLink : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string) • *readonly*
Whether the user has blocked the client user.

### .isAdmin : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean) • *readonly*
Whether the user is an app moderator.

### .isInPrison : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean) • *readonly*
Whether the user is jailed.

### .isVIP : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)
Whether the user has super-powers?

### .karma : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)
Amount of karma for the user.

### .minKarma : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)
The minimum amount of karma required to DM the user.

### .username : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The lowercase display name without the emoji for sex.

## Methods
### .avatarURL() : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/string)
The avatar URL for the user.

### .checkRating(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)>
Check the rating for a user profile.

### .createDM() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Create a private DM with a user.

### .fetchDM(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Fetch or create a DM with a user.

### .isPaired() : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Check whether a user is your friend.

### .send(content|options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)>
Send a message to a user.