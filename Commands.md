# Commands

discordrb has a system specifically to create bots that use commands. It provides advanced functionality such as command chaining, command nesting, and permissions.

## Creating a command bot

You create a command bot almost the same way as a regular bot:

```ruby
require 'discordrb'

bot = Discordrb::Commands::CommandBot.new("email@example.com", "password", '!')
```

As you can see, you instantiate `Discordrb::Commands::CommandBot` instead of `Discordrb::Bot`. Also, there's a third argument: the prefix, which is the string that has to be in front of a message for discordrb to recognize it as a command. 

### Attributes

There's also a fourth argument, the bot attributes, which configure certain things about your bot. If you don't need to set any attributes, it can be omitted. Available attributes are:

* `advanced_functionality`: Determines whether advanced functionality such as command chaining should be enabled. Default is `true`.
* `help_command`: The name of the command that displays help for other command, or `nil` if no such command should be created. Default is `:help`.
* `previous`: The character that, when used in a command chain, signifies the point where the previous message should be inserted. Default is `~`.
* `chain_delimiter`: The character that separates single commands in a command chain. Default is `>`.
* `chain_args_delim`: The character that separates chain arguments from the actual command chain. Default is `:`.
* `sub_chain_start` and `sub_chain_end`: The characters that start and end a sub-chain. Defaults are `[` and `]`.
* `quote_start` and `quote_end`: The characters that start and end a quote. The default for both is `'`.

All attributes except for the first two have to be one and only one character, if not, strange things are going to happen.

## Defining commands

Now that you've made a command bot, you can start defining commands:

```ruby
bot.command :random do |event, min, max|
  rand(min.to_i .. max.to_i)
end
```

This is a simple command that generates a random number between two other numbers. The command name is specified as a symbol sent as an argument to bot.command. The block afterwards represents the actual functionality. In this case, the command takes two arguments, min and max, and it returns a random number between those. Whatever you return from the block will be sent to the channel, so if you don't want to send anything, make sure to return `nil` explicitly.

### Command attributes

Commands can also have attributes:

```ruby
bot.command(:region, chain_usable: false, description: "Gets the region the server is stationed in.", permission_level: 1) do
  event.server.region
end
```

Attributes are passed as a hash to bot.command, after the name. The following attributes are available:

* `permission_level`: The lowest permission level that can use this command. Default is `0`.
* `chain_usable`: Whether or not this command can be used inside a command chain. If false, it can only be used on its own without anything preceding or following it. Default is `true`.
* `help_available`: Whether this command should show up in the help command's command list. Default is `true`.
* `description`: The description that the help command displays. Default is `nil`.
* `usage`: The usage instructions that the help command displays. Default is `nil`.
* `min_args` and `max_args`: The minimum and maximum number of arguments this command accepts. If the actual number is higher or lower, an error message and the usage instructions (if available) will be displayed. For `max_args` you can remove the limit by setting it to `-1`. Defaults are `0` and `-1`.

## Permissions

You can set commands to only be usable by people with a certain permission level. Permission levels are defined by roles or users. Use `bot.set_user_permission(id, level)` or `bot.set_role_permission(id, level)` to set the permission level for a certain user or role. If multiple levels are available for one user (e.g. if they are in a role for which a level has been defined, but a level has also been defined for them specifically) the highest will be used.

## Command chain syntax

The command chain syntax may be intimidating, but it's actually quite simple. I will demonstrate it using the three example commands `bold`, `italic`, and `user`, which make a message bold, make a message italic, and return the username that issued the command, respectively. The prefix for the examples will be `!`, and all other attributes will be left at the default (see above). I will designate the bot's replies with an arrow ->.

### Simple command without arguments
The simplest possible command usage is just the prefix and a command, no arguments:

`!user`  
-> `meew0`

### Simple command with arguments
A command can have arguments:

`!bold This message will become bold.`  
-> **`This message will become bold.`**

### Simple command chain
Commands can be chained using `>`, which takes the previous command's results and appends them to the end of the next command's argument list:

`!user > bold The user name is: `  
-> **`The user name is: meew0`**

You can also insert the previous result anywhere in the next argument list by using `~`:

`!user > bold The user name is: ~! Congratulations!`  
-> **`The user name is: meew0! Congratulations!`**

Note that you only have to use the prefix at the very beginning of the command chain, not for every command individually.

### Nested commands
You can nest a command inside another using `[` and `]`, which evaluates the command and replaces the nested command with its result:

`!bold The user name is: [user]! Congratulations!`  
-> **`The user name is: meew0! Congratulations!`**

You can nest multiple commands inside one command chain, and you can nest nested chains inside each other:

`!bold The user name is: [user]! [italic [user]!!!]`  
-> **`The user name is: meew0! `*****`meew0!!!`***

You can also nest command chains:

`!bold The user name is: [user > italic]`  
-> **`The user name is: `*****`meew0`***

### Chain arguments
Chain arguments are ways to modify command chains directly without the use of commands. Currently, there's only one such chain argument, `repeat N`, which repeats a chain `N` times. You can add a chain argument to a command chain by separating it using `:`:

`!bold The user name, 10 times: [repeat 10: user]`  
-> **`The user name, 10 times: meew0meew0meew0meew0meew0meew0meew0meew0meew0meew0`**

Note that you cannot add chain arguments to the root chain, only to nested chains.

### Quotes
You can quote something to make it invisible to the parser using double quotes:

`!bold The user name is: "[user]"! Congratulations!`  
-> **`The user name is: [user]! Congratulations!`**

As you can see, the quotes get removed in the process. There is currently no way to escape quotes so you can use them verbatim, so in the meantime, just avoid using double quotes in your command chains where you don't need them (or make a command that generates them). Note that anything inside quotes counts as one argument, even if it contains spaces, so (assuming the existence of a command `count_arguments`):

`!count_arguments 1 2 "3 4 5" 6`  
-> `4`
