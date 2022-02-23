most (basically all) of these were not found by me<br>
api: https://discordapp.com/api<br>
current version: /v9/<br>
common header: `{'Authorization': token}`<br>
<hr>

https://discord.com/channels/@favorites/<code>channelid</code> (get, ?)

https://discordapp.com/api/v9/users (get)
- https://discordapp.com/api/v9/users/<code>userid</code> (get)
- https://discordapp.com/api/v9/users/@me/settings (get, patch)
- https://discordapp.com/api/v9/users/@me/applications (get, ?)
- https://discordapp.com/api/v9/users/@me/experiments (get, ?)
- https://discordapp.com/api/v9/users/@me/guilds (get)
- https://discord.com/api/v9/users/@me/sticker-packs (get)
- https://discord.com/api/v9/connections (get, put)
  - https://discord.com/api/v9/connections/playstation/authorize
  - https://discord.com/api/v9/connections/battlenet/authorize
  - https://discord.com/api/v9/connections/github/authorize
  - https://discord.com/api/v9/connections/reddit/authorize
  - https://discord.com/api/v9/connections/spotify/authorize
  - https://discord.com/api/v9/connections/steam/authorize
  - https://discord.com/api/v9/connections/twitch/authorize
  - https://discord.com/api/v9/connections/twitter/authorize
  - https://discord.com/api/v9/connections/xbox/authorize
  - https://discord.com/api/v9/connections/youtube/authorize
- https://discord.com/api/v9/users/@me/relationships (get)
  - https://discord.com/api/v9/users/@me/relationships/<code>userid</code> (get, put, delete)

https://discord.com/api/v9/guilds (?)
- https://discord.com/api/v9/guilds/788198098714886176 (?)
- https://discord.com/api/v9/guilds/727605653668888649/top-messages (get, ?)
- https://discord.com/api/v9/guilds/788198098714886176/soundboard-sounds (get, post, patch)
- https://discord.com/api/v9/guilds/788198098714886176/auto-moderation (?)
  - https://discord.com/api/v9/guilds/788198098714886176/auto-moderation/rules (get, post, patch)


https://discord.com/api/v9/application-directory (?)
- https://discord.com/api/v9/application-directory/categories (get, ?)
- https://discord.com/api/v9/application-directory/applications (get, ?)
- https://discord.com/api/v9/application-directory/applications/recommended?guild_id=788198098714886176 (get)

https://discordapp.com/api/v9/auth
- https://discordapp.com/api/v9/auth/register (post)
- https://discordapp.com/api/v9/auth/verify/resend (post)

https://discord.com/api/v9/invites (get)
- https://discord.com/api/v9/invites/<code>serverid</code> (get, post)
- https://discord.com/api/v9/channels/<code>serverid</code>/invites (get, post)

https://discordapp.com/api/v9/channels (get)
- https://discordapp.com/api/v9/channels/<code>serverid</code>/messages (get, post)
- https://discordapp.com/api/v9/channels/<code>serverid</code>/typing
- https://discord.com/api/v9/channels/<code>channel-id</code>/call/stop-ringing (post)

https://discordapp.com/api/v9/report (post)

https://discord.com/api/v9/hypesquad/online (post)

https://discordapp.com/gifts/<code>giftCode</code> (not necessarily an api /shrug)

https://discordapp.com/api/webhooks (webhooks, nothing fancy here)
- https://discord.com/api/webhooks/000000000000000000/thisIsTheToken

<hr>

<sub>as time goes on, more information  will be added</sub>