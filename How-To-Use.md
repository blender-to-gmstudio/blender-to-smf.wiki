## Installation
### Basic
* Download the [latest](https://github.com/blender-to-gmstudio/blender-to-smf/releases/latest) release as a zip file from the [Releases page](https://github.com/blender-to-gmstudio/blender-to-smf/releases)
* In Blender, under `Preferences`, click `Install...` and select the zip file
* Make sure to tick the Enable checkbox to enable the addon

For more information on this you can check out Blender's manual page [on add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html#rd-party-add-ons).

### Advanced
It is possible to clone this repository or a fork of it directly in case you'd like to make your own changes to the code in a local copy.

This is described in more detail under [Cloning the repo and making changes](https://github.com/blender-to-gmstudio/blender-to-smf/wiki/Cloning-the-repo-and-making-changes).

## Basic use
### Exporting a model
Select the [objects](https://docs.blender.org/manual/en/latest/scene_layout/object/index.html) that you want to export. In this selection, the exporter will consider all [mesh objects](https://docs.blender.org/manual/en/latest/modeling/meshes/primitives.html) and the first [armature object](https://docs.blender.org/manual/en/latest/animation/armatures/introduction.html#the-armature-object) that it can find.\
Navigate to `File` > `Export` > `SMF`.\
Select the export options that you want to use and save the SMF file.

In the export settings you can currently define a couple of additional options. The default settings are shown below.

[[images/export_options_screenshot.png]]

### Armature modifier settings
SMF makes use of [dual quaternions](https://en.wikipedia.org/wiki/Dual_quaternion) when animating models. Blender, by default, does not use quaternions for deforming the vertices attached to an armature.\
To allow this and to better reflect how an animation will look in SMF the [`Preserve Volume`](https://docs.blender.org/manual/en/latest/modeling/modifiers/deform/armature.html#options) option can be enabled on the armature modifier(s).

The following image shows an armature modifier's preferred settings for use with SMF: 

[[images/modifier_options.png]]
> __Note__ The SMF exporter exports the skinning weights that are stored in vertex groups of meshes, [deform groups](https://docs.blender.org/manual/en/latest/modeling/meshes/properties/vertex_groups/vertex_weights.html#deform-groups) as Blender calls them.\
Therefore the `Bind to Vertex Groups` option should be enabled.

> __Note__ The exporter does not export bone envelopes. These can be converted to vertex groups however using [`Assign from Bone Envelopes`](https://docs.blender.org/manual/en/latest/sculpt_paint/weight_paint/editing.html#assign-from-bone-envelopes) in Weight Paint mode.

## Exporting Textures
The exporter can pack images linked to the materials in the SMF file.\
For this to work correctly, images should either be linked _directly_ as the input to the `Material Output` node or _indirectly_ through a single shader node of any type (Principled BSDF, Diffuse BSDF, ...).\
Visually, the [shader node](https://docs.blender.org/manual/en/latest/render/shader_nodes/index.html) setup should look like one of the following:
|Indirectly Linked|Directly Linked|
|--|--|
|[[images/indirectly_linked_texture_image.png]]|[[images/directly_linked_texture_image.png]]|
>__Note__ SMF supports a single texture per mesh. If you want to include all assigned materials, make sure to split meshes by material before exporting.
## Exporting Animations
SMF supports multiple animations. Blender also supports this, _in a way_, by allowing you to link multiple [actions](https://docs.blender.org/manual/en/latest/animation/actions.html) to the same armature via [Nonlinear Animation](https://docs.blender.org/manual/en/latest/editors/nla/index.html).
>__Note__ Throughout this wiki the terms `action` and `animation` are used interchangeably. You could say that, in Blender, `actions` are used to store animation data. In SMF, `animations` store animation data.

>__Important__ In order for an animation to be exported correctly the [armature object](https://docs.blender.org/manual/en/latest/animation/armatures/introduction.html#the-armature-object) needs to be in **Pose Position**. If the armature object is set to **Rest Position**, animations and keyframes are exported, but each of them will be in the rest position.
### Export NLA Tracks
By default the exporter checks if the selected armature object has an action set.\
In this case the action is exported and the SMF model will contain a single animation.

When `Export NLA Tracks` is enabled the exporter looks for all unique actions that it can find on the NLA tracks of the armature object and exports those.\
Each action is exported as a separate animation. The names of the actions are used as the names of the animations in the SMF file. The NLA track names aren't used for this.

|Export Current Action (Single)|Export NLA Tracks (Multiple)|
|--|--|
|[[images/export_current_action.png]]|[[images/export_nla_tracks.png]]|

### Keyframes/Samples
You can choose to export either keyframes or samples.
`Keyframes` exports the actual keyframes of the animation. Every moment where a keyframe is set for at least one bone is considered a keyframe.

`Samples` creates _new_ keyframes for the animations that are exported, by chopping up the entire action in `subdivisions` equal pieces. The number of keyframes that are exported for an animation is `subdivisions+1`, including one at the start (SMF keyframe time 0) and one at the end (SMF keyframe time 1).

[[images/export_keyframes_vs_samples.png]]

### Sample Frame Multiplier
This value isn't used directly by the exporter itself. It corresponds to SMF's `Sample Frame Multiplier` setting.\
The value that you define here is the sample frame multiplier value that gets exported for each animation.

## Preparing animations from different file formats
### Collada
Enable the following Armature Options when importing models: 
* `Fix Leaf Bones`
* `Find Bone Chains`

### FBX
TODO

### MakeHuman
TODO

## Things to keep in mind

### Mapping the root bone
Blender uses [bones](https://docs.blender.org/manual/en/latest/animation/armatures/bones/index.html) while SMF uses nodes. Because Blender has no concept of nodes - it does mention `joints` - it means that two bones that have their head _joint_ in the same location don't have a shared parent _node_.\
Because of this you should make sure to have a single root bone in Blender that acts as the root node in SMF. The root bone's head is never exported.

### Disconnected bones/Detached nodes
Blender allows for disconnected bones (see the Blender manual page on [Parenting](https://docs.blender.org/manual/en/latest/animation/armatures/bones/editing/parenting.html)). This Blender feature largely corresponds to the detached nodes feature of SMF.\
Since, in the general case, bones' tails are exported the exporter inserts an additional SMF node for each disconnected bone to represent its head. This way, the rig comes out identical. The special case is the root bone, which acts directly as the root node.

### Bone Scale

All bones must have their scale set to 1 and scale cannot be animated (i.e. keyframed). This is because of how the SMF format stores transforms: as dual quaternions. Dual quaternions store a translation in the first quaternion (the _real_ quaternion) and an orientation in the second quaternion (the _dual_ quaternion), they cannot store a scale factor.

This means that: 

* Any scaling you do to bones must be applied. The bone scale of all bones to be exported must be 1.
* Bone scale cannot be animated, i.e. an animation cannot contain any `Scale` keyframes (see [Manipulating Keyframes](https://docs.blender.org/manual/en/latest/editors/dope_sheet/introduction.html#manipulating-keyframes)).

### Power of two textures
You should make sure to use images with dimensions that are a power of two. Models that have texture images with different dimensions might not display correctly.

### Object Constraints
[Constraints](https://docs.blender.org/manual/en/latest/animation/constraints/index.html) are currently not supported by the exporter but will be considered in a future update.

### Modifiers
[Modifiers](https://docs.blender.org/manual/en/latest/modeling/modifiers/index.html) are not applied in version 0.8. They are applied in version 0.9.

### Auto Smooth

Blender 4.1 [changed how auto smoothing works](https://developer.blender.org/docs/release_notes/4.1/python_api/#mesh). In versions up to 4.0, [Auto Smooth](https://docs.blender.org/api/4.0/bpy.types.Mesh.html#bpy.types.Mesh.use_auto_smooth) and the [Auto Smooth Angle](https://docs.blender.org/api/4.0/bpy.types.Mesh.html#bpy.types.Mesh.auto_smooth_angle) were a property of the mesh. These properties were removed and replaced by the [Smooth By Angle Modifier](https://docs.blender.org/manual/en/4.2/modeling/modifiers/normals/smooth_by_angle.html). The exporter will not call `Mesh.calc_normals_split()` when the Blender version is greater than or equal to 4.1. The exported normals will still be correct though.