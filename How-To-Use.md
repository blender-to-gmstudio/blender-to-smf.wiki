## Installation
* Download the zip file
* In Blender, under `Preferences`, click `Install...` and select the zip file
* Make sure to tick the Enable checkbox to enable the addon

## Basic use
Select the objects that you want to export. In this selection, the exporter will consider all mesh objects and the first armature object that it can find.\
Currently, all objects need to have all modifiers, except the armature, applied and also share the same origin and have transforms applied.\
Navigate to `File` > `Export` > `SMF`.\
Select the export options that you want to use and save the SMF file.

In the export settings you can currently define two additional options.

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

### Single animation
By default the exporter checks if the armature object has an [action](https://docs.blender.org/manual/en/latest/animation/actions.html) set.\
In this case the action is exported and the SMF model will contain a single animation.

### Multiple animations
When `Export NLA Tracks` is enabled the exporter looks for all actions that it can find on the NLA tracks of the armature object.\
Each action is exported as a separate animation. The names of the actions become the names of the animations in the SMF file.

### Future ideas
All this is still fairly new. It should technically be possible to create an advanced animation using the NLA editor and then export the result of that as a single animation.\
Another idea could be to add some additional export options: Export NLA Tracks (each track contains an animation), Export Linked Actions (the current idea), Export Resulting Animation (to support the above idea).\
Other options that could be added are whether to export keyframes or samples, an adjustable sample rate, ...

## Preparing animations from different file formats
### Collada
Enable the following Armature Options when importing models: 
* `Fix Leaf Bones`
* `Find Bone Chains`

### Others?
TODO