Here are the commands in this plugin.

### About
**`/foxguard about`**

Returns info about this plugin. If you find yourself in a position in which you cannot figure out this command, God help you.

### State
**`/foxguard state`**

Displays the current contents of your state buffer.

### Add
**`/foxguard add <region [w:<worldname>] | flagset> <name>`**

Adds a Region or FlagSet to your state buffer.

`/foxguard add region hello` - Adds Region "hello" from current world.

`/foxguard add flagset hi` - Adds FlagSet "hi".

`/foxguard add region w:DIM-1 rawr` - Adds Region "rawr" from world "DIM-1".

### Position
**`/foxguard position [<x> <y> <z>]`** or

**`/foxguard add position [<x> <y> <z>]`**

Adds a position to your state buffer. If no parameters are specified, then your current position is used. You can optionally specify exact or relative coordinates. Syntax is the same as that of default Minecraft.

`/foxguard position` - Adds your current position.

`/foxguard position 0 0 0` - Adds the origin.

`/foxguard position ~ ~10 ~` - Adds a position 10 blocks above you.

### Subtract
**`/foxguard subtract <region [w:<world>] | flagset | position> < <name> | <index> >`**

Removes a Region, FlagSet, or position from your state buffer. Regions and FlagSets are removed by name or index, positions by index only. Indexes start at 1. The world flag is ignored if an index is specified.

`/foxguard subtract region hello` - Removes the Region in current world of name "hello" from the state buffer.

`/foxguard subtract region w:DIM-1 hellotoo` - Removes the Region in world "DIM-1" of name "hellotoo" from the state buffer.

`/foxguard subtract flagset 2` - Removes the second FlagSet in the state buffer from the buffer.

`/foxguard subtract position 5` - Removes the fifth position in the state buffer from the buffer.

### Flush
**`/foxguard flush [regions] [flagsets] [positions]`**

Clears your state buffer. If no parameters are specified, all parts are cleared. You can optionally specify which parts to clear or keep.

`/foxguard flush` - Clears out all fields.

`/foxguard flush positions` - Clears out positions.

`/foxguard flush regions flagsets` - Clears out Regions and FlagSets.

