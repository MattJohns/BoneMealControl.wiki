Once the mod is run for the first time a default configuration file is created in the Minecraft 'config' folder.  There you will find the following settings that allow you to enable or disable bonemeal for various blocks.

***

`PlantEnable`

Enable bonemeal on farmland plants.

_Default: false_

***

`SaplingEnable`

Enable bonemeal on saplings.

_Default: false_

***

`GrassEnable`

Enable bonemeal on grass blocks.

_Default: true_

***

`FlowerEnable`

Enable bonemeal on flowers and tall grass.

_Default: true_

***

`MushroomEnable`

Enable bonemeal on mushrooms.

_Default: true_

***

`CocoaEnable`

Enable bonemeal on cocoa.

_Default: true_

***

`CactusEnable`

Enable bonemeal on cactus.

_Default: false_

***

`CactusAgeIncrement`

Fixed amount to add to the cactus age.  The top block of a cactus has an age between 0 and 15.  When it reaches 16 a new block is grown.

_Default: 1, Between 0 and 16_

***

`CactusAgeRandomIncrement`

Random amount to add to the cactus age.  This is added to the fixed increment above and capped at 16 (i.e. a full block of growth).

_Default: 8, Between 0 and 16_

***

`ReedEnable`

Enable bonemeal on sugarcane.

_Default: false_

***

`ReedAgeIncrement`

Fixed amount to add to the sugar cane age.  Works the same as cactus.

_Default: 1, Between 0 and 16_

***

`ReedAgeRandomIncrement`

Random amount to add to the sugar cane age.  This is added to the fixed increment above and capped at 16 (i.e. a full block of growth).

_Default: 8, Between 0 and 16_

***

`WartEnable`

Enable bonemeal on nether wart.

_Default: false_

***

`WartAgeIncrement`

Fixed amount to add to the nether wart age.  Nether wart has an age between 0 and 3 where 3 is fully grown.

_Default: 1, Between 0 and 3_

***

`WartAgeRandomIncrement`

Random amount to add to the nether wart age.  This is added to the fixed increment above.

_Default: 1, Between 0 and 3_

***

`MelonEnable`

Enable bonemeal on melon and pumpkin stems to grow the stem itself (as in vanilla).

_Default: true_

***

`MelonBlockEnable`

Force melon and pumpkin blocks to grow when applied to a mature stem.

_Default: false_

***

`MelonBlockChance`

Chance of a melon block growing in response to bonemeal on the stem.  Note that the number of surrounding dirt patches also affects the chance.

_Default: 0.5, Between 0.0 and 1.0_

***

`CustomFillFilename`

JSON file that contains any custom bonemeal tranformations.  See [custom rules](https://github.com/MattJohns/BonemealControl/wiki/Custom-Rules) for format.  File should exist in main Minecraft configuration directory but you can also reference a subfolder.

_Default: [empty]_

***

`VineEnable`

Enable bonemeal on vines.

_Default: false_

***

`VineUpdateIncrement`

Fixed amount of updates to grow the vine.  Each update has around 50% chance of growing a new vine but the rules are complicated so check the [Minecraft wiki](https://minecraft.gamepedia.com/Vines#Growth) for details.

_Default: 3, Between 0 and 128_

***

`VineUpdateRandomIncrement`

Random amount of updates for the vine.  This is added to the fixed increment above.

_Default: 5, Between 0 and 128_

***

`ChorusFlowerEnable`

Enable bonemeal on chorus flowers.

_Default: false_

***

`ChorusFlowerUpdateChance`

The chance a chorus flower will perform an update when bonemeal is applied.

_Default: 0.5, Between 0.0 and 1.0_

***