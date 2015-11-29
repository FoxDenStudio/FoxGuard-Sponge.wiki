FoxGuard has a list of flags associated with events. Here is a list, along with their identifiers.
Note that when these flags are displayed, they may be stylized a little bit differently than the identifier. However, always use the identifier in commands.

|Identifier|Description|
|--:|:--|
|blockplace|Fired when a block is placed in the world|
|blockbreak|Fired when a block is broken in the world|
|blockmodify|Fired when a block changes|
|*blockattack|Fired when a player left clicks a block|
|*blockinteract|Fired when a player right clicks a block|
|*entityattack|Fired when a player left clicks an entity|
|*entityinteract|Fired when a player right clicks an entity|
|fluids|Fired from any fluid events|
|spawnmobhostile|Fired when a hostile mob spawns|
|spawnmobpassive|Fired when a neutral mob spawns|

Entries with a * exist in code, but are not actually triggered yet. As such, disabling them will have no effect yet. They will however, be implemented soon.