# SMF General
A couple of general things about the SMF format.
## Dual Quaternions
SMF stores dual quaternions (referred to as DQs from here on) in an array of 8 elements.

```dq = [xr, yr, zr, wr, xd, yd, zd, wd];```

```identity = [0, 0, 0, 1, 0, 0, 0, 0];```

A DQ contains both a rotation and a translation and the way they are stored in the DQ makes the order rotate followed by translate.

So a node DQ represents: 

* An orientation, given by the real part of the DQ
* A translation to the node location, given indirectly by the dual part of the DQ

For the more visually inclined: 

![What a DQ represents visually](https://www.dropbox.com/s/hwbtjfrrs3dyot5/dq_visually.png?raw=1)

### DQ transform chaining
Nodes are part of a parent-child relationship so this means that a child node is first transformed using its own DQ and then its parent DQ. The order in which transforms are executed is right to left: 
> ```resulting_DQ = parent_DQ * child_DQ;```

This should be read as follows: first rotate using child DQ's rotation, then translation to child location. Next rotate within parent orientation and translate according to parent translation.

_TODO_ clarify this a bit more. Make it visual/visible.
### Transforming points using the `sandwich`
> ```p' = dq * p * dq_conjugate;```

`Sandwich` the point p between dq_conjugate on the right and dq on the left. That's it.