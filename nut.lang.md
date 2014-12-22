This library provides function to handle overall language of the schema/framework. This allows server players to change their UI language and be more friendly with NutScript.

# Methods
* `L(languageID, targetClient, ...)`
 * _Purpose_: **(SERVERSIDE)** Works like string.Format but with Language conversion on Target Client's Language.
* `L(languageID, ...)`
 * _Purpose_: **(CLIENTSIDE)** Works like string.Format but with Language conversion on Local Client's Language.