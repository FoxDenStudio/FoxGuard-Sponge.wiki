# Making a Protected Spawn Region
Here is a simple way to make a spawn region that only you can modify.
Note that this is one of the many ways that you can go about this task.
This quickstart is meant at getting you familiar with the process of setting up protection for your world and server.

## Making a Region
A Region in FoxGuard is just an area. Any point in a world will either be inside or outside a Region. Regions are only responsible for defining areas of effect, and are not actually responsible for protecting the areas they define. We will start by making a rectangular region around our spawn area.

However, before we can do that, you will need to familiarize yourself with something known as the state buffer.

### The State Buffer
The state buffer is a collection of data tied to each individual user that is used in several of the commands. You add things to the state buffer, which is then used in some commands. This data isn't permanent, and is lost between server restarts, disconnects, and commands. For example, when defining regions, many of the different types of Regions take one or more positions in order to define their boundaries. The Rectangular Region, for example, takes a list of positions and finds the rectangular area that contains all of those positions. The simpler Regions all tend to have this behavior.

To check the contents of your state buffer, use `/foxguard state`

At this point, your state buffer should be empty, because you haven't put anything into it. Let's add a position to it then. Go to a corner of your spawn area, and type `/foxguard position` to add your current position to the state buffer. Now if you type `/foxguard state` again, you'll see that position on the list.

If you want to clear out your state buffer, just type `/foxguard flush`

You can type `/foxguard state` at any time to check your state buffer to make sure that everything is in order.

### Making a Region (Cont.)
Now that you know how to manipulate your state buffer, go ahead and add two points: One at each corner of your spawn area. Alternatively, you move around the perimeter of the spawn area and keep adding points. Just remember that the resulting Rectangular Region will contain ALL of those points.