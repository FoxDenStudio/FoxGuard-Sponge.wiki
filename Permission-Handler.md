# IMPORTANT NOTE: The Permission Handler is discontinued, and will only function with FoxGuard versions prior to 0.19.

The Permission Handler is the most straightforward Handler in this plugin. It simply checks for flags as permissions. Events without a player cause are ignored.

You need a permission manager in order to make use of this Handler. It does nothing on its own.

The format for permissions is:

`foxguard.handler.<handlername>.<flagname>.<allow/pass/deny>`

Where:
- `handlername` is the name of the Permission Handler.
- `flagname` is the name of the flag being tested for.
- `allow/pass/deny` is whether to allow, deny, or let the flag passthrough.

The `allow` permission is checked first, for ease of use sake. That way just giving them the flag as a permission allows that flag if the permissions manager supports child permission inheritance. Basically `foxguard.handler.name.flag.allow` = `foxguard.handler.name.flag`.

So if the Permission Handler was called "perm" and a player punched a cow, the Handler would first check if they had the permission `foxguard.handler.perm.entityattack.allow`. If they have it, the Handler returns `allow`, otherwise the Permission Handler next checks if they have the `deny` permission. If they have it, the Handler returns `deny`. If they have neither, it then checks if they have the `pass` permission. If they have it, the flag passes through. If they don't have any of the three permissions, it then repeats the last three steps using the parent flag (`entityclick`), recursing up the hierarchy. If they don't have ANY permissions, the Permission Handler returns `passthrough`

## Creation

`/foxguard create handler <name> permission`

Permission Handlers don't use parameters for their creation.

## Modification
Permission Handlers cannot be modified, as they have no configurable parameters.

## Notes
- The name of the Handler is used as part of the permission string, which means two Permission Handlers don't check the same permissions. You can use this to require different permissions for different regions.
- Permission Handlers will return `passthrough` by default, instead of `deny`. To make the default behavior `deny`, you can use another handler with a lower priority or give players the `foxguard.handler.<name>.root.deny` permission. You can then proceed to set individual permissions to `allow`.
- A similar effect can be achieved by giving everyone `root.deny` by default, and then granting permissions as normal.