This library allows developers create new chat commands. This is pretty essensial library just like character and item. 

# Properties
* `nut.command.list`
 * A list of all registered commands.

# Methods 
* `nut.command.findPlayer(client, name)`
 * A server-side function to find specific player with the provided name.
* `nut.command.run(client, command, arguments)`
 * A server-side function that runs a command.
* `nut.command.parse(client, text, realCommand, arguments)`
 * A server-side function to run a command given the player's text.
* `nut.command.send(command, ...)`
 * A client-side function to request a command to be ran.
* `nut.command.add(command, data)`
 * A shared function that registers a chat commands.
* `nut.command.extractArgs(text)`
 * A shared function to give a table of arguments from given text.

# Structures
* [CommandInfo](https://github.com/Chessnut/NutScript/wiki/CommandInfo)