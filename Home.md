Welcome to the Blender to SMF wiki!

This wiki will attempt to document the [SMF animation format](https://forum.yoyogames.com/index.php?threads/smf-3d-skeletal-animation-new-version-available.19806/#post-125371) for GameMaker:Studio and the way it is mapped to Blender.

## Getting Started

See the [How to use](https://github.com/blender-to-gmstudio/blender-to-smf/wiki/How-To-Use) page.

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