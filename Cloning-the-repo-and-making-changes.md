## Cloning the repository
On Windows the repository should be cloned in the directory `%APPDATA%\Blender Foundation\Blender\2.90\scripts\addons\` (replace `2.90` with your Blender version here) under a subdirectory that _must_ have the name `blender-to-smf`. This subdirectory name makes sure that Blender is able to find the add-on when it starts.\
Once the add-on is set up like this you can simply switch between `dev` and `master` branch if you'd like. The `dev` branch could be less stable than the `master` branch.

[[images/blender_addon_dir.png]]

> __Note__ Cloning the repository adds all files. If you want to keep a clean directory you should install from a release zip.
## Reloading the add-on after making changes
After making changes you'll have to reload the add-on in Blender. This means closing Blender entirely and opening it again.

> __Important__ From [0257abb](https://github.com/blender-to-gmstudio/blender-to-smf/commit/0257abbc040a75a87c5eb88b25575a13a7b22c3b) the SMF exporter supports reloading in Blender without the need to restart. See [`Reload Scripts`](https://docs.blender.org/manual/en/latest/advanced/operators.html#reload-scripts) and [`bpy.ops.script.reload`](https://docs.blender.org/api/current/bpy.ops.script.html#bpy.ops.script.reload).