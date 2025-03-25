# XRTwin4Industry

![XRTwin4Industry](https://github.com/IRT-SystemX/XRTwin4Industry/blob/main/JNI-logo-XRTwin4I.png)

**XRTwin4Industry** is a **JNI Asset** built to provide **eXtended Reality (XR)** capability to Industrial Digital Twinws in a standardized way. 

It is a framework designed to tackle key challenges in the use of XR for industrial digital twin applications, specifically focusing on **visualization**, **interaction**, **standardization**, and **interoperability**. By conducting a state-of-the-art review, we identify the major obstacles and propose solutions through an integrated methodology that encompasses a tailored data model and system architecture aligned with the IEC 63278 standard and the **Asset Administration Shell (AAS)** vision of Industry 4.0, ensuring compatibility with current industrial standards. 

To validate this approach, both a Proof of Concept and a real-world application scenario are developed, demonstrating the practical viability of the proposed framework. The design is further evaluated using User-Centered Design principles to ensure usability and effectiveness in industrial settings.

This repository contains the Proof of Concept source code and builds, as well as technical documentation.

Our first scientific paper can be found here : [XRTwin4Industry: A Comprehensive Framework for
Standardisation and Interoperability in XR-Enabled Industrial Digital Twins](https://hal.science/hal-04915043v1).

_Note:_ We later extended the methodology and prototype. to allow AR instructions, typically for education and maintenance purposes. The elements presented in this wiki are up to date with this new version.

## **Issues and challenges**

There are scientifical and technical issues, challenges and important elements to take into the account about XR Digital Twin, which was our starting point. Here's a short summary of them:

* In terms of **Visualization and Interaction** (of the Digital Twin and its data, as well as AR instructions), a centralized display of information is crucial to use the full potential of AR by mixing the real and virtual worlds. This also allow to lower the cognitive load. Another very important element is the **User Centered Design** : it's crucial to take end-users into account, as many solutions are developed in laboratory condition without taking end-users into account, making the solution unusable for them. **The most important criteria aren’t the features or the performance, but usability and usefulness.** 
* The question of **standardization and interoperability** is/was one of the main bottleneck of the industry **:** everyone do their own solution following their own architecture, datamodel ect...OpenXR, known as “the glue of the XR industry”, is an API that ensures compatibility between hardware and software, it's compatible with game engines such as Unity, as well as MRTK (Mixed Reality Toolkit, a microsoft toolbox for mixed reality). For data storage, the industry oriented Asset Administration Shell format can be used to store XR-related data. Finally, for AR instructions the 2W1H (What, Where, How?) principle can be followed to design solution: the solutions need to indicate to the user what needs to be done (textual instructions), where (3D objects anchored in space), and how (illustrations).

## Objectives and features of the methodology

That repository is the PoC of the **XRTwin4Industry** asset. Considering the issues and challenges discussed previously, the asset provides a methodology for Augmented Reality Digital Twins with the following objectives:

* **Visualization** : Get the physical twin data and 3D model, and display them on the AR app in a centralized way
* **Interaction :** Offer intuitive interaction modes usable by beginner users to interact with the Digital Twin, run simulations, and request operations on the Physical Twin
* **Standardisation and Interoperability:** Propose a standardised and interoperable data model and architecture based on a generic use case

Despite the methodology being generic, we still need a real example of an application scenario to test and demonstrate the POC.

As part of our collaboration with the [Evry Innovation Center](https://ci.univ-evry.fr/), we have 2 application scenarios.

The first one involved the [Niryo Ned 2](https://niryo.com/fr/produit/bras-robotise-6-axes/), a robotic arm used for educational, research, and testing purposes. Additionally, by \`\`simulation", we refer to the capability for users to request simulations within the application itself, rather than the application offering a one-size-fits-all simulator for all types of industrial assets. For the demonstration of an application scenario, the demonstration simulated the robotic arm's movement based on the technical specifications of the Niryo Ned 2.

The second one demonstrated the instructions system on an assembly line, where testers followed a procedure to start the line. They followed instructions in the 2W1H format, where the 3D objects "Where" were be simple objects such as arrows pointing at positions.

Finally, our ergonomics and design was tested by a panel of users to improve it based on their needs.

## Hardware and software

The project has been developed on Unity with the help of the Microsoft Mixed Reality ToolKit 3 (MRTK 3). The target hardware are the AR glasses Hololens 2, which allows to project holograms directly on the lens. Other hardware might be supported, but the support might be experimental and it couldn't be tested due to the high cost of such hardware.