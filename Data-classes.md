# Data classes

discordrb uses five classes to represent Discord users, roles, channels, messages and servers:

## `User`
* `user.username` (aliases: `name`): The user's username.
* `user.id`: The ID Discord uses to uniquely identify the user.
* `user.discriminator`: Another internal attribute used by Discord. I'm not sure what exactly it's for, but if you need it, here it is!
* `user.status`: User's connection status. This can be `:online`, `:idle`, or `:offline`.
* `user.game_id`: ID of the game the user is playing. At the moment, there is no mapping of game IDs to titles.
* `user.server_mute`: Is the user currently muted by the server?
* `user.server_deaf`: Is the user currently deafened by the server?
* `user.self_mute`: Has the user muted itself?
* `user.self_deaf`: Has the user deafened itself?
* `user.voice_channel`: Voice channel the user is currently in.
* `user.roles`: Hash of user roles by server ID.
* `user.mention`: A string that, when inserted into a message, will mention the user on Discord.
* `user.pm`: The private message channel with this user as the recipient.
* `user.pm(message)`: Sends a message to this user's PM channel.
* `user.has_permission?`: Determine whether the user has permission to do an action on the specified server and channel.

## `Role`
* `role.name`: The name of the role.
* `role.permissions`: Permissions associated with the role.
* `role.id`: The role's ID.
* `role.hoist`: Whether to visually distinguish this role from the rest of the members.
* `role.color`: Color of the role.

## `Channel`
* `channel.name`: The channel's name.
* `channel.server`: The server the channel is on. `nil` if this is a private message channel.
* `channel.recipient`: The recipient user of this private message channel. `nil` if this is *not* a private message channel.
* `channel.is_private`: Whether or not the channel is a private message channel.
* `channel.type`: Whether this channel is a text or a voice channel. Since discordrb only interacts with text channels, this will always be `"text"`.
* `channel.id`: The ID Discord uses to uniquely identify the channel.
* `channel.topic`: Channel topic (for text channels only).
* `channel.permission_overwrites`: Permission overwrites by role. Key: role ID. Value: On object with two Permissions objects: allow and deny.
* `channel.send_message(message)` (aliases: `send`, `message`): Sends a message to this channel.
* `channel.users`: Array of users in the channel.

## `Message`
* `message.content` (aliases: `text`): The message's content as a string.
* `message.author` (aliases: `user`): The `User` that sent this message.
* `message.channel`: The channel where this message was sent.
* `message.timestamp`: When this message was sent.
* `message.id`: The ID Discord uses to uniquely identify this message.
* `message.mentions`: An array of `User`s mentioned in this message.

## `Server`
* `server.region`: Where this server is located.
* `server.name`: This server's name.
* `server.owner_id`: The user ID of the server owner.
* `server.id`: The ID Discord uses to uniquely identify this server.
* `server.members`: An array of `User`s on this server.
* `server.channels`: An array of `Channel`s on this server.
* `server.roles`: An array of `Role`s on this server.