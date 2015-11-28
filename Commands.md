Here are the commands in this plugin.

## Table of Contents
1. [About](#foxguard-about)
2. [State](#foxguard-state)
3. [Add](#foxguard-add)
4. [Position](#foxguard-position)
5. [Subtract](#foxguard-subtract)
6. [Flush](#foxguard-flush)
7. [List](#foxguard-list)
8. [Detail](#foxguard-detail)
9. [Create](#foxguard-create)

## /foxguard about
**`/foxguard about`**

Returns info about this plugin. If you cannot figure out this command and the laws of physics no longer apply in the future, God help you.

## /foxguard state
**`/foxguard state`**

Displays the current contents of your state buffer.

## /foxguard add
**`/foxguard add <region [w:<worldname>] | flagset> <name>`**

Adds a Region or FlagSet to your state buffer.

`/foxguard add region hello` - Adds Region "hello" from current world.

`/foxguard add flagset hi` - Adds FlagSet "hi".

`/foxguard add region w:DIM-1 rawr` - Adds Region "rawr" from world "DIM-1".

## /foxguard position
**`/foxguard position [<x> <y> <z>]`** or

**`/foxguard add position [<x> <y> <z>]`**

Adds a position to your state buffer. If no parameters are specified, then your current position is used. You can optionally specify exact or relative coordinates. Syntax is the same as that of default Minecraft.

`/foxguard position` - Adds your current position.

`/foxguard position 0 0 0` - Adds the origin.

`/foxguard position ~ ~10 ~` - Adds a position 10 blocks above you.

## /foxguard subtract
**`/foxguard subtract <region [w:<world>] | flagset | position> < <name> | <index> >`**

Removes a Region, FlagSet, or position from your state buffer. Regions and FlagSets are removed by name or index, positions by index only. Indexes start at 1. The world flag is ignored if an index is specified.

`/foxguard subtract region hello` - Removes the Region in current world of name "hello" from the state buffer.

`/foxguard subtract region w:DIM-1 hellotoo` - Removes the Region in world "DIM-1" of name "hellotoo" from the state buffer.

`/foxguard subtract flagset 2` - Removes the second FlagSet in the state buffer from the buffer.

`/foxguard subtract position 5` - Removes the fifth position in the state buffer from the buffer.

## /foxguard flush
**`/foxguard flush [regions] [flagsets] [positions]`**

Clears your state buffer. If no parameters are specified, all parts are cleared. You can optionally specify which parts to clear or keep.

`/foxguard flush` - Clears out all fields.

`/foxguard flush positions` - Clears out positions.

`/foxguard flush regions flagsets` - Clears out Regions and FlagSets.

## /foxguard list
**`/foxguard list <regions [w:<world>] | flagsets>`**

Lists Regions or FlagSets on the server. If no world is specified, the Regions from all of the worlds are listed.

## /foxguard detail
**`/foxguard detail <region [w:<worldname>] | flagset> <name> [args...]`**

Shows detailed information about a Region or FlagSet. World defaults to current world. This command can take optional arguments at the end, which are passed on to the Region or FlagSet. Some may use these arguments to filter or return specific information.

`/foxguard detail flagset hello` - Show detailed information about FlagSet "hello".

`/foxguard detail region w:DIM-1 hi a few args` - Show detailed information about Region "hi" in world "DIM-1" with the query "a few args".

## /foxguard create
**`/foxguard create <region [w:<world>] | flagset> <name> [priority] <type> [args...]`**

Creates a new Region or FlagSet. Names must be alphanumeric (including underscores and dollar signs) and must not begin with a number. Underscores and dollar signs are allowed as a first character, but that is generally reserved for internal use. Type corresponds to the type of Region or FlagSet you want to create, and each type may take different parameters. Your state buffer is also used in the creation of Regions and FlagSets. Regions often take position lists in their construction, and some Objects can be constructed from other objects. Refer to the documentation of the type of object you are creating for more information.

`/foxguard create region w:DIM1 hello rectangular -20 -20 20 20` - Creates a Rectangular Region of name "hello" in world "DIM1" and passes on the arguments "-20 -20 20 20" to it.

`/foxguard create flagset heythere 5 simple` - Creates a Simple FlagSet of name "heythere" with priority 5.