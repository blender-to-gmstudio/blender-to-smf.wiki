This page attempts to document the various versions of the SMF format.

TODO

## SMF v10
### Overview
| SMF Header | Texture Data | Material Data | Model Data | Rig Data | Animation Data |
|------------|--------------|---------------|------------|----------|----------------|
### Header


### Texture Data
|Image number|Texture 1 name|Texture 1 dimensions|Texture 1 pixel data|Texture 2 name|Texture 2 dimensions|Texture 2 pixel data| ... |
|------------|--------------|--------------------|--------------------|--------------|--------------------|--------------------|-----|
|byte        |C-style string|ushort, ushort      |ABGR values|...||||

The pixel data can be read in GameMaker using [buffer_set_surface](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Buffers/buffer_set_surface.htm) and converted to a sprite using [sprite_create_from_surface](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_create_from_surface.htm).

### Material Data
|Material number|
|---------------|
|byte: 0        |

### Rig Data
TODO

### Model Data
|Number of models|Size of data |Vertex data                                  |Material name |Texture name  |Visible| ... |
|----------------|-------------|---------------------------------------------|------------- |--------------|-------|-----|
|byte            |uint         |pos, nml, texcoord, tangent, indices, weights|C-style string|C-style string|byte   |     |

The vertex format of the data is the following: 
```gml
vertex_format_begin();
vertex_format_add_position_3d();  // (x, y, z)
vertex_format_add_normal();       // (nx, ny, nz)
vertex_format_add_texcoord();     // (u, v)
vertex_format_add_color();        // tangent
vertex_format_add_color();        // bone indices (max 4)
vertex_format_add_color();        // bone weights
vertex_format_end();
```

### Animation Data
TODO

## SMF v7
TODO