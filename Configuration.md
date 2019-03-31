**Once the mod is run for the first time a default configuration file is created in the Minecraft 'config' folder.  There you will find the following settings that allow you to enable or disable bonemeal for various blocks.**

The configuration can be modified and reloaded in-game using the [console commands](https://github.com/MattJohns/BoneMealControl/wiki/Console-Commands).

***

## Vanilla Blocks

`PlantEnable`

Enable bone meal on farmland plants.

_Default: false_

***

`SaplingEnable`

Enable bone meal on saplings.

_Default: false_

***

`GrassEnable`

Enable bone meal on grass blocks.

_Default: true_

***

`FlowerEnable`

Enable bone meal on flowers and tall grass.

_Default: true_

***

`MushroomEnable`

Enable bone meal on mushrooms.

_Default: true_

***

`CocoaEnable`

Enable bone meal on cocoa.

_Default: true_

***

## Custom Bone Meal Types

`CactusEnable`

Enable bone meal on cactus.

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

Enable bone meal on sugarcane.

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

Enable bone meal on nether wart.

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

Enable bone meal on melon and pumpkin stems to grow the stem itself (as in vanilla).

_Default: true_

***

`MelonBlockEnable`

Force melon and pumpkin blocks to grow when applied to a mature stem.

_Default: false_

***

`MelonBlockChance`

Chance of a melon block growing in response to bone meal on the stem.  Note that the number of surrounding dirt patches also affects the chance.

_Default: 0.5, Between 0.0 and 1.0_

***

`VineEnable`

Enable bone meal on vines.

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

`JungleLogEnable`

Enable bone meal on jungle logs to create cocoa.

_Default: false_

***

`JungleLogChance`

Chance of a cocoa growing in response to bone meal on the log.  The chance is affected by the number of surrounding air blocks.

_Default: 0.5, Between 0.0 and 1.0_

***

`JungleLeafEnable`

Enable bone meal on jungle leaves to create vines.

_Default: false_

***

`JungleLeafChance`

Chance of a vine growing in response to bone meal on the leaf.  The chance is affected by the number of surrounding air blocks.

_Default: 0.5, Between 0.0 and 1.0_

***

`ChorusFlowerEnable`

Enable bone meal on chorus flowers.

_Default: false_

***

`ChorusFlowerUpdateChance`

The chance a chorus flower will perform an update when bone meal is applied.

_Default: 0.5, Between 0.0 and 1.0_

***

`CustomFillFilename`

JSON file that contains any custom bone meal transformations.  See [custom rules](https://github.com/MattJohns/BonemealControl/wiki/Custom-Rules) for format.  File should exist in main Minecraft configuration directory but you can also reference a sub-folder.

_Default: [empty]_

***

## Animals

`ZombieEnable`

Enable bone meal on baby zombies.

_Default: false_

***

`ZombieAdultChance`

The chance a baby zombie will become an adult when bone meal is applied.

_Default: 0.25, Between 0.0 and 1.0_

***

`AnimalEnable`

Enable bone meal on baby animals.

_Default: false_

***

`AnimalAgeIncrement`

Fixed number of seconds to add the animal's age for each bone meal application

_Default: 20, Between 0 and 1000_

***

`AnimalAgeRandomIncrement`

Random number of seconds to add the animal's age.  This is added to the fixed increment above.

_Default: 200, Between 0 and 1000_

***

## General

`ShowDisableMessageVanilla`

Display a message for the player if they attempt to use bone meal when it's disabled.  Only for vanilla bone meal usage such as saplings.

_Default: false_
