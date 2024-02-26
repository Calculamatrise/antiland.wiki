The gift message object.

**extends** [BaseStructure](BaseStructure)

## Properties
### .artifactName : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The name of the artifact that was gifted.

### .author : [User](User)
The author of the message.

### .avatar : [object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) • *readonly*
The special gift icon as an avatar.

### .content : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The content of the message.

### .dialogue : [Dialogue](Dialogue) | null • *readonly*
The channel in which the message was sent.

### .dialogueId : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The ID of the channel in which the message was sent.

### .iconId : [string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) • *readonly*
The ID of the sprite for the artifact.

### .victim : [User](User)
Gift receiver.

## Methods
### .giftAvatarURL() : [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The URL for the special gift avatar.

### .iconURL() : [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
The URL for the artifact sprite.