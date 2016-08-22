A lot of people don't know how to use `.gitignore` in combination with a config file.

There are 3 very easy ways to prevent pushing your token on accident. (Just pick one of the three, doesn't really matter)

## 1. [Configatron](https://github.com/markbates/configatron): `A super cool, simple, and feature rich configuration system for Ruby apps.`

* Add `gem 'configatron'` to your `Gemfile` and run `bundle install` or run `gem install configatron`.
* Create a File called `example.config.rb` and put following content in it: `configatron.token = YOUR TOKEN`.
* Copy `example.config.rb` to `config.rb` and write your token in `config.rb` but not in `example.config.rb`.
* Add `config.rb` to your so called `.gitignore` (This prevents git from tracking the file).
* Add `require 'configatron'` on a new line in your main project.

A bot init will look like the following:
```
require 'discordrb'
bot = Discordrb::Bot.new token: configatron.token, application_id: 168123456789123456`
```

## 2. [DotENV](https://github.com/bkeepers/dotenv): `Loads environment variables from .env`.

* Add `gem 'dotenv'` to your `Gemfile` and run `bundle install` or run `gem install dotenv`
* Create a File called `.env`
* Edit `.env` and put your token with the following syntax in it: `TOKEN=27743773527`
* Add `.env` to your so called `.gitignore` (This prevents git from tracking the file).

A bot init will look like the following: 
```
require 'dotenv'
DotENV.load

require 'discordrb'
bot = Discordrb::Bot.new token: ENV['TOKEN'], application_id: 168123456789123456
```
## 3. YAML

* create a file named `example.config.yaml` with the following content:
```
---
token: YOUR_TOKEN
```
* copy `example.config.yaml` to `config.yaml` and insert your own token for `YOUR_TOKEN`
* Add `config.yaml` to your so called `.gitignore` (This prevents git from tracking the file).

A bot init will look like the following: 
```
require 'yaml'
CONFIG = YAML.load_file('config.yaml')

require 'discordrb'
bot = Discordrb::Bot.new token: CONFIG['token'], application_id: 168123456789123456
```
