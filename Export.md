## Smash 4 Model (.nud)
Exports the currently selected armature and meshes as a .nud model. 

### Materials
A material will be exported for each material assigned to each mesh. Smash 4 supports up to 4 materials, but only two materials are used in practice for some eye materials. Shader nodes with a label starting with "NU_" will export their values as material properties. Image texture nodes with indices as labels like "0" or "3" will export as material textures with the texture hash from the assigned image name like "40220005".

### Vertex Color
The first color attribute with the name "Color" will be exported as vertex color. Vertex colors are multiplied by 2.0 in game, so use a value of (0.5, 0.5, 0.5, 0.5) in Blender for fully opaque white.