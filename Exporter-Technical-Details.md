This page is sort of a working document in which various "technical" things are described.

## Remapping the skin indices and weights
Blender uses a lot of indirection to store just about everything. This is also true when it comes to the skinning info.\
This part tries to give a short overview on how the exporter handles this.

To begin with, animated skinned 'MESH' objects are parented to an 'ARMATURE' object and have an 'Armature' modifier that causes the mesh to be deformed.\
For every mesh object, we first find out which indices in `mesh_object.vertex_groups` are related to the armature by comparing the names of the vertex groups to the names of the bones of the armature. We store the indices here, as the actual vertices refer to a group _index_ in the object's list of vertex groups.\
Finally we get a direct link between vertex group index and SMF bone index by using the bindmap.

__TODO__ Add some more details to this

## Constructing a node list for SMF
This is done in the function `smf_node_list`. In most cases it are the tails of the bones of an Armature in Blender that correspond to nodes in the SMF skeleton. Blender's disconnected bones correspond to SMF's detached nodes and require a bit of extra attention.

[[images/construct_node_list_visualized.png]]

## Constructing SMF's bindmap in Blender

__TODO__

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

## Older information

Important things:
* nodes vs bones
* format differences (v6, v7, ...)

### Use a single root bone per bone hierarchy
SMF supports multiple bones leaving from the root node.
In Blender you can create multiple bones at the same position but they are treated as separate root bones of different hierarchies. They don't share a parent _node_, since Blender armatures don't use nodes but rather bones.

Because of that, it is recommended that you always have a single root bone at the top of a bone hierarchy.

### Importing compatible rigs from MakeHuman
The default settings of the Collada importer result in an armature that only contains disconnected bones.
Tick `Find Bone Chains` to get a connected bone hierarchy.

Also, the FBX exporter may give better results (TODO: verify this).