## Installation
* Download the zip file
* In Blender, under `Preferences`, click `Install...` and select the zip file
* Make sure to tick the Enable checkbox to enable the addon

## Basic use
Select the objects that you want to export. In this selection, the exporter will consider all mesh objects and the first armature object that it can find.
Currently, all objects need to have all modifiers, except the armature, applied and also share the same origin.\
Navigate to `File` > `Export` > `SMF`.

In the export settings you can currently define two additional options.\

## Exporting texture images
The exporter can pack images linked to the materials in the SMF file.\
For this to work correctly, images should either be linked _directly_ as the input to the `Material Output` node or _indirectly_ through a single shader node of any type (Principled BSDF, Diffuse BSDF, ...).\
Visually, it should look like one of the following:
|Directly Linked|Indirectly Linked|
|--|--|
|[[images/indirectly_linked_texture_image.png]]|[[images/directly_linked_texture_image.png]]|

## Preparing animations from different file formats
### Collada
