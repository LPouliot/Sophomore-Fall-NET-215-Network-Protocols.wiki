## Week 2 Videos Preview 

## [More on Layering Models](https://drive.google.com/drive/folders/1kcdB2km0tSSI_hZU8wsrT0QW5BSqBSqU) 

> ### Network Protocol: 
> Defines rules and conventions for communication between network devices. 
>
> Includes:
>
> * _Mechanisms for devices to identify and make connections with each other_
> * _Formatting rules that specify how data is packaged into messages_
> * _Rules on how those data "packages" are sent and received_ 
>
> ### Protocol Suite: 
> A set of protocols designed to work together 
>
> * _TCP/IP, Industrial Controls/SCADA. ZigBee, Bluetooth, Cellular (2G. 3G. LTE), etc._ 
>
> ### Layering Model: 
> An abstraction that separates protocol based on function rather than implementation 
>
> * _Helps manage system complexity for protocol designers and implementers_
> * _Lets them focus on one aspect of communication at a time_  
>
> ## Type of networking models 
>
> ### Protocol Model:
> 
> * _This model closely matches the structure of a particular protocol suite._
> * _The TCP/IP model is a protocol model, as it describes the functions that occur at each layer of protocols within the TCP/IP suite._
>
> ### Reference Model:
> 
> * _Provides consistency by **describing what has to be done at a particular layer, but now prescribing how it should be accomplished**_
> * _Not intended to provide a sufficient level of detail to define the implementation_
> * _The primary purpose is to aid in a clearer understanding of the functions and processes involved_
> * _OSI Model is the most widely known internetwork reference model_
>
> ### Benefits of Layering Models
>
> * _Assists in Procotol design_
> * _Defined information that they act upon and a defined interface to the layers above and below_
> * _Fosters collaboration (products from different vendors can work together)_
> * _Prevents technology or capability changes in one layer from affecting each other_
> * _Provides a common language_  

### [OSI Review](https://drive.google.com/drive/folders/1kcdB2km0tSSI_hZU8wsrT0QW5BSqBSqU) 

![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/307bc7a1-e1f7-485d-ab6b-bfdf669b6827)

> ### Layer 7: Application 
>
> * _"Closest to the end user"_
> * _Protocols are used by applications that users interact with directly. Ex: Email, Web browsing, and video conferences (Zoom)_ 
>
> ### Layer 6: Presentation 
> 
> * _"Presents" Data for the application or network._
> * _Ex: encryption and decryption of data for secure connection
>
> ### Layer 5: Session
>
> * _Functions involving setup, coordination (EX: how long a system waits for a response), and termination between the applications at the end of the session._
>
> ### Layer 4: Transport
>
> * _Provide for communication from an application program on one computer to another_
> * _Specifications on:_
> * * _Controlling the **Maximum rate** a receiver can accept data_
> * * _Mechanisms to avoid network **congestion**_
> * * _Techniques to ensure that all data is received in the **correct order**_ 
>
> ### Layer 3: Network
>
> * _Specify communication across the internet (spanning multiple interconnected networks)_
> * _Includes:_
> * * _Logical addressing of systems (EX: IP addressing)_
> * * _**Packet Forwarding or routing**_
>
> ### Layer 2: Data Link
>
> * _Node-to-node data transfer (between two directly connected nodes) Ex: Network Adatopers (NICs) using MAC Addresses to send packers to next Network Adapter_
> * _**Media Access**- how do systems deal with sending 1'a and 0's across a shared media_ 
>
> ### Layer 1: Physical 
>
> * _How the 1's and 0's physically sent between nodes_
> * _Ex: Cable types, layout of pins, voltages, radio frequency link, fiber optic light pulses_  

## [Packet Headers](https://drive.google.com/drive/folders/1kcdB2km0tSSI_hZU8wsrT0QW5BSqBSqU) 

> ### How Data Passes Through Layers
> 
> * Protocol implementations follow the **layering model** and pass the output from a protocol in one layer to the input of a protocol in the next.
> * * Pointers may be passed instead of packet copies for efficiency
> General Procedure:
> * * An application places data it wishes to send in a packet. The packet passes down through each layer of protocols
> * * Once passed through all layers on the sending computer, the packet leaves the computer and is transmitted across the physical network. 
> * * When it reaches the receding computer, the packet passes back up through the layers of protocols.
> * * If the application on the receiver sends a **response**, the process is **reversed**.  

> ### How Data Passes Through the Layers:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3c10252d-e6ba-4e77-a734-5792eb0ec99c)

> ### OSI Model:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/14e7047c-9116-470d-a3f0-92b280e5d8b0)

> ### Headers and Layers:
> 
> * Each layer of protocol software ensures that the message arrives as expected.
> * Protocol software on the two machines must exchange information
> * * Each layer on the sender prepends extra info onto the packet 
> * * The corresponding protocol layer on the receiver removes and uses the extra info.
> * Additional info added by a protocol is known as a **header**
> * Headers are added by protocol software on the sending computer
> * * That is, the Transport Layer (4) pretends a header, and then the Internet layer presents a header, and so on.
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/06f34966-d5b6-433a-978e-c4832ff6736e)

> ### Packet Headers:
> 
> * As data gets passed down through the different layers, it gets **encapsulated (wrapped)** with headers that contain the metadata needed for that layer.
> * * Note: For network protocols, "encapsulation" generally means adding data to the beginning of an existing packet, but not to the end. 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/30400c91-e855-46ff-a0de-a33f3af00965)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f9033731-6b19-49b4-96c1-411375e8c331)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/92723873-fb85-479b-a92a-317420b752ec)

> ### Layering Models:
>
> * Physical Layer (OSI Layer 1)
> * * Specify details about the underlying transmission medium and hardware
> * * All specifications relating to electrical properties, radio frequencies, and signals belong in Layer 1
> Network Interface Layer (TCP/IP Layer 1)
> * * Specify details about communication between higher layers of protocols (Implemented in SW), and the underlying network (Implemented in hardware)
>
> Maximum packet size that a network can support. 
>
> Protocols used to access the underlying medium and hardware addressing. 








