This library provides function to handle attribute of the character object. With this library, player can't handle the truth.

# Methods
* `nut.attribs.setup(client)`
 * Loads all of the attribute effects for the player.

# Extensions
### Player
* `player:updateAttrib(key, value)`
 * Server-side function that increases a player's _key_ attribute by _value_ amount.
* `player:setAttrib(key, value)`
 * Server-side function that overwrites a player's _key_ attribute to _value_.
* `Player:getAttrib(key, default)`
 * Shared function that returns the _key_ attribute or _default_ if it is not set for the player.