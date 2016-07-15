Jopnal Engine uses Jopmodel files as model files. These are files that end with ".jopm". They are json / binary hybrids designed to be easy to modify and extremely fast to load in the Jopnal Engine.  
## **File contents**  
### **`textures`**  

An object with internal paths, for the engine to use, of all the textures used by the model. Empty if the model has no external textures. Each one of these include:
- Either `path` with the same internal path, or `start` and `length` if the texture is embedded into the file. These are in bytes.  
- `wrapmode`, how the texture should wrap around the model.  
- `srgb`, use sRGB colour space.  
- `genmipmaps`, generate mipmaps.

### **`globalbb`**  

- First three floats represent the smallest X, Y, Z dimension points.
- Second three floats represent the largest X, Y, Z dimension points.

### **`materials`**  

An array of material objects. Each object includes:  

- `reflection` array: four groups of four floats. Each group includes R, G, B, A values. Groups in order: Ambient, Diffuse, Specular, Emissive.  
- `shininess`, shininess value.  
- `reflectivity`, reflectivity value.  
- `textures` object: includes all textures this material uses, again with internal paths. Each one of these includes the texture type. Empty if the model has no external textures.  

See more about these topics [here](https://github.com/Jopnal/Jopnal/wiki/Material).  

### **`meshes`**  

Array of mesh objects used by the model. Each one these includes:  
- `material`, material index.  
- `type`, type of mesh primitives. 0 = triangle, 1 = lines, 2 = points.    
- `components`, Bitfield describing positions, texture coordinates, normals, tangents, vertex colours.  
- `start`, start location of the mesh data in the binary data as bytes.  
- `length`, length of the mesh data in the binary data as bytes.  
- `startIndex`, start location of the mesh index data in the binary data as bytes.  
- `lengthIndex`, length of the mesh index data in the binary data as bytes.  
- `sizeIndex`, size of each element in the index data as bytes.  
- `aabb`, bounding box of the mesh. First three floats representing smallest X, Y, Z dimension points. Second three float representing largest X, Y, Z dimension points.  

### **`rootnode`**  

Recursive object of objects. Includes all the nodes of the model.
- `scale`, array of scaling in X, Y, Z dimensions.  
- `rotation`, array of quaternion components in W, X, Y, Z.  
- `position`, array of positions in X, Y, Z dimensions.  
- `meshes`, array of mesh indices.  

### **`binary data`**  
Rest of the file is in binary containing meshes of the model and, if specified, also the textures of the model. User should not modify this data as it is created by the Jopnal Model converter and handled by the Jopnal Engine.
