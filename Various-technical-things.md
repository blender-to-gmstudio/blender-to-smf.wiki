## Constructing SMF's bindmap in Blender


## Constructing a node list for SMF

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