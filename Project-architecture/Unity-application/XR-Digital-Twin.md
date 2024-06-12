The **XR Digital Twin** is the digital twin itself containing the 3D model, the interactable components and the data. It's the object with which the user of the application will interact.

By **interactable components**, we mean the components with which the user can interact, to visualize their data and request operations. To be visible, they will be displayed in yellow on the model, while the rest of the model will be green. To interact with an interactable component, the user can "click" on it with its finger. A **UI window** will the open display the interactable component name, description and values.

Each XR Digital Twin stores the data of its interactable components and keep the UI up to data with these data. An XR Digital Twin also contain public methods to update its interactable components data that can be called by the **AAS server** whenever an update is received.

### Initialization

The initialization of the Digital Twin relies on [Unity Coroutines](https://docs.unity3d.com/Manual/Coroutines.html) as well as asynchronous code. There are two reasons why: not blocking the main thread (which could result in an application complete freeze) and the download of the 3D model requires coroutines.

However, the execution of the initialization is still linear: One step needs to be completed before the next one starts. The following diagram show the differents steps:

![init DT.png](uploads/92eed07816ae7f795bd528a732aa6536/init_DT.png)

### Model Manipulation

The model can manipulated, allowing the user to move, rotate and scale the model at their convenience. This relies on the [Microsoft Mixed Reality Toolkit 3(MRTK 3)](https://learn.microsoft.com/fr-fr/windows/mixed-reality/mrtk-unity/mrtk3-overview/) `Object manipulator` and `Bounds control` scripts. Additionally, the `Min Max Scale Constraint` MRTK script allows to minimum and maximum possible scale.

//image

### Interactable Components