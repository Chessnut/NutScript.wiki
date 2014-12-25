This library helps you to handle/register new factions on your schema. 
<<THE FACTION INDEXING METHOD IS IN CONCERN>>

# Registeration
[Customizing Your Schema: Adding Factions](https://github.com/Chessnut/NutScript/wiki/Customizing-Your-Schema#adding-factions)

# Tables
* `nut.faction.teams`
 * Stores the list of the factions. This table's key is numeric and increment.
* `nut.faction.indices`
 * Stores the list of the factions. This table's key value is not numeric. You can't use ipairs on this table.

# Methods
### SHARED
* `nut.faction.loadFromDir(directory)`
 * For internal use.

### CLIENTSIDE
* `nut.faction.hasWhitelist(faction)`
 * Returns whether the faction has whitelist or not.