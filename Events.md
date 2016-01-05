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

## Attributes

Events can be filtered using attributes. An event handler will only be activated if all of the given attributes match; so for example the following event handler would only activate if the user is `meew0` and the channel is `#testing`:

```ruby
bot.message(from: "meew0", in: "#testing") do |event|
  event.respond "Event handler was activated!"
end
```

You can specify an array of values as the attribute value. In that case, the event will be activated if any of the values in the array match. This event handler will be activated if the user is "meew0" *or* "Mewtwo":

```ruby
bot.message(from: ["meew0", "Mewtwo"]) do |event|
  event.respond "Event handler was activated!"
end
```

Attributes can also be negated using the `not!` function. The following event handler will only be activated if the message *doesn't* contain the string "unicorn":

```ruby
bot.message(containing: not!("unicorn")) do |event|
  event.respond "There were no unicorns in your message..."
end
```

Of course, you can also negate arrays. This event handler will only be activated if the message was neither sent in the "#general" channel nor in the "#testing" channel:

```ruby
bot.message(in: not!(["#general", "#testing"])) do |event|
  event.respond "There were no unicorns in your message..."
end
```

# Available events
## message
The `message` event is fired when the bot receives a text message on any channel (private or public).
### Attributes
* `:starting_with` takes a `String` or `Regexp` and checks whether the message content starts with the given `String` or matches the regex at the beginning.
* `:ending_with` takes a `String` or `Regexp` and checks whether the message content ends with the given `String` or matches the regex at the end.
* `:with_text` takes a `String` or `Regexp` and checks whether the message content is equal to the given `String` or matches the regex exactly.
* `:containing` takes a `String` or `Regexp` and checks whether the message content contains the given `String` or matches the regex somewhere.
* `:in` takes a `String` (channel name), `Fixnum` (channel ID) or `Channel` and checks whether the message was sent in the given channel.
* `:from` takes a `String` (username), `Fixnum` (user ID) or `User` and checks whether the message was sent by the given user.
* `:before` takes a `Time` and checks whether the message was sent before the given time.
* `:after` takes a `Time` and checks whether the message was sent after the given time.
* `:private` takes a boolean (`true`/`false`) and checks whether the channel in which the message was sent is private.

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

## playing
The `playing` event is fired when a user starts or stops playing a game.

### Attributes
* `:from` takes a `String` (username), `Fixnum` (user ID) or `User` and checks whether the specified user is the one who starts or stops to play the game.
* `:game` takes a `String` and sees whether the user's game is equal to the specified one.

### `PlayingEvent`
* `event.user`: The user whose playing status was updated.
* `event.server`: The server where the playing update happened.
* `event.game`: The game that is being played, or `nil` if no game is being played (i. e. the user stops playing one).

## mention
The `mention` event is fired when the bot is mentioned in a message. The attributes and event fields are the same as `message`.