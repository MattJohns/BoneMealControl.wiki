**If the mod is not working properly or custom rules are having no effect check the game's log file which is located in the minecraft 'logs' folder.  Search for 'bonemealcontrol' in the log file and see if there are any error messages.  **

The mod will not notify the player in-game if an error occurs, it only uses the log file.

The [contact page](https://github.com/MattJohns/BonemealControl/wiki/Contact) allows you to submit bug reports and design suggestions.  Try to include the log file if there is a fault because it can make it much easier to track it down in some cases.

If there is a problem with custom rules ensure the JSON syntax is correct.  JSON is very unforgiving if a single comma or bracket is in the wrong place.  In particular note that commas are not allowed on the last element of a list otherwise the entire file will be rejected by the system.  You can use the [online JSON syntax checker](https://jsonlint.com/) which will show if the formatting is correct.

For custom rules some blocks cannot be used as targets such as water.  Additionally you cannot use items as target and fill blocks, they must be actual blocks that can exist in the world.

Blockstate / metadata is not currently supported but will be in future versions.  That will allow you to have custom rules that place fences in certain directions etc..  Currently only the default blockstate is available for each block type.