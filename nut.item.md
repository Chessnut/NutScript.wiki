This library contains all function to handle items and inventories. You can do any item and inventory manipulation/assignment with this library. If you understand how it works, Item and Inventory Script is going to be real easiest part in NutScript.

# Tables
* `nut.item.list`
 * Stores all Item Classes _Objects_ in this table. You can get the item's information by calling nut.item.list[uniqueID].
* `nut.item.base`
 * Stores all Item Base Classes _Objects_ in this table.
* `nut.item.instances`
 * Stores all "Loaded" Items _Objects_ on the server. "Loaded" means, Once item saved in the database and got wiped on instance table, you must initiate the item on the server before you use it for your own purpose. "Item Index" is related with this table. You can get specific item's data with nut.item.instances[itemIndex]. Remember, If it does not exist, It needs to be loaded from the database or it just does not exist. 
* `nut.item.inventories`
 * Stores all "Loaded" Inventory _Objects_ on the server. Meaning of "Loaded" is explained on the previous element, Item Instances.

# Methods
* `nut.item.instance()`
 * _Purpose_: Creates new instance of Item Object on the server. This function does not returns any value. You need to put your post function calls on "callback" parameter.
* `nut.item.registerInv()`
 * _Purpose_: Creates new type of inventory. Creating new inventory type allows you to sync inventory's size without sending extra information about the storage on the client.
* `nut.item.newInv()`
 * _Purpose_: Creates new instance of Inventory Object on the server. This function does not returns any value. You need to put your post function calls on "callback" parameter.
* `nut.item.load()`
 * _Purpose_: Load and register item from lua file from the provided path. This function is for internal use.
* `nut.item.register()`
 * _Purpose_: Creates new Item Class on the server. You can create/generate new items with this function. But, For External use of this function, You need to provide "true" on luaGenerated parameter.
* `nut.item.new()`
 * _Purpose_: Creates new Item Object. This function is for internal use.
* `nut.item.createInv()`
 * _Purpose_: Creates new Inventory Object. This fucntioin is for internal use.
* `nut.item.restoreInv()`
 * _Purpose_: Load Inventory Contents from the server. This function get called when invnetory is exist but it has no content. This function is for internal use.  

# Structures
### Objects
* [Item](https://github.com/Chessnut/NutScript/wiki/Item)
* [Inventory](https://github.com/Chessnut/NutScript/wiki/Inventory)

#### Item Structure
* `uniqueID` - A String that displays Class ID of the Item. The information of generic item data can be identified with this string.
* `index` - A String that displays Index of the Item. The information of unique item data can be identified with this string.
* `data` - A Table contains unique data of the item.
* `hooks` - A Table contains unique hooks of the item. Usually hooks are added on the item that has base but has unique ability or requires small unique feature.
* `functions` - A Table contains list of actions for the item. All actual functions are stored in this table.