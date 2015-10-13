# Data classes

discordrb uses four classes to represent Discord users, channels, messages and servers:

## `User`
* `user.username` (aliases: `name`): The user's username.
* `user.id`: The ID Discord uses to uniquely identify the user.
* `user.discriminator`: Another internal attribute used by Discord. I'm not sure what exactly it's for, but if you need it, here it is!
* `user.status`: User's connection status. This can be `:online`, `:idle`, or `:offline`.
* `user.mention`: A string that, when inserted into a message, will mention the user on Discord.
* `user.pm`: The private message channel with this user as the recipient.
* `user.pm(message)`: Sends a message to this user's PM channel.

## `Channel`
* `channel.name`: The channel's name.
* `channel.server`: The server the channel is on. `nil` if this is a private message channel.
* `channel.recipient`: The recipient user of this private message channel. `nil` if this is *not* a private message channel.
* `channel.is_private`: Whether or not the channel is a private message channel.
* `channel.type`: Whether this channel is a text or a voice channel. Since discordrb only interacts with text channels, this will always be `"text"`.
* `channel.id`: The ID Discord uses to uniquely identify the channel.
* `channel.topic`: Channel topic (for text channels only).
* `channel.send_message(message)` (aliases: `send`, `message`): Sends a message to this channel.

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