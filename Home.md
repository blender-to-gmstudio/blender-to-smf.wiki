Welcome to the Blender to SMF wiki!

This wiki will attempt to document the [SMF animation format](https://forum.yoyogames.com/index.php?threads/smf-3d-skeletal-animation-new-version-available.19806/#post-125371) for GameMaker:Studio and the way it is mapped to Blender.

Important things:
* nodes vs bones
* format differences (v6, v7, ...)

## Supported rigs
There are a few things to keep in mind when exporting to SMF. Not all rigs that you make in Blender are supported.
### Disconnected bones
Rigs that contain disconnected bones cannot be exported to SMF.

A disconnected bone is a bone that has a parent bone but is not directly attached to it.

More info can be found in the Blender manual under [Parenting](https://docs.blender.org/manual/en/latest/animation/armatures/bones/editing/parenting.html).

An armature _can_ contain multiple root bones.

### Use a single root bone per bone hierarchy
SMF supports multiple bones leaving from the root node.
In Blender you can create multiple bones at the same position but they are treated as separate root bones of different hierarchies. They don't share a parent _node_, since Blender armatures don't use nodes but rather bones.

Because of that, it is recommended that you always have a single root bone at the top of a bone hierarchy.

### Importing compatible rigs from MakeHuman
The default settings of the Collada importer result in an armature that only contains disconnected bones.
Tick `Find Bone Chains` to get a connected bone hierarchy.

Also, the FBX exporter may give better results (TODO: verify this).

## Indirect modification of array values
smf_dq_normalize(smf_dq_create_from_matrix(nodeM, nodeDQ));

The above line is a good example.
The way it works is a lot like operator chaining in e.g. C/C++.
The second argument to smf_dq_create_from_matrix, here nodeDQ, is the DQ to store the result in.
It is the _reference_ to nodeDQ that is returned, making it possible to immediately call smf_dq_normalize on it.

A good introduction to dual quaternions can be found at http://web.cs.iastate.edu/~cs577/handouts/dual-quaternion.pdf and at  https://borodust.org/public/shared/beginner_dual_quats.pdf

There are three possible definitions for the conjugate of a dual quaternion. The second one is the one used by SMF.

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