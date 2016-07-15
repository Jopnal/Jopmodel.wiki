### Usage:
The converter is used from the command line. Call the executable with desired parameters. Both relative and absolute paths can be used.  
Example: `jopmodel.exe models\model1\model1.obj assets\models -et -cn`  

### Arguments:  

**Required**  
- First argument: Model file to convert. Can be any type of path ending in the desired file.

**Optional**  
- Second argument: Location where to place the new model file. Creates directory structure if it doesn't exist yet. If not specified, places the new file next to the old one.  

- `-embed-textures` `-et` Embeds textures into the model file itself. Default off. If this is not called the converter will create a directory with the same name as the model in to the converter target location and copy the texture files required by the model there, if not already present.  

- `-no-collapse` `-cn` Collapse nodes / graph. Default on. See [here](https://github.com/Jopnal/Jopmodel/wiki/Jopmodel-file-format#rootnode) for more information.  

- `-no-center` `-cc` Calculate local center of the object to use in the Jopnal Engine. Default on.  
