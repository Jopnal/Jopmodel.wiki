**Jopnal Model Converter:**

Jopmodel converter is used to convert the users model files into model files that are usable by the Jopnal Engine.
These model files end with ".jopm". These files are designed to be easy to modify and extremely fast to load in the Jopnal Engine.  

### Basic principle  
The converter will copy the contents of a designated model file and produce a new file compatible with the Jopnal Engine, according to the user-given parameters.  
- The new model consists of json and binary data.  
- Currently the model file will have the same name as the original model. User can rename it if he/she wants to.  
- The converter tries to find all the texture files required by the model. The converter looks for these from the same directory as the original model file, and from all of its sub-directories. The converter copies these files into a folder with same name as the model under the target location, unless [`embed-textures`](https://github.com/Jopnal/Jopmodel/wiki/Jopmodel-converter-usage#arguments) is used. If used, the textures files will be written inside the new model file.  

### [Usage](https://github.com/Jopnal/Jopmodel/wiki/Jopmodel-converter-usage)

### [.jopm file format](https://github.com/Jopnal/Jopmodel/wiki/Jopmodel-file-format)
