Jopmodel converter is used to convert the users model files into model files that are usable by the Jopnal Engine.

The converter is used from the command line.

The converter tries to find all the texture files required by the model. The converter looks for these from the same directory as the original model file, and from all of its sub-directories.



### Usage:
From the command line, navigate to the location of the converter executable or call the executable via a path.

### Arguments:  

**Required**  
First argument: Model file to convert. Can be any type of path ending in the desired file.

**Optional**  
Second argument: Location where to place the new model file. Creates directory structure if it doesn't exist yet. If not specified, places the new file next to the old one.  

**Other arguments**:  
`-embed-textures` `-et` Embeds textures into the model file itself. Default off. If this is not called the converter will create a directory with the same name as the model in to the converter target location and copy the texture files required by the model there, if not already present.  

`-no-collapse` `-cn` Collapse nodes / graph. Default on.  

`-no-center` `-cc` Calculate local center of the object to use in the Jopnal Engine. Default on.  

Finish  
Wait for the converter to do its job. This might take anything between less than a second to several minutes, depending on the complexity of the model.