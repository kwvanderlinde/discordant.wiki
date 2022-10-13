Scopes determine which parameters are available to use in messages in `config.json`. They are used for Discord messages, Minecraft messages, channel topics, and player skin URLs. A scope include the parameters of other scopes through inheritance. Each message determines the scope that it supports.

The scopes `ServerScope` and `PlayerScope` are the most commonly supported.

## List of scopes

### Nil scope

_No parameters_

### Server scope

Parameters:
- server.name
- server.botName
- server.motd
- server.playerCount
- server.maxPlayerCount
- server.players
- server.time

### Profile scope
_inherits **Server** scope_

Parameters:
- `player.uuid`
- `player.name`

### Player scope
_inherits **Profile** scope and **DiscordUser** scope_

Parameters:
- `player.iconUrl`
- `player.avatarUrls|<type>` for each configured avatar URL

### PendingVerification scope
_inherits **Server** scope_

Parameters:
- `verification.code`

### Notification scope

Parameters:
- `notifications.state`
- `notifications.enablement`

### DiscordUser scope

Parameters:
- `player.discordId`
- `player.discordName`
- `player.discordTag`

### Death scope
_inherits **Player** scope_

Parameters:
- `death.message`

### Chat scope
_inherits **Player** scope_

Parameters:
- `chat.message`