# SERVERSIDE
_boolean_ **OnPickupMoney** `activator` `self` 
If the hook returns false, player can’t pickup the money.

boolean  "CanPlayerThrowPunch", self.Owner
If the hook returns false, player can’t do punch attack.

float "PlayerGetFistDamage", self.Owner, damage
Gets the fist’s damage.

void "PlayerThrowPunch", self.Owner, trace.Hit
This hook get fired when the player done with his/her punch damage.

boolean "PlayerCanKnock", self.Owner, entity
If the hook returns false, player can’t knock the door.

boolean "PlayerCanOpenShipment", activator, self
If the hook returns false, player can’t open the shipment.

void "CharacterLoaded", nut.char.loaded[id]
This hook get fired when the player loaded his/her character.

boolean "CanPlayerUseDoor", client, entity
If the hook returns false, player can’t interact with the door.

void "PlayerUseDoor", client, entity
This hook is called when player uses the door.

void "PlayerUse", client, entity
This hook is called when player pressed use key on the entity.

boolean "CanPlayerDropItem", client, item
If the hook returns false, player can’t drop the item.

string "PlayerMessageSend", client, chatType, message, anonymous
This hook gets the text of the message that other player sent.

void "PostPlayerSay", client, message, chatType, anonymous
This hook is called when player spoken a word.

void "PostPlayerLoadout", client
This hook is called right after “PlayerLoadout” hook is called.

string "GetPlayerDeathSound", client
This hook gets the sound’s path for player’s death sound.

string "GetPlayerPainSound", client
This hook gets the sound’s path for player’s pain moaning sound.

void "LoadData"
This hook is called when server loads the data.

void "SaveData"
This hook is called when server is saves the data.

void "OnPlayerEnterSequence", self, sequence, callback, time, noFreeze
This hook is called when player is performing the sequence.

void "OnPlayerLeaveSequence", self
This hook is called when player is done performing the sequence.

boolean "CanPlayerUseBusiness", char, id
If the hook returns false, player can’t use the business menu.

void "OnPlayerUseBusiness", char, item
This hook is called when player used the business menu.

void "OnCreateShipment", client, entity
This hook is called when player ordered a shopment from the shipment menu.

void "CharacterRestored", character
This hook is called when player’s character is restored from character cache.

string "GetDefaultCharName", client, data.faction
This hook gets the default character’s name of the faction.

boolean "CanPlayerUseChar", client, character
If the hook returns false, player can’t use the character.

void "PlayerLoadedChar", client, character, currentChar
This hook is called when player loaded the character.

void "AdjustCreationData", client, data, newData
This hook is called when player created the character. You can use this hook to modify default character’s data.

void "OnCharDelete", client, id, isCurrentChar
This hook is called when player deletes his/her own character.

void "OnCharVarChanged", character, key, oldVar, value
This hook is called when the variable of character is changed by the server.

string "PlayerMessageSend", client, chatType, message, anonymous
Example Text

string "OnChatReceived", client, chatType, text, anonymous
This hook is called when the player received the chat.

string "GetPlayerIcon", speaker
This hook gets the OOC chat’s icon of the speaker.

void "OnPlayerJoinClass", client, class
This hook is called when player joins to certain class.

boolean "CanPlayerInteractItem", client, action, item)
If the hook returns false, player can’t interact with item. (In any form)

boolean "PluginShouldLoad", uniqueID
If the hook returns false, server does not load the plugin.

void "DoPluginIncludes", path, PLUGIN
This hook is called when the server includes the plugins lua data.

void "PluginLoaded", uniqueID, PLUGIN
This hook is called when the server loaded the plugins

void “InitializedSchema”
This hook is called when the server’s schema is initialized.

void "InitializedPlugins"
This hook is called when the server’s plugings are initialized.

void "PluginUnloaded", uniqueID
This hook is called when the plugin is unloaded.

boolean "CharacterPreSave", self
This hook is called right before character is saved.

void "CharacterPostSave", self
This hook is called after the character is saved.

void "InitializedConfig", data
This hook is called when the server/client initialized the config.

void "OnCharFallover", self, entity, false
This hook is called when the player performed /fallover.

boolean "ShouldCleanDataItems"
If the hook returns false, the server does not clean data items.

void "OnPlayerAreaChanged", v, id
This hook is called when the player’s area data is changed.

boolean "CanDisplayArea"
If the hook returns false, area display will be disabled.

void "FinishChat"
This hook is called right after the player finished the chat.

void "ChatTextChanged", text
This hook is called when the text in chat input is changed.

void "StartChat"
This hook is called when player starts the chat.

void "PlayerSay", client, text
This hook is called when player said the word.

boolean "CanPlayerAccessDoor", client, door, access
If the hook returns false, player can’t interact with the door.

boolean "IsRecognizedChatType", chatType
If the hook returns false, player will get description of the speaker’s character not the name of the speaker.

void "StorageItemRemoved", self, item
This hook is called when the item in the storage is removed.

boolean "CanPlayerUseVendor", client, self
If the hook returns false, the player can’t use the vendor.

boolean "CanVendorSellItem", client, self, uniqueID
If the hook returns false, the player can’t sell item to the vendor.

boolean "CanVendorBuyItem", client, self, uniqueID
If the hook returns false, the player can’t buy item to the vendor.

void "OnCharTradeVendor", client, entity, x, y, bagInv, items[1]
This hook is called when player traded an item with the trader.

# CLIENTSIDE
void "LoadFonts", fontName
This hook get fired when the script loads the font.

void "BuildHelpMenu", tabs
The developer can use this hook to build the help menu.

void "CreateCharInfoText", self
The developer can use this hook to add more information on F1 screen.

void "CreateCharInfo", self
The developer can use this hook to add more information on F1 screen.

void "OnCharInfoSetup", self
The developer can use this hook to add more information on F1 screen.

void "CreateMenuButtons", tabs
The developer can use this hook to build main menu buttons.

void "ShowPlayerOptions", client, menu
This hook is called when player pressed character’s avatar in scoreboard.

void "LoadIntro"
This hook is called before character menu is created.

void "DrawEntityInfo", entity, alpha
The developer can use this hook to display/draw something on screen when player is looking at the entity.

float "AdjustBlurAmount", blurGoal
The developer can adjust screen’s blur with this hook.

string "GetDisplayedName", entity
This hook gets the name of the entity’s name.

void "ItemShowEntityMenu", entity
This hook is called when player press E on the item.

string "WeaponCycleSound"
This hook gets the sound’s path for cycling the weapon.

string "WeaponSelectSound"
This hook gets the sound’s path for selecting the weapon.

# SHARED
void "PlayerStaminaLost", client
This hook is called when player lost his/her stamina.

boolean "StorageCanTransfer", inventory, client, oldX, oldY, x, y, newInvID
If the hook returns false, the player can’t transfer item to the storage.
