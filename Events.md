# Events

discordrb has a sophisticated event system that allows registration of multiple event handlers and event filtering using an easy syntax.

## Registering an event

An event is registered by calling the appropriate method on the bot object with a block and optionally filter attributes:

```ruby
bot.message(with_text: "Ping!") do |event|
  event.respond "Pong!"
end
```

This would register an event handler for the `message` event, filtered using the `with_text` attribute.

# Available events
## message
The `message` event is fired when the bot receives a text message on any channel (private or public).
### Attributes
* `:starting_with` takes a `String` and checks whether the message content starts with the given `String`.
* `:ending_with` takes a `String` and checks whether the message content ends with the given `String`.
* `:with_text` takes a `String` and checks whether the message content is equal to the given `String`.
* `:containing` takes a `String` and checks whether the message content contains the given `String`.
* `:in` takes a `String` (channel name), `Fixnum` (channel ID) or `Channel` and checks whether the message was sent in the given channel.
* `:from` takes a `String` (username), `Fixnum` (user ID) or `User` and checks whether the message was sent by the given user.
* `:before` takes a `Time` and checks whether the message was sent before the given time.
* `:after` takes a `Time` and checks whether the message was sent after the given time.

### `MessageEvent`
* `event.message`: The message that was sent.
* `event.author` (aliases: `user`): The user that sent the message.
* `event.channel`: The channel in which the message was sent.
* `event.content` (aliases: `text`): The message's contents.
* `event.timestamp`: When the message was sent.
* `event.send_message(String)` (aliases: `send`, `message`, `respond`): Send a return message to the channel.

## ready
The `ready` event is fired after the bot successfully connected to Discord. It has no attributes or fields.

## disconnected
The `disconnected` event is fired after the bot was disconnected from Discord. Like `ready`, it has no attributes or fields.

## typing
The `typing` event is fired when a user starts typing something in a channel.

### Attributes
* `:in` takes a `String` (channel name), `Fixnum` (channel ID) or `Channel` and checks whether the user started typing in the given channel.
* `:from` takes a `String` (username), `Fixnum` (user ID) or `User` and checks whether the specified user was the one that started typing.
* `:before` takes a `Time` and checks whether the user started typing before the given time.
* `:after` takes a `Time` and checks whether the user started typing after the given time.

### `TypingEvent`
* `event.user`: The user that started typing.
* `event.channel`: The channel in which the user started typing.
* `event.timestamp`: When the user started typing.

## presence
The `presence` event is fired when a presence update is received (a user goes online, idle, or offline).

### Attributes
* `:from` takes a `String` (username), `Fixnum` (user ID) or `User` and checks whether the specified user was the one whose presence status was updated.
* `:status` takes a `String` or `Symbol` and checks whether the given status was the type of update that happened. Possible values are `:online`, `:idle` or `:offline` (or the string equivalents).

### `PresenceEvent`
* `event.user`: The user whose presence status was updated.
* `event.server`: The server where the presence update happened.
* `event.status`: The type of presence update that happened (`:online`, `:idle` or `:offline`).