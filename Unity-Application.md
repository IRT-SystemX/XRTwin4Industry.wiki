# Unity application

The Unity application is composed of 3 mains components:

* The **AAS client** communicates with the Asset Administration Shell server
* The **XR Digital Twin** is the digital twin itself, with its associated model, data...
* The **user interaction s**ystem is what allows the user to interact with the application. It features hand tracking and objects selection

### AAS Client

The **AAS client** communicates with the Asset Administration Shell server to update the Digital Twins. 

When the application start, it will first send an API request to the AAS server using UnityWebRequest to get the Digital twins datas. The datas contains the Digital Twins models, as well as their interactable components, allowing the instanciate and initialize them.

To allow live data update in the application when a change happens on the AAS server, the AAS Client used a subcomponent called MQTTClient. The MQTTClient takes advantages of the publish/subscribe system allowed by the server. By subscribing to Digital Twins information, it will receive a message everytime these information are published on the server. It will then call the adequate method on the corresponding Digital Twin to update it.