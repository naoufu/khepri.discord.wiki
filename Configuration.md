### Configuration
#### Discord Configuration
- Before you can run the bot, you will need to have a [Discord app](https://discord.com/) account and register a [discord bot](https://discord.com/developers/applications/me#top) to interface with.
- You can take a look and see a step by step instructions on how to create and add the bot into your server, [Here](https://discordpy.readthedocs.io/en/latest/discord.html).

##### Filling in the discord token and requirements
From your discord bot that you registered, copy the credentials over and replace the bold items that apply.

Field | What it is
------------ | -------------
DISCORD_CLIENT_ID = **69696969696969696969** | is your discord client ID
DISCORD_TOKEN = '**REPLACEME**' |is your discord token, a long string of text and numbers.
DISCORD_USERNAME = '**YourDiscordBOT#6969**' |the name of your discord bot and number.

##### Interfacing with the bot
- For Public servers, you need a trigger for the bot to respond to. Whatever the value of **CHATTER_PREFIX**, the bot will respond to.
- For the most part, you can add more than one values in each.

Field | What it is | example
------------ | -------------  | -------------
CHATTER_PREFIX = ['**REPLACEME**'] | the word or words, the bot will respond to | CHATTER_PREFIX = **['mana']**
|| The bot will respond because of the word MANA
DISCORD_AUTO_TALK = ['**REPLACEME**']|Talk normally to the bot like you're conversing, without any prefix or ping. |DISCORD_AUTO_TALK = **['Mana-free-talk']**
||you can add multiple auto talk channels with a comma.|DISCORD_AUTO_TALK = **['Mana-free-talk', 'discord-bot-talk']**


##### ALWAYS LEARN
Field | What it is | Example
------------ | ------------- | -------------
**BOOLEANS**|
DISCORD_LEARN_FROM_ALL = False|Learn from all servers and channels| By default  this is False. Change to 'True' if you want to enable it.
||If you have a large server, it will learn from bot channels too, if you enable this be sure to disable the bot from reading the channel.|
DISCORD_LEARN_FROM_DIRECT_MESSAGE = False|Learn from direct messages, with some exceptions|By default  this is False. Change to 'True' if you want to enable it.
**STRING**|
DISCORD_LEARN_CHANNEL = ['**REPLACEME**'] | The bot will learn from the messages in the channel |DISCORD_LEARN_CHANNEL = **['Mana-free-talk', 'discord-bot-talk']**
||I will be careful in enabling this, as will learn from everything, even slurs.|
DISCORD_LEARN_FROM_USER = ['**REPLACEME**']|Always learn from a specific user no matter what other flags are set. This should be set to a string containing a username like "SomeGuy#1234"|DISCORD_LEARN_FROM_USER = ['**NAOUF#0000**']

##### EXCEPTIONS
Field | What it is | Example
------------ | ------------- | -------------
DISCORD_LEARN_SERVER_ID_EXCEPTIONS = [**REPLACEME**]| Absolutely disable the bot from learning anything with-in the server/s. A form of learn-blacklist but server ID.|DISCORD_LEARN_SERVER_ID_EXCEPTIONS = **[00690069006900]**
||This is done by ignoring the server ID but DOES allow them to interact with the bot.
DISCORD_LEARN_CHANNEL_EXCEPTIONS = [**REPLACEME**]|Don't learn from any of these channels. This is a string. You can add multiple channels.|DISCORD_LEARN_CHANNEL_EXCEPTIONS = **['I-hate-this-channel', 'You-shall-not-learn-here']**
DISCORD_LEARN_NEGLECT_USERNAMES = [**REPLACEME**]|Don't learn anything from selected user/s. This is done under USERNAMES's|DISCORD_LEARN_NEGLECT_USERNAMES = **['Naouf#0000', 'DiscordUser#1515']**
DISCORD_LEARN_NEGLECT_UIDS = [**REPLACEME**]|Don't learn anything from selected user/s. This is done under USERID's|DISCORD_LEARN_NEGLECT_UIDS = [**000000000000000000**]


Embed footer messages, you can ignore them or add your own.
```python
TALKING_TO = ['Responding to ',
              'Talking to ',
              'Really bored and learning from ',
              'Will dominate the world with ',
              'Plotting schemes with ']
```
#### HOUSEKEEPING
Field | What it is
------------ | -------------
DISCORD_REMOVE_URL = True | This removes any URL's within the messages
EMOTES_SKIP = True | Strips emotes from the bot's response
STRIP_EMOTES = True | Strips the emotes from your messages when you are talking to the bot.
