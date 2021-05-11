## Installation
* Download the latest release as a zip file from the [Releases page](https://github.com/blender-to-gmstudio/blender-to-smf/releases)
* In Blender, under `Preferences`, click `Install...` and select the zip file
* Make sure to tick the Enable checkbox to enable the addon

For more information on this you can check out Blender's manual page [on add-ons](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html#rd-party-add-ons).
## Basic use
Select the objects that you want to export. In this selection, the exporter will consider all mesh objects and the first armature object that it can find.\
All objects should have all modifiers, except the armature, applied.\
Navigate to `File` > `Export` > `SMF`.\
Select the export options that you want to use and save the SMF file.

In the export settings you can currently define a couple of additional options.

## Exporting Textures
The exporter can pack images linked to the materials in the SMF file.\
For this to work correctly, images should either be linked _directly_ as the input to the `Material Output` node or _indirectly_ through a single shader node of any type (Principled BSDF, Diffuse BSDF, ...).\
Visually, the shader node setup should look like one of the following:
|Indirectly Linked|Directly Linked|
|--|--|
|[[images/indirectly_linked_texture_image.png]]|[[images/directly_linked_texture_image.png]]|
>__Note__: SMF supports a single texture per mesh. If you want to include all assigned materials, make sure to split meshes by material before exporting.
## Exporting Animations
SMF supports multiple animations. Blender also supports this, _in a way_, by allowing you to link multiple actions to the same armature via [Nonlinear Animation](https://docs.blender.org/manual/en/latest/editors/nla/index.html).

### Export NLA Tracks
By default the exporter checks if the selected armature object has an [action](https://docs.blender.org/manual/en/latest/animation/actions.html) set.\
In this case the action is exported and the SMF model will contain a single animation.

When `Export NLA Tracks` is enabled the exporter looks for actions that it can find on the NLA tracks of the armature object.\
Each action is exported as a separate animation. The names of the actions become the names of the animations in the SMF file.

### Keyframes/Samples


### 


## Preparing animations from different file formats
### Collada
Enable the following Armature Options when importing models: 
* `Fix Leaf Bones`
* `Find Bone Chains`

### Others?
TODO