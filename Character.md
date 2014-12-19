### Information
The character object is the most important object in the NutScript framework. Every character has a character object. The character object stores inventories and general role-play information that is needed to play correctly.

The character object can be accessed using `client:getChar()` where client is the desired player. The method is shared so using `LocalPlayer():getChar()` client-side shall work too.