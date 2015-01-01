This library provides a small system to handle how much is handled.

# Methods
* `nut.currency.set(symbol, singular, plural)`
 * A shared function to define the symbol and name for the currency.
* `nut.currency.get(amount)`
 * Returns a nicely formatted name for _amount_ money. For example, "$1 dollar" would be returned if _amount_ was set to 1.
* `nut.currency.spawn(position, amount[, angle])`
 * Spawns a money entity at _position_ with _amount_ money. The optional angle can be provided to set the angle of the money entity created. This function returns the money entity.

# Extensions
### Character
* `character:hasMoney(amount)`
 * Returns a boolean of whether or not the character's money is greater than or equal to _amount_.
* `character:giveMoney(amount)`
 * Adds _amount_ money to the character's current money.
* `character:takeMoney(amount)`
 * Removes _amount_ money from the character's current money.