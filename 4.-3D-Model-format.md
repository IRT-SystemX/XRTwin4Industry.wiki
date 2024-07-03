The only supported 3DModel format for now is GTLF. The URL to the GLTF file has to be set in the Model3D submodel of the asset.

In order to allow the application the recognize the interactable components, the 3D model file has to follow the following formatting:

* The 3D model file can only contain one root model made of different meshes.
* An interactable component must be a subelement of the root model, with its own mesh
* To be detected as such, an interactable must be name the following way: _\[Interactable\] \<ID\>_ . The ID starts at 001, and must always be 3 digits
* When exporting the model, only the model shall be exported, not a whole scene with a camera or lighting. Materials can be exported, but will be replaced when the application runs

//Add photo

### Convert an object to GTLF format

A 3d object of a common format (.fbx, .obj...) can be converted to GTLF format using the free software blender.

To do so, install and open the last version of blender.

Then open a new project and delete everything is the scene.

Import your model by clicking on file =\> import and select the format of your model

After making sure, your object is following the architecture and naming convention described in the previous part, your object can be exported!

Click on file-\>export GLTF 2.0

Then on format, select glTF separate

Finally, click on the export button