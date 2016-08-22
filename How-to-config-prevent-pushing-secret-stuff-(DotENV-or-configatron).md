A lot of people don't know how to use `.gitignore` in combination with a config file.

There are 2 very easy ways to prevent pushing your token on accident.

## 1. [Configatron](https://github.com/markbates/configatron): `A super cool, simple, and feature rich configuration system for Ruby apps.`

* Add `gem 'configatron'` to your `Gemfile` and run `bundle install` or run `gem install configatron`.
* Create a File called `example.config.rb` and put following content in it: `configatron.token = YOUR TOKEN`.
* Copy `example.config.rb` to `config.rb` and write your token in `config.rb` but not in `example.config.rb`.
* Create `.gitignore` and/or add on a new line: `config.rb` (This prevents git from tracking the file).
* Add `require 'configatron'` on a new line in your main project.

A bot init will look like the following: `bot = Discordrb::Bot.new token: configatron.token, application_id: 168123456789123456`

## 2.
