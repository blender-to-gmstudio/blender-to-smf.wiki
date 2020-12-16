https://blenderartists.org/t/how-to-parent-bones-to-a-root-bone/1163109
https://blender.stackexchange.com/questions/131606/do-i-pose-the-root-bone-too
https://docs.blender.org/manual/en/latest/animation/armatures/bones/editing/fill_between_joints.html

The following are Blender functions for working with dual quaternions using the built-in Quaternion class: 
https://gist.github.com/bartteunis/1a8d6a5c2873fa148dfd89f0303c4dd0

### Important
[PoseBone.rotation_quaternion](https://docs.blender.org/api/current/bpy.types.PoseBone.html#bpy.types.PoseBone.rotation_quaternion) **==** [PoseBone.matrix_basis.to_quaternion()](https://docs.blender.org/api/current/bpy.types.PoseBone.html#bpy.types.PoseBone.matrix_basis) \
https://blenderartists.org/t/whats-the-difference-of-pose-bones-matrix-basis-matrix-matrix-channel/529837

[PoseBone.matrix](https://docs.blender.org/api/current/bpy.types.PoseBone.html#bpy.types.PoseBone.matrix) is the matrix in object space, which is *armature space*. When there's no transform from armature to world (i.e. identity) then this variable is basically the world DQ.