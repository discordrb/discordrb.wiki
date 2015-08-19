# Basic bot creation

Creating a bot is amazingly simple. There are three steps to it; creating the bot object, adding event handlers and running the bot.

## Creating the bot object

Simply create a new object of the Discordrb::Bot class:

```ruby
require 'discordrb'

bot = Discordrb::Bot.new("email@example.com", "password")
```

As you can see, the initializer requires the email of your Discord account and the password. That's all, now you can add some event handlers to your bot.

## Adding event handlers

To add an event handler, call the respective method with a list of filter attributes and a block:

```ruby
bot.message(with_text: "Hey Bot!") do |event|
  event.respond "Hi, #{event.user.name}!"
end
```

Events and filter attributes are explained in more detail [here](Events).

## Running your bot

It could not be any easier:

```ruby
bot.run
```

That's it! You made a bot using discordrb.