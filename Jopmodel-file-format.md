Jopnal Engine uses Jopmodel files as model files. These are files that end with ".jop". They are json / binary hybrids.  

### **`textures`**  

An object with internal paths, for the engine to use, of all the textures used by the model. Each one of these include:
- Either `path` with the same internal path, or `start` and `length` if the texture is embedded into the file. These are in bytes.  
- `wrapmode`, how the texture should wrap around the model.  
- `srgb`, use sRGB colour space.  
- `genmipmaps`, generate mipmaps.

### **`globalbb`**  

- First three floats representing smallest X, Y, Z axis points.
- Second three float representing largest X, Y, Z axis points.

### **`materials`**  

An array of material objects. Each object includes:  

- `reflection` array: four groups of four floats. Each group includes R, G, B, A values. Groups in order: Ambient, Diffuse, Specular, Emissive.  
- `shininess`, shininess value.  
- `reflectivity`, reflectivity value.  
- `textures` object: includes all textures this material uses, again with internal paths. Each one of these includes the texture type.  

See more about these topics [here](https://github.com/Jopnal/Jopnal/wiki/Material).  

### **`meshes`**  



### **`rootnode`**  

### **`binary data`**  

