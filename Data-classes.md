# Data classes

discordrb uses four classes to represent Discord users, channels, messages and servers:

## `User`
* `user.username` (aliases: `name`): The user's username.
* `user.id`: The ID Discord uses to uniquely identify the user.
* `user.discriminator`: Another internal attribute used by Discord. I'm not sure what exactly it's for, but if you need it, here it is!

## `Channel`
* `channel.name`: The channel's name.
* `channel.server`: The server the channel is on.
* `channel.is_private`: Whether or not the channel is a private message channel.
* `channel.type`: Whether this channel is a text or a voice channel. Since discordrb only interacts with text channels, this will always be `"text"`.
* `channel.id`: The ID Discord uses to uniquely identify the channel.
* `channel.send_message(message)` (aliases: `send`, `message`): Sends a message to this channel.