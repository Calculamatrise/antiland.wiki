The main hub for interacting with the AntiLand API, and the starting point for any bot.

**extends** [BaseClient](BaseClient)


## Properties
### .calls : [CallManager](CallManager)
Manage all calls

### .dialogues : [DialogueManager](DialogueManager)
Search for, cache, and perform actions on dialogues

### .groups : [GroupManager](GroupManager)
Search for, cache, and perform actions on groups

### .stickers : [StickerManager](StickerManager)
Search for, cache, and perform actions on stickers

### .user : ?[ClientUser](ClientUser)
User that the client is logged in as

### .users : [UserManager](UserManager)
Search for, cache, and perform actions on users