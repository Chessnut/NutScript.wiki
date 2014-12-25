This library provides function to handle attribute of the character object. With this library, player can't handle the truth.

# Methods
* `nut.attribs.setup(client)`
 * Setups client's attribute.

# Meta Functions 
### SERVERSIDE
* `Player:updateAttrib(key, value)`
 * **ADD** the attribute value that has `key`
* `Player:setAttrib(key, value)`
 * **Set** the attribute value that has `key`

### SHARED
* `Player:getAttrib(key, default)`
 * Returns the attribute value that has `key`