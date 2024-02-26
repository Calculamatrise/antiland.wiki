The base structure for user objects.

**extends** [Dialogue](Dialogue)

## Properties
### .bans : [BanManager](BanManager)
The ban manager for this chat.

### .categories : [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)<[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)>
A list of categories and topics for this chat.

### .description : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | null • *readonly*
The description for this chat.

### .founder : [User](User) • *readonly*
The founder of this group.

### .founderId : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The ID of the user who founded this group.

### .humanLink : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | null • *readonly*
The human-link vanity URL for this group chat.

### .manageable : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Booelean) • *readonly*
Whether the client user can manage this group.

### .members : [MemberManager](MemberManager)
The member manager for this group.

### .minKarma : [number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
Search for, cache, and perform actions on friends.

## Methods
### .addModerator(userId) : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Add a member as a moderator.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .edit(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/number)>
Edit the details of this group chat. (requires you to be the founder)

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .removeModerator(userId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Dialogue](Dialogue)>
Remove a member from your list of moderators.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| userId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .resetSpamReport() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<*unknown*\>
Not sure what this does.

### .sendComplaint(userId, messageId) : [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
Send a complain about a message sent by another user.

| Name      | Type                                                                                              | Optional |
| --------- | ------------------------------------------------------------------------------------------------- | -------- |
| userId    | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |
| messageId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .setHumanLink(vanity) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Set the human-link for this group chat.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| vanity | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .setFilters(filters) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Set the chat filters for this chat.

| Name    | Type                                                                                            | Optional |
| ------- | ----------------------------------------------------------------------------------------------- | -------- |
| filters | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) | No       |

### .setInfo(options) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Set the info for this chat.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .setMood(moodId) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Set the chat mood for this chat.

| Name   | Type                                                                                              | Optional |
| ------ | ------------------------------------------------------------------------------------------------- | -------- |
| moodId | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .setName(name) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Set the name for this chat.

| Name | Type                                                                                              | Optional |
| ---- | ------------------------------------------------------------------------------------------------- | -------- |
| name | [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | No       |

### .unsetHumanLink() : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Unset the human-link for this chat.

### .update(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Update the details of this group chat. (requires you to be the founder)

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |

### .updateFilters(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Update the chat filters for this chat.

| Name    | Type                                                                                            | Optional |
| ------- | ----------------------------------------------------------------------------------------------- | -------- |
| options | [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) | Yes      |

### .updateInfo(options?) : [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Group](Group)>
Update the info for this chat.

| Name    | Type                                                                                              | Optional |
| ------- | ------------------------------------------------------------------------------------------------- | -------- |
| options | [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) | Yes      |