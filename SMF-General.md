# SMF General
A couple of general things about the SMF format.
## Dual Quaternions
> __Note__ For a mathematical background on the formulas used on this page see the paper [A Beginners Guide to Dual-Quaternions](https://borodust.org/public/shared/beginner_dual_quats.pdf).

SMF stores dual quaternions (referred to as DQs from here on) in an array of 8 elements.

The first 4 elements contain the real part, the next 4 elements contain the dual part. SMF stores quaternion components in the order x, y, z, w.

```dq = [xr, yr, zr, wr, xd, yd, zd, wd];```

```identity = [0, 0, 0, 1, 0, 0, 0, 0];```

A DQ contains both a rotation and a translation and the way they are stored in the DQ makes the order rotate followed by translate.
> ```qr = [nx*sin(angle/2), ny*sin(angle/2), yz*sin(angle/2), cos(angle/2), 0, 0, 0, 0];  // Pure rotation DQ```

> ```qt = [0, 0, 0, 1, tx/2, ty/2, tz/2, 0];  // Pure translation DQ```

> ```q = qt * qr;```

So a node DQ represents: 

* An orientation, given by the real part of the DQ
* A translation to the node location, given indirectly by the dual part of the DQ

For the more visually inclined: 

![What a DQ represents visually](https://www.dropbox.com/s/hwbtjfrrs3dyot5/dq_visually.png?raw=1)
### Why not just use a quaternion + translation vector?
Dual quaternions have a couple of interesting mathematical properties that make them very suitable for transformations.
TODO: detail this part a bit.

### Common DQs
> __Note__ All these DQs are represented in SMF's format, i.e. [x, y, z, w]
#### Identity
> ```[0, 0, 0, 1, 0, 0, 0, 0]```
#### X axis
> ```[0, 0, 0, 1, .5, 0, 0, 0]```
#### Y axis
> ```[0, 0, 0, 1, 0, .5, 0, 0]```
#### Z axis
> ```[0, 0, 0, 1, 0, 0, .5, 0]```
### DQ transform chaining
![Chaining transforms, world and local DQs](https://user-images.githubusercontent.com/24955219/88925771-493d9280-d275-11ea-86d9-98dca09439e3.png)

Nodes are part of a parent-child relationship so this means that a child node is first transformed using its own DQ and then its parent DQ. The order in which transforms are executed is right to left: 
> ```resulting_DQ = parent_DQ * child_DQ;```

This should be read as follows: first rotate using child DQ's rotation, then translation to child location. Next rotate within parent orientation and translate according to parent translation.

_TODO_ clarify this a bit more. Make it visual/visible.
### Transforming points using the `sandwich`
> ```p' = dq * p * dq_conjugate;```

`Sandwich` the point p between dq_conjugate on the right and dq on the left. That's it.
### Bone hierarchies
If we consider each DQ to represent a rotation followed by a translation then we have a clean way to represent parent-child transformations.
Let's say we have one parent node and one child node. The child's DQ is dq1 = dq1.t * dq1.r (i.e. first rotate then translate) and the parent's DQ is dq2 = dq2.t * dq2.r (again, first rotate then translate).
Then the resulting transform becomes: 
> ```dqr = dq2 * dq1 = dq2.t * dq2.r * dq1.t * dq1.r```

When this is read from right to left it is clear which transformations occur and in what order.
dq1 is the child node's local DQ. dqr is the child node's world DQ. dq2 is the parent node's local DQ and also its world DQ.

## Skinning
### Transform formulas
> ```
> vec3 anim_rotate(vec3 v)
> {
> 	return v + 2. * cross(blendReal.xyz, cross(blendReal.xyz, v) + blendReal.w * v);
> }
> vec3 anim_transform(vec3 v)
> {
> 	return anim_rotate(v) + blendTranslation;
> }
> ```
Notice the rotate first, then translate.
Skinning is done using up to 4 bone weights.

The position is transformed by this formula.
The normal is only rotated, to avoid issues that can occur because of non-uniform scaling as described in this article on [The Normal Matrix](https://www.lighthouse3d.com/tutorials/glsl-12-tutorial/the-normal-matrix/).

See the script ```mbuff_autoskin``` for an example on how the skinning's done by SMF.

## Samples
Samples contain the bone DQs at a given time in the animation.
They are sent to the shader directly via the `u_boneDQ` uniform.

## Animating


# Data Structures
## Animation Rig
NodeList: a list of animation nodes

BindMap: Indicates for each node whether it is a bone and how it is bound to the shader (only bones are sent to the shader)

BoneNum: Number of bones

## Animation Node
Name

WorldDQ

LocalDQ

WorldDQConjugate

LocalDQConjugate

Parent

Children

Descendants

IsBone

Length

PrimaryAxis

Locked

LockedPos

Num


## Animation
### The keyframe grid
| Keyframe index| 0                   | 1    |
| ------------- | ------------------- | ---- |
| Keyframe time | 0                   | .25  |
| Keyframe data | \[ \[0, 0, 0, 1, 0, 0, 0, 0 \], \[ \[0, 0, 0, 1, 0, 0, 0, 0 \], \[ \[0, 0, 0, 1, 0, 0, 0, 0 \] \] | \[ \[0, 0, 0, 1, 0, 0, 0, 0 \], \[ \[0, 0, 0, 1, 0, 0, 0, 0 \], \[ \[0, 0, 0, 1, 0, 0, 0, 0 \] \] |
| Info          | Keyframe at time 0, 3 node DQs, each set to the identity DQ (no change in transform)| Keyframe at time .25, 3 node DQs, each set to the identity DQ (no change in transform) |

The number of items in the keyframe data array equals the number of nodes. Each array holds one value per node.

## Indirect modification of array values
smf_dq_normalize(smf_dq_create_from_matrix(nodeM, nodeDQ));

The above line is a good example.
The way it works is a lot like operator chaining in e.g. C/C++.
The second argument to smf_dq_create_from_matrix, here nodeDQ, is the DQ to store the result in.
It is the _reference_ to nodeDQ that is returned, making it possible to immediately call smf_dq_normalize on it.

A good introduction to dual quaternions can be found at http://web.cs.iastate.edu/~cs577/handouts/dual-quaternion.pdf and at  https://borodust.org/public/shared/beginner_dual_quats.pdf

There are three possible definitions for the conjugate of a dual quaternion. The second one is the one used by SMF.