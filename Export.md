## Smash 4 Model (.nud)
Exports all meshes parented to the currently selected armature or all selected meshes as a .nud model. 

### Original Nud
The path for the original .nud model is required for preserving data that can't be recreated on export. The addon assigns the path used for importing to an `original_nud` custom property on the armature to avoid needing to specify it for each export operation. The original model.nut and model.vbn should be in the same folder. The original_nud property should be set in the export settings when exporting selected meshes without an armature like for stage models.

### Meshes
Meshes will be grouped into mesh groups for export based on their mesh name in Blender. Meshes within a group are sorted by their indices like "mesh.001" or "mesh.003". A mesh name without an index like "mesh" indicates the first mesh.

### Materials
A material will be exported for each material assigned to each mesh. Smash 4 supports up to 4 materials, but only two materials are used in practice for some eye materials. Shader nodes with a label starting with "NU_" will export their values as material properties. Image texture nodes with indices as labels like "0" or "3" will export as material textures with the texture hash from the assigned image name like "40220005".

### Vertex Color
The first color attribute with the name "Color" will be exported as vertex color. Vertex colors are multiplied by 2.0 in game, so use a value of (0.5, 0.5, 0.5, 0.5) in Blender for fully opaque white. If a Blender mesh does not have any color attributes, a value of (0.5, 0.5, 0.5, 0.5) will be used for all vertices on export.