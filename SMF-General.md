# SMF General
A couple of general things about the SMF format.
## Dual Quaternions
SMF stores dual quaternions (referred to as DQs from here on) in an array of 8 elements.

```dq = [xr, yr, zr, wr, xd, yd, zd, wd];```

```identity = [0, 0, 0, 1, 0, 0, 0, 0];```

A DQ contains both a rotation and a translation and the way they are stored in the DQ makes the order rotate followed by translate.

So a node DQ represents: 

* An orientation, given by the real quaternion
* A translation to the node location, given indirectly by the dual quaternion

For the more visually inclined: 

