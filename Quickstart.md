# Making a Protected Spawn Region
Here is a simple way to make a spawn region that only you can modify.
Note that this is one of the many ways that you can go about this task.
This quickstart is meant at getting you familiar with the process of setting up protection for your world and server.

## Overview

In order to make all this work, you need to:

1. Create a Region.
2. Create and configure a Handler.
3. Link the Region and Handler together.

If that doesn't make any sense, read on.

## The State Buffer
Before you can start, you need to familiarize yourself with something known as the state buffer.
The state buffer is a collection of data tied to each individual user that is used in several of the commands. You add things to the state buffer, which is then used in some commands. This data isn't permanent, and is lost between server restarts, disconnects, and commands. For example, when defining regions, many of the different types of Regions take one or more positions in order to define their boundaries. The Rectangular Region, for example, takes a list of positions and finds the rectangular area that contains all of those positions. The simpler Regions all tend to have this behavior.

To check the contents of your state buffer, use 

**`/foxguard state`**

At this point, your state buffer should be empty, because you haven't put anything into it. Let's add a position to it then. Go to a corner of your spawn area, and type 

**`/foxguard position`** 

to add your current position to the state buffer. Now if you type 

**`/foxguard state`** 

again, you'll see that position on the list.

If you want to clear out your state buffer, just type 

**`/foxguard flush`**

Remember, you can type 

**`/foxguard state`** 

at any time to check your state buffer to make sure that everything is in order.
## Making a Region
A Region in FoxGuard is just an area. Any point in a world will either be inside or outside a Region. Regions are only responsible for defining areas of effect, and are not actually responsible for protecting the areas they define. We will start by making a rectangular region around our spawn area. A Rectangular Region is a two-dimensional Region that extends vertically all the way to the top and bottom of the world. It tends to be a very simple and effective Region for use in spawn areas.

Go ahead and add two points: One at each corner of your spawn area. Alternatively, you can move around the perimeter of your spawn area and keep adding points. Just remember that the resulting Rectangular Region will contain ALL of those points.

If you accidentally add a point you didn't mean to, you can remove it. Type 

**`/foxguard subtract position`** 

to remove the last position from your state buffer or use 

**`/foxguard subtract position <index>`** 

to remove a specific entry. Indexes start at 1.

Once you have all your points in your state buffer and have made sure they are correct, it's time to actually create a Region.

Type 

**`/foxguard create region <regionname> rectangular`**

This makes a new Region with a name you specify (Names must be alphanumeric and they must not start with a number. They are also made lowercase automatically.) of type `rectangular`. It also places it in the current world.

You can type 

**`/foxguard list regions`** 

to see the list of current regions. You should see a couple Global Regions highlighted in yellow along with the Region you just made.

> A quick note on Global Regions. These are default regions that cover the entire world they belong to. They cannot be deleted or renamed, but can be otherwise used like normal Regions.

You can also type 

**`/foxguard detail region <regionname>`** 

to see detailed information on a certain region. Go ahead and try it on the Region you just made. If the output looks good, then it's time to move onto the next step!

## Making a Handler
Now that we have made a Region, we need to control what happens in the Region. As pointed out earlier, Regions do nothing to actually control the areas that they describe. To do that, we use Handlers. Handlers are objects that respond in some way to events without being concerned as to where they actually happen. (Some specialized Handlers can be location sensitive, but we won't be using them in this tutorial.) The Handler we will be using in this tutorial will cancel or allow an event. 

In other words, Handlers, similar to Regions, cannot function on their own.

When Handlers handle events, they can respond with either `allow`, `deny`, or `passthrough`. This will be explained a little bit more later.

We will be using the Simple Handler for this tutorial. It is a general purpose Handler and good for many things.

There generally isn't any special preparation before creating a Handler, so go ahead and type 

**`/foxguard create handler <handlername> simple`**

This makes a new Handler of type `simple` with the name you specify. It also assigns it a priority of 0. Handlers are not tied to any particular world. This makes them usable across several worlds.

>Note on Priorities. When more than one Handler is notified of an event, they may not always give the same response. This is where priorities come in. A Handler of a higher priority ALWAYS overrides a Handler of a lower priority. If they are the same priority, a config option specifies which takes precedence. By default "DENY" has priority over "ALLOW." A Handler may, however, abstain from making a decision (Letting the event "passthrough"). If all the Handlers at a priority level ignore the event and let it passthrough, then the lower Handlers are queried. If all Handlers passthrough. The Global Handler decides the result.

If you type 

**`/foxguard list handlers`** 

you can check to make sure that it was successfully made.

Type 

**`/foxguard detail handler <handlername>`** 

to get details on the handler. You will also notice that your username will be on the owners list. By default, Events caused by owners will be allowed, events caused by members will passthrough, and events caused by everyone else will be denied. If you are both an owner and a member, the permissions from the owners group will be used.

To add someone to the a group, type 

**`/foxguard modify handler <handlername> groups <owners | members> add [usernames]...`**

To remove someone, type 

**`/foxguard modify handler <handlername> groups <owners | members> remove [usernames]...`**

Now you've set up a Handler to control what should happen in your spawn area, but it still doesn't work yet.

## Linking Regions and Handlers
This is where most of magic happens. It should be pretty obvious now that Regions and Handlers compliment each other. You may have also noticed the "Linked Handlers" section when you typed 

**`/foxguard detail region <regionname>`**.

Essentially, you link Regions to Handlers to make them work.

Regions can be linked to multiple Handlers and multiple Regions can be linked to the same Handler. Here's a breakdown of how it all works together.

When an event happens, it happens inside one or more Regions. These Regions are then used to make a list of all Handlers that should be concerned about this event. It does this by looking at the linked Handlers of every Region, ignoring any duplicates. It then goes through this list of Handlers starting at the highest priority and working downward. The first priority level which evaluates to something other than `passthrough` determines the result of the event.

So in order to protect our spawn area, we need to link the spawn Region to the handler we made.

There are two ways of doing this.

#### The One-liner
**`/foxguard link <regionname> <handlername>`**

#### The Longer Way
This method makes use of the state buffer.

**`/foxguard add region <regionname>`**

**`/foxguard add handler <handlername>`**

**`/foxguard link`**

This method is useful because it allows you to link multiple Regions to multiple Handlers all at once.
For example if you have 3 Handlers that you want to apply to 3 different Regions, you could just add all of them to the state buffer and use 

**`/foxguard link`**

to link all of them at once.

## Wrapping Up
Go to your spawn area and test to make sure the protection works. Once you've done that, type 

**`/foxguard save`** 

to save your configuration. FoxGuard stores its configuration in the world folders under the "foxguard" directory. Each file is an H2 Database file, in case you want to look inside of them.

## Going Beyond
Yay! You have a working spawn protection!

As this wiki expands, take a look at the other features available in this plugin.
Also feel free to type 

**`/foxguard help`** 

to see the full list of commands and 

**`/foxguard help <command>`** 

for help on a specific command.

Have fun!