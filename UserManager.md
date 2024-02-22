The manager for any and all, cached or uncached, users.

**extends** [BaseManager](https://github.com/Calculamatrise/antiland/wiki/BaseManager)


## Methods
### .checkPrivateBlocked(userId, options?)
Whether you have been blocked in a private chat with the user.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/boolean)>

### .create(options?)
Create an account.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](https://github.com/Calculamatrise/antiland/wiki/User)>

### .fetch(userId: string, options?)
Fetch a user profile.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](https://github.com/Calculamatrise/antiland/wiki/User)>

### .getBanInfo(options?)
Check if a user has blocked the client? Unsure what this does.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/object)?>

### .fetchDM(userId, options?)
Fetch an active or inactive private DM with a user.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](https://github.com/Calculamatrise/antiland/wiki/Dialogue)>

### .newRandom()
Start a private chat with a random user.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](https://github.com/Calculamatrise/antiland/wiki/Dialogue)>

### .sendGift(userId, options?)
Send a gift to a user.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/object)>

### .search(userId, options?)
Search for a user.

**Returns**: [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[User](https://github.com/Calculamatrise/antiland/wiki/User)>