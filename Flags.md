FoxGuard has a list of flags associated with events. Here is a list, along with their identifiers.
Note that when these flags are displayed, they may be stylized a little bit differently than the identifier. However, always use the identifier in commands.

Flags can also have parents. When an event fires, handlers check to see if the flag is defined. If it is not, they then check if their parent is defined, and this continues until a defined flag is found or until the top of the hierarchy is reached. This allows the setting of groups of flags at once. If a flag and its parent are both defined, the child flag takes priority. This way you can disable an entire family of events, but then leave one specific type enabled.

|Identifier|Parent|Description|
|--:|:--|:--|
|root|*parentless*|Fired for all events. Parent of all other flags.|
|block|root|Fired for block events|
|blockplace|block|Fired when a block is placed in the world|
|blockbreak|block|Fired when a block is broken in the world|
|blockmodify|block|Fired when a block changes|
|blockclick|block|Fired when a player clicks a block|
|blockattack|blockclick|Fired when a player left clicks a block|
|blockinteract|blockclick|Fired when a player right clicks a block|
|entityclick|root|Fired when a player clicks an entity|
|entityattack|entityclick|Fired when a player left clicks an entity|
|entityinteract|entityclick|Fired when a player right clicks an entity|
|fluids|block|Fired from any fluid events|
|playerattack|entityattack|Fired when a player left clicks another player (This does not include all PVP!)|
|spawnmob|root|Fired when a mob spawns|
|spawnmobhostile|spawnmob|Fired when a hostile mob spawns|
|spawnmobpassive|spawnmob|Fired when a neutral mob spawns|

Entries with a * exist in code, but are not actually triggered. As such, disabling them will have no effect yet. They will, however, be implemented soon.