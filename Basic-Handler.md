The Basic Handler is a standalone handler for protection zones. It is a good starting point for most configurations.
It has its own groups, and allows you to specify separate [flags](./Flags) for them, as well as non-members. All groups are passthrough by default. This handler also has some basic passive event resolution.

Basic Handler has a click-to-edit interface. Use

`/foxguard detail handler <name>`

And hover over the colored text to see what you can do. Some buttons run commands immediately. Others suggest commands and ask you to fill out the last parameter. Still others will suggest a command that is ready to be ran, but still needs confirmation.

## Creation

`/foxguard create handler <name> basic`

Basic Handlers don't use parameters for their creation.

## Modification
Basic Handlers have three [modification](./Commands#foxguard-modify) commands. 

Format: (this bit may not be quite right yet... WIP TBA yadda yadda)

`/foxguard modify handler <name> <arguments...>` where arguments is as below. For example:

`/foxguard modify handler myhandler group member add myfriendusername myotherfriend`

### Group
`group <owner | member> <add | remove | set> [playernames]...`

Modifies the owner and member lists.

### Set
`set <owner | member | default> <flagname> <allow | deny | passthrough | clear>`

Sets a [flag](./Flags) for a specific group. `clear` will remove the flag completely.

### Passive
`passive <allow | deny | passthrough | owner | member | default>`

Controls how events not caused by players are handled. The latter 3 options tell the Basic Handler to handle the event as if it was caused by a player from that group. For example, if it was set to "member", and snow formed on the ground, the Basic Handler would treat the snow formation as if a member had placed it.

## Notes
- The creator of the Basic Handler is automatically added to the owners list.
- Multiple Basic Handlers can be used in conjunction with each other, if desired.
- A low priority Basic Handler can be used to block all actions in an area by default, with other handlers of higher priority allowing specific actions.