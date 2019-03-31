**It's possible to define your own rules for bone meal transformations.  You can specify the type of blocks produced, a radius for the bone meal effect and whether the new blocks should sit on the surface of the old blocks or fully replace them.**

You'll need an additional configuration file in JSON format (as outlined below).  The file can be any name and should sit in the Minecraft config folder.  Enter the name of your JSON file in the `CustomFillFilename` field of the mod's configuration file (no quotes needed).

***

## Fields

* `description` is not used by the mod, it is just for your own file documentation.
* `targetBlockName` is the block you wish to use bone meal on and replace.  Make sure the mod prefix is included or `minecraft:` if it's a vanilla block.
* `targetBlockStateText` specifies which block state required for the target to be considered valid.  For example dirt and podzol are both called "minecraft:dirt", so you can use this field to specify you only want the podzol variant.  In that case you'd enter `variant:podzol`.  See [Block States](https://github.com/MattJohns/BoneMealControl/wiki/Block-States) for a full details of this field.
* `fillBlockName` replaces the original block.
* `fillBlockStateText` adds [block states](https://github.com/MattJohns/BoneMealControl/wiki/Block-States) to the fill block.
* `radius` defines the area that will be affected by the bone meal.  Only blocks of the target type are included.  This is a decimal length from the center of the surrounding blocks to the center of the target block.
* `chance` sets the odds of a block being converted by the bone meal.  It is specified as a decimal between 0.0 and 1.0.  When `radius` is used, `chance` will be applied separately for each block in the area.
* `centerIsAlwaysFill` forces the target block to always get replaced, regardless of chance.  It is similar to vanilla bone meal on grass where the block you are pointing at always has tall grass or a flower grow on it.
* `surfaceIsFill` places it on the surface of the target block rather than replaces it.  For example if you want mushrooms to grow on mycelium you would use this option.  The block is not placed if there is anything in the way.
* `aboveIsRequireTransparent` only places the block if there is a transparent block above it.  If there is a solid block directly above the target then it doesn't get replaced.  When `surfaceIsFill` is used then it has to be transparent 2 blocks above the target instead of 1.
* `aboveIsRequireAir` same as `aboveIsRequireTransparent` except it only places the block if there is air above the target.

***

This is an example file that turns dirt into grass:

    {
    	"list":
    	[
    		{
    			"description": "Turn dirt into grass",
    			"targetBlockName": "minecraft:dirt",
    			"targetBlockStateText": "",
    			"fillBlockName": "minecraft:grass",
    			"fillBlockStateText": "",
    			"radius": 1.0,
    			"chance": 1.0,
    			"centerIsAlwaysFill": false,
    			"surfaceIsFill": false,
    			"aboveIsRequireTransparent": true,
    			"aboveIsRequireAir": false
    		}	
    	]
    }

***

This example grows mushrooms on mycelium.  It shows an example where multiple rules are used for a target block.  It effectively does 2 passes, the first for red mushrooms then the 2nd pass for brown mushrooms.

    {
    	"list":
    	[
    		{
    			"description": "Grow red mushrooms on mycelium",
    			"targetBlockName": "minecraft:mycelium",
    			"targetBlockStateText": "",
    			"fillBlockName": "minecraft:red_mushroom",
    			"fillBlockStateText": "",
    			"radius": 3.0,
    			"chance": 0.1,
    			"centerIsAlwaysFill": false,
    			"surfaceIsFill": true,
    			"aboveIsRequireTransparent": false,
    			"aboveIsRequireAir": false
    		},
    		{
    			"description": "Grow brown mushrooms on mycelium",
    			"targetBlockName": "minecraft:mycelium",
    			"targetBlockStateText": "",
    			"fillBlockName": "minecraft:brown_mushroom",
    			"fillBlockStateText": "",
    			"radius": 3.0,
    			"chance": 0.1,
    			"centerIsAlwaysFill": false,
    			"surfaceIsFill": true,
    			"aboveIsRequireTransparent": false,
    			"aboveIsRequireAir": false
    		}
    	]
    }


***

Grow lily pads on water:

    {
    	"list":
    	[
    		{
    			"description": "Lily pads",
    			"targetBlockName": "minecraft:water",
    			"targetBlockStateText": "",
    			"fillBlockName": "minecraft:waterlily",
    			"fillBlockStateText": "",
    			"radius": 3.0,
    			"chance": 0.1,
    			"centerIsAlwaysFill": false,
    			"surfaceIsFill": true,
    			"aboveIsRequireTransparent": false,
    			"aboveIsRequireAir": true
    		}	
    	]
    }

***

This example shows the use of block states.  The target block is restricted to podzol only rather than normal dirt.  The fill block is a spruce sapling rather than a normal oak sapling.  It also has a growth stage of 1 rather than the default of 0.

    {
    	"list": [
    		{
    			"description": "Spruce on podzol",
    			"targetBlockName": "minecraft:dirt",
    			"targetBlockStateText": "variant:podzol",
    			"fillBlockName": "minecraft:sapling",
    			"fillBlockStateText": "stage:1, variant:spruce",
    			"radius": 1,
    			"chance": 1.0,
    			"centerIsAlwaysFill": true,
    			"surfaceIsFill": true,
    			"aboveIsRequireTransparent": true,
    			"aboveIsRequireAir": false
    		}
    	]
    }
***

[Download example configuration](https://github.com/MattJohns/BoneMealControl/tree/master/example%20configuration)
