(This information refers to version 2.0.8. Because that is currently not released, all of the information below should not be taken into account.)

#PingBot 2 Wiki
Welcome to the PingBot2 wiki, this wiki will provide instructions for installing PingBot2, as well as its functionality.

##Installation
To install PingBot2, you must have the following modules installed -
```
wikipedia
cleverbot
PIL/Pillow
```
(And Python 3.4+, of course.)

##Configuration Structure
PingBot2's configurations are through JSON files, `if you don't know how JSON files are structured, go google it. It won't take long, I promise ;)`

Here is the notated-structure-
```
"admins" : [
A list of user IDs that can access somewhat delicate commands like load, show_cogs, announce, etc.
],
"no_delete": [
A list of server IDs that the message-delete function is disabled on.
],

"banned_say_words": [
A list of words that the say command will not output. Good for damage control if there are other bot commands that could prove harmful.
],

"no_say": [
A list of server IDs that say is disabled on.
],

"no_welcome": [
A list of server IDs that the welcome messenger is disabled on.
],

"startup_cogs": [
A list of cogs that are enabled on startup.
],

"bot_name": Your bots name,
"email": Your bots email address,
"password": Your bots password,
"prefix": Your command prefix.,
"pm_help": (Boolean) Whether the bot should send the help commands to the message author,
"enable_delete_msg": (Boolean) If the message-delete system should be enabled,
"enable_welcome_msg": (Boolean) If the welcome messenger should be enabled,
"enable_offline_messenger": (Boolean) If the offline messenger should be enabled,
"enable_custom_commands": (Boolean) If custom commands should be enabled,
"enable_osu": (Boolean) If osu! commands should be enabled,
"enable_wunderground": (Boolean) If the weather commands should be enabled,
"random_names": (Boolean) If randomized names should be enabled,
"random_games": (Boolean) If the randomized currently-playing games should be enabled,
"user_bot_changes": (Boolean) If users are allowed to change some of PingBot's temporary feature, such as, its bot name (not permanent,) currently-playing game, and change_nameorig,

-- These are bot messages. --
"description": The description of your bot,
"no_perm_msg": When a user executes a command that they don't have permission to use,
"only_owner": When a user executes a command that requires them to be the server owner,
"annoyed": When a user attempts to include a banned_say_words in the say command,
"no_kick_perm": When a user attempts to kick a user,
"kick_forbidden": When the bot doesn't have permission to kick users,
"kick_success": When the bot successfully kicked the user,
"no_ban_perm": When a user attempts to use the ban command,
"ban_forbidden": When the bot doesn't have permission to ban users,
"ban_success": When the bot successfully bans the user,
"no_command_pm": When a user attempts to use a no-PM command in a PM,
"no_user_found": When the bot is unable to find a user,

"games": [
A list of games that the random-games system chooses. (this is not used if random_games is set to false.)
],

"names": [
A list of names for the random-name function to use. (this function is disabled on default.)
],

"osu_key": Your osu! key, which can be retrieved from https://osu.ppy.sh/p/api (you can disable this function via enable_osu),
"wunderground_key": Your Wunderground API key. This API simply recieves information about the weather based on zip codes. (You can disable this function via enable_wunderground)
```
If you would like to see an example of this configuration, check `\core\config\bot.json`, or you can get more information on a specific feature via the `help.py` file.

##Functionality/Features
This section will explain most of PingBot2's functions/features.

`message-delete` : Whenever a user deletes their message, PingBot will send the deleted message back. (If you want to disable this feature, set `enable_delete_msg` to false. This is recommended if a bot contains a clear-messages command.)

`welcome-messenger` : Whenever a new user joins, PingBot will inform everyone (does not mention everyone) that a new user has joined.

`offline-messenger` : If a user is offline and they are mentioned, PingBot will private-message the offline user the message.

`random-games` : This function changes PingBots currently-playing game to a new game from a list at a certain time. PingBot gets the list of games from the `games` section in `bot.json`

`random-names` : (Not recommended) This function changes PingBots name to a different name from a list at a certain time. PingBot gets the list of names from, you guessed it, the `names` section in `bot.json`

`Custom commands` : This allows users (or just `admins`) to set their own commands via a command.

`osu! commands` : Pretty self-explanatory. This will retrieve osu! (mostly user) information. Later on, support for beatmaps and other statistics will be added.

`Weather commands` : Also pretty self-explanatory. This will retrieve weather information based on a zip code that is supplied with the command.

##Known Issues
These issues will be resolved in a future update.

- custom commands may override existing commands
- !help might not work due to amount of commands.