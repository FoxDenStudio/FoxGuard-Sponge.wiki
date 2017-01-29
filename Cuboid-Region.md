The Cuboid Region is a three dimensional Region in the shape of a rectangular prism, or cuboid.

## Creation
`/foxguard create worldregion <name> cuboid [<x> <y> <z>]...`

This is how Cuboid Regions are made.

1. All the positions in the state buffer are copied to a list.
2. The creation arguments are parsed in sets of three. Every three numbers corresponds to a point (X, Y, Z). These points are then added to the list as well.
3. All the points on the list are used to compute the dimensions and position of the region. The region will be the smallest cuboid region that still contains all of the points.

## Modification
Cuboid Regions cannot currently be modified.

## Notes
- It is possible to use a Cuboid Region to cover a single block. Just use only one point.