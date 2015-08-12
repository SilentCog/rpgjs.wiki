The following functions can be used inside of any function in your game options.  They are all accessible with the "this" keyword.

**addItemToFrame** (itemName : *required string*, item : *required object*) : *boolean*<br/>
Adds the item `item` to the current frame under the name `itemName`.  Returns true if successful, false if not (item already in frame).

**addItemToInventory** (itemName : *required string*, item : *required object*) : *boolean*<br/>
Adds the item `item` to the player's inventory under the name `itemName`.  Returns true if successful, false if not (item already in frame).

**frameHasItem** (itemName : *required string*) : *boolean*<br/>
Returns true if the current frame has an item named `itemName` in it.

**frameVars** (key : *required string*, value : *optional any*) : *any*<br/>
Frame variables are variables that are accessible only on the current frame, and are persistent between visits to the frame.  The `frameVars` function sets frame variable `key` if `value` is specified, and returns the value of `key` always.

**gameVars** (key : *required string*, value : *optional any*) : *any*<br/>
Game variables are variables that are accessible from any frame.  The `gameVars` function sets game variable `key` if `value` is specified, and returns the value of `key` always.

**getCurrentFrame** () : *object*<br/>
Returns the object of the current frame as it is defined in the `options` object.

**getCurrentFrameName** () : *string*<br/>
Returns the name of the current frame.

**getItemFromFrame** (itemName : *required string*) : *object*<br/>
Gets the item object of item `itemName` from the current frame.

**getItemFromInventory** (itemName : *required string*) : *object*<br/>
Gets the item object of item `itemName` from the player's inventory.

**getInventory** () : *object*<br/>
Gets the current inventory in object form.

**initFrameVar** (key : *required string*, value : *required any*) : *any*<br/>
If frame variable `key` does not exist, it will be created and set to value `value`.  Otherwise does nothing.

**initGameVar** (key : *required string*, value : *required any*) : *any*<br/>
If game variable `key` does not exist, it will be created and set to value `value`.  Otherwise does nothing.

**inventoryHasItem** (itemName : *required string*) : *boolean*<br/>
Returns true if the player's inventory has an item named `itemName` in it.

**itemAvailableInFrame** (itemName : *required string*) : *boolean*<br/>
Similar to frameHasItem, only also checks if item is available.

**lose** (message : *optional string*) : *void*<br/>
Ends the game in a loss.  Displays message `message`.

**moveTo** (frameName : *required string*) : *void*<br/>
Changes the current frame to `frameName`.

**play** (input : *required string*) : *void*<br/>
Can be used to issue commands as the player would.  Simply pass a string as you would if you were a player.

**removeItemFromFrame** (itemName : *required string*) : *boolean*<br/>
Removes the item `itemName` from the current frame.  Returns true if successful, false if not (item not found in frame).

**removeItemFromInventory** (itemName : *required string*) : *boolean*<br/>
Removes the item `itemName` from the player's inventory.  Returns true if successful, false if not (item not found in inventory).

**win** (message : *optional string*) : *void*<br/>
Ends the game with victory conditions met.  Displays message `message`.