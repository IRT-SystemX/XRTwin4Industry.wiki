The only supported 3DModel format for now is GTLF. The URL to the GLTF file has to be set in the Model3D submodel of the asset.

In order to allow the application the recognize the interactable components, the 3D model file has to follow the following formatting:

* The 3D model file can only contain one root model made of different meshes.


* An interactable component must be a subelement of the root model, with its own mesh
* To be detected as such, an interactable must be name the following way: _\[Interactable\] \<ID\>_ . The ID starts at 001, and must always be 3 digits
* When exporting the model, only the model shall be exported, not a whole scene with a camera or lighting. Materials can be exported, but will be replaced when the application runs