most (basically none) of these were not found by me<br>
api: https://discordapp.com/api<br>
current version: /v8/<br>
common header: `{'Authorization': token}`<br>
<hr>

https://discordapp.com/api/v8/users (get)
- https://discordapp.com/api/v8/users/`userID` (get)
- https://discordapp.com/api/v8/users/@me/settings (get, patch)
- https://discordapp.com/api/v8/users/@me/applications (get, ?)
- https://discordapp.com/api/v8/users/@me/experiments (get, ?)
- https://discordapp.com/api/v8/users/@me/guilds (get)
- https://discord.com/api/v8/users/@me/sticker-packs (get)
- https://discordapp.com/api/v8/users/@me/connections (get, put)
  - https://discordapp.com/api/v8/users/@me/connections/skype
  - https://discordapp.com/api/v8/users/@me/connections/battlenet
  - https://discordapp.com/api/v8/users/@me/connections/lol
- https://discord.com/api/v8/users/@me/relationships (get)
  - https://discord.com/api/v8/users/@me/relationships/`userID` (get, put, delete)

https://discordapp.com/api/v8/auth
- https://discordapp.com/api/v8/auth/register (post)
- https://discordapp.com/api/v8/auth/verify/resend (post)

https://discord.com/api/v8/invites (get)
- https://discord.com/api/v8/invites/`serverID` (get, post)
- https://discord.com/api/v8/channels/`serverID`/invites (get, post)

https://discordapp.com/api/v8/channels (get)
- https://discordapp.com/api/v8/channels/`serverID`/messages (get, post)
- https://discordapp.com/api/v8/channels/`channelID`/typing

https://discordapp.com/api/v8/report (post)

https://discord.com/api/v8/hypesquad/online (post)

https://discordapp.com/gifts/`giftCode` (not necessarily an api /shrug)

https://discordapp.com/api/webhooks (webhooks, nothing fancy here)
- https://discord.com/api/webhooks/000000000000000000/charactersHereIsTheToken

<hr>

<sub>as time goes on, more information  will be added</sub>