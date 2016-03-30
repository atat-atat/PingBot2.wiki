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
(PingBot2's configurations are through JSON files, `if you don't know how JSON files are structured, go google it. It won't take long, I promise ;)`)

The configuration file is split into two files, in `user\config\bot.json`.

Here is the notated structure -

##bot.json
This JSON file configures most of the bot's basic functionality.
```
{
	"admins" : [
	List of user IDs that are able to use somewhat sensitive bot-commands like !load, !reload, !show_cogs, etc.
	],

	"no_delete": [
	List of server IDs that the delete-message system should be disabled on.
	],

	"banned_say_words": [
	List of words that the !say command should not output.
	],

	"no_say": [
        List of server IDs that the !say command should be disabled on.
	],

	"no_welcome": [
        List of server IDs that the welcome message system should be disabled on.
	],

	"startup_cogs": [
	List of cogs that should be loaded on startup (from user\extensions)
	],

	"bot_name": Your bot name,
        "bot_token": Your bot's token. (If you do not want to use a bot account, simply delete this section from your config file.)
	"email": Your bot's email address,
	"password": Your bot's password,
	"prefix": The command prefix,
	"pm_help": Whether the help information should be sent via private-message (Recommended),
	"enable_delete_msg": If the message-delete system should be enabled,
	"enable_welcome_msg": If the welcome messenger should be enabled,
	"enable_offline_messenger": If the offline messenger should be enabled,
	"enable_custom_commands": If custom commands should be enabled (please note that this is still in progress, some commands can still be overridden),
	"enable_osu": If osu! commands should be enabled,
	"enable_wunderground": If weather commands should be enabled,
	"random_games": If randomly chosen currently-playing games should be enabled,
	"user_bot_changes": If commands like !change_name, !change_game and etc should be enabled,
	"enable_mention_message": If the on-mention system should be enabled,
	"mm_ifin": If the bot should trigger a message if the mention is anywhere in the authors message,
	"description": The bot's description,

	"games": [
	List of games that the random_games function should choose. (to disable this, set random_games to false.)
	],
	
	"mention_messages": [
	List of messages that should appear of the user mentions the bot. (to disable this, set enable_mention_message to false.)
	],

	"osu_key": "Your osu! API key",
	"wunderground_key": "Your WundergroundAPI key"
}
```
##messages.json
This JSON file is what sets most of the bot's command messages.
```
{
	"no_perm_msg": When the user attempts a command that they do not have permission to use,
	"only_owner": When the user attempts a server-owner-only command,
	"annoyed": "Nice try.",
	"no_kick_perm": When the user attempts to kick a user (without the sufficient permission to do so),
	"kick_forbidden": When the bot is unable to kick users,
	"kick_success": When the bot successfully kicks a user,
	"no_ban_perm": When the user attempts to ban a user (without the sufficient permission to do so),
	"ban_forbidden": When the bot is unable to kick users,
	"ban_success": When the bot successfully bans a user,
	"no_command_pm": When a user attempts to use a no-PM command in a direct message,
	"no_user_found": When the bot fails to find the user,
	"invalid_invite_link.": When the bot is unable to connect to the invite link (via !join),
	"success_command": When something went right,
	"server_farewell": When the bot leaves the server,
	"logout": When the bot logs out via !close or !exit,
	"avatar_rf_change_success": When the bot changed its avatar to the recently downloaded avatar
}
```
##List of commands
This is a list of built-in commands.

|Command   |Command Information      |
|----------|-------------------------|
|load     |Loads an extension (from user\extensions)|
|unload   |Unloads an extension|
|reload   |Reloads all currently loaded extensions|
|show_cogs|Shows a list of currently loaded/install extensions|
|announce |Sends a message to all currently-connected servers.|
|servers  |Returns the amount of servers the bot is connected to.|
|version  |Returns the currently installed bot version, as well as the latest version.|
|join     |Joins an invite link.|
|leave    |Leaves the currently connected server.|
|ping     |Ping!|
|close    |Closes the bot's connection.|
|exit     |A more formal bot disconnect command.|
|command_add|Adds a custom command.|
|join_data|Returns the join date of a user.|
|game     |Returns the currently-playing game of a user.|
|userid   |Returns the ID of a user.|
|serverid |Returns the ID of the current server.|
|chanid   |Returns the ID of the current channel.|
|userinfo |Returns information regarding a user.|
|serverinfo|Returns information regarding the current server.|
|avatar   |Returns the avatar of a user.|
|osu_user |Returns information regarding an osu! user. (This command may be slow)|
|weather  |Returns information about the weather based on a zip code.|
|google   |Yields a search result from Google.|
|youtube  |Yields a search result from YouTube. (This command may be slow)|
|urban    |Returns the Urban Dictionary definition of a word.|
|wiki     |Returns the summary of a topic from Wikipedia.|
|clever   |Sends a message to Cleverbot.|
|waifu    |Waifu alert.|
|whois_waifu|Returns the bot's personal waifu.|
|say      |Outputs a message via PingBot.|
|chan_say |Output a message specified to a server channel.|
|direct_say|Output a message to a user in the form of a direct-message.|
|change_game|Changes the bot's currently playing game. (Not permanently.)|
|change_name|Changes the bot's name.|
|change_nameorig|Changes the bot's name back to its original name.|
|change_avatar|Changes bot's avatar to a URL.|
|change_avatarorig|Changes the bot's avatar back to the original avatar.|
|change_avatar_dl|Changes the bot's avatar to the recently downloaded avatar.|
|change_orig|Change all of bot's information back to its original (bot name, and avatar)|
|rip      |Outputs a message onto a picture of a tombstone.|
|notes    |A group of commands that store various information (mainly messages/links.)|
|notes add|Adds a note.|
|notes edit|Edits a note.|
|notes list|Lists all notes.|
|welcome_edit|Edits the server's welcome message.|
|whichone (x or x)|Selects a choice.|
|pm        |Sends a direct-message to a user.|
|mention   |Mentions a user.|
|kick      |Kicks a user.|
|ban       |Bans a user.|
|get_logs  |Retrieves logs of a user or a channel per length.|
|get_logs bot X |Retrieves chat logs regarding the bot. (X determines how many messages should be retrieved.)|
|get_logs user X|Retrieves chat logs from a specific user. (X determines how many messages should be retrieved.)|
|get_logs all X |Retrieves all chat logs from the channel. (X determines how many messages should be retrieved.)|
|clean_logs |Clears previously sent chat-messages.|
|clean_logs bot X|Clears previous messages sent by the bot.|
|clean_logs user X|Clears previous messages sent by a user.|
|clean_logs all X|Clears all previously sent messages.|
|find|Finds a user or channel based on a keyword.|
|find user X|Finds a user based on a keyword.|
|find channel X|Finds a channel based on a keyword.|
|get_invite <Server Name>|Gets the invite URL of a server that the bot is connected to.|

##Known Issues
These issues will be resolved in a future update.

- !join command might now work due to a Forbidden error.
- !help might not work due to amount of commands.