# Tips and tricks

This page contains various lesser known features of discordrb (and Ruby) that may be useful when writing bots.

## `*args` in a command specification
Ruby allows you to use the splat operator (`*`) before a parameter in a block to greedily grab all arguments that aren't already covered by others. This is useful when making a command that takes a text as an argument that might also contain spaces, but you don't want to have to use quotes:

```rb
bot.command :replace do |event, str1, str2, *text|
  # Replace every occurrence of str1 in text with str2 and return the result.
  # Text is an array so we will have to join it first:
  text.join(' ').gsub str1, str2
end
```

If you call this command using `!replace lemon meme I’m so glad that our lemon tree finally grew and sprouted fruitful lemony lemons.` the `text` parameter will be the array `["I’m", "so", "glad", "that", "our", "lemon", "tree", "finally", "grew", "and", "sprouted", "fruitful", "lemony", "lemons."]` and joining it will give the text back.

## [`Channel#prune`](http://www.rubydoc.info/gems/discordrb/Discordrb%2FChannel%3Aprune)
Deleting N messages from a channel is a common operation for bots - common enough that it was abstracted into a method. Click on the header for its documentation.