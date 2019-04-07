## Overview

Custom rules allow you specify not only the block but also the different ways that block can exist in the game.  For example a furnace can point in any direction.  Minecraft represents this using **block states**.

Older versions of Minecraft did not use block states.  Instead they had a system called 'metadata' which stored block state information as a single number.

You can find a full list of valid block states on the [Minecraft Wiki](https://minecraft.gamepedia.com/Block_states).  An easier way to check block states is simply pressing F3 in-game:

![Block state](https://raw.githubusercontent.com/MattJohns/BoneMealControl/master/image/BlockState.png)

In the image above you can see the furnace's block state on the right of the screen `facing:south`.  It's possible for blocks to have more than one state.  For example a piston has both a direction and state that says whether it is extended or retracted.

## Syntax

Block states are specified by a name and a value with a colon separating them.  Multiple states are separated by a comma.  So in the case of a piston the format would be `facing:east, extended:true`.

Note there are no quotes or brackets needed around individual values.  Just name:value, name:value etc..  However the entire block state should be enclosed in double quotes in the custom rules file, like all other JSON text elements.

## Target block state

The target block is the one you wish to apply bone meal on.  The block state specifies which blocks are valid targets.

If you want to your custom rule to only work with podzol and not dirt you would use `"targetBlockState": "variant:podzol"`.  If the block state is left empty then it will apply to both dirt and podzol.

The target block state is effectively the criteria you wish to match for the target block.

## Fill block state

The fill block is used to replace the target block when bone meal is applied.  If block state is left empty then the default block state is used.  In the case of dirt blocks the default is `variant:dirt` so dirt will be placed, not podzol.

Just as above, if you wanted to replace something with podzol you would specify it with the block state `"fillBlockState": "variant:podzol"`.

Note that some block states are only valid under certain conditions.  Even though dirt has a block state property `snowy=true`, it will be placed in the world as normal dirt unless there is a snow layer on in the space above it.  Fences are similar in that their block states are determined by the neighboring fence connections.  It's not possible to force it to be a certain state.