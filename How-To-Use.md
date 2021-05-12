## Installation
* Download the latest release as a zip file from the [Releases page](https://github.com/blender-to-gmstudio/blender-to-smf/releases)
* In Blender, under `Preferences`, click `Install...` and select the zip file
* Make sure to tick the Enable checkbox to enable the addon

For more information on this you can check out Blender's manual page [on add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html#rd-party-add-ons).
## Basic use
Select the [objects](https://docs.blender.org/manual/en/latest/scene_layout/object/index.html) that you want to export. In this selection, the exporter will consider all mesh objects and the first [armature object](https://docs.blender.org/manual/en/latest/animation/armatures/introduction.html#the-armature-object) that it can find.\
All objects should have all modifiers, except the armature, applied.\
Navigate to `File` > `Export` > `SMF`.\
Select the export options that you want to use and save the SMF file.

In the export settings you can currently define a couple of additional options, as shown below: 

[[images/export_options_screenshot.png]]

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
>__Note__ Throughout this wiki the terms `action` and `animation` are used interchangeably. \
You could say that in Blender, `actions` are used to store the `animation` data. In SMF, `animation` data is stored in `animations`.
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
## Preparing animations from different file formats
### Collada
Enable the following Armature Options when importing models: 
* `Fix Leaf Bones`
* `Find Bone Chains`

### FBX
TODO

### MakeHuman
TODO