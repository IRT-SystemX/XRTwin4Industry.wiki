# Unity application

The Unity application is composed of 3 mains components:

* The **AAS client** communicates with the Asset Administration Shell server
* The **XR Digital Twin** is the digital twin itself, with its associated model, data...
* The **user interaction s**ystem is what allows the user to interact with the application. It features hand tracking and objects selection

### AAS Client

The **AAS client** communicates with the Asset Administration Shell server to update the Digital Twins.

When the application start, it will first send an API request to the AAS server using UnityWebRequest to get the Digital twins datas. The datas contains the Digital Twins models, as well as their interactable components, allowing the instanciate and initialize them.

To allow live data update in the application when a change happens on the AAS server, the AAS Client used a subcomponent called MQTTClient. The MQTTClient takes advantages of the publish/subscribe system allowed by the server. By subscribing to Digital Twins information, it will receive a message everytime these information are published on the server. It will then call the adequate method on the corresponding Digital Twin to update it.

### XR Digital Twin

The **XR Digital Twin** is the digital twin itself containing the 3D model, the interactable components and the data. It's the object with which the user of the application will interact.

By **interactable components**, we mean the components with which the user can interact, to visualize their data and request operations. To be visible, they will be displayed in yellow on the model, while the rest of the model will be green. To interact with an interactable component, the user can "click" on it with its finger. A **UI window** will the open display the interactable component name, description and values.

Each XR Digital Twin stores the data of its interactable components and keep the UI up to data with these data. An XR Digital Twin also contain public methods to update its interactable components data that can be called by the **AAS server** whenever an update is received.

The full details can be found here : \[https://git.irt-systemx.fr/jni1/xrtwin4industry/-/wikis/Project-architecture/Unity-application/XR-Digital-Twin\](XR Digital Twin)

### User interaction system

The **User Interaction system** is what allows the user to interact with the application and its environnement. It uses the Mixed Reality Toolkit hand tracking features. It can follow the movements of the user hands and finger to allow intuitive interactions, like selecting an interactable component by "clicking" on it with a finger.

In the future, other modes of interactions such as hand tracking could be added.

Please note however that the hardware needs to have hand tracking sensors to use this feature.