# Week 3 Videos Preview  

***

## ARP Intro 
> ## Address Resolution Protocol 
>
> ### Need for Address Resolution
> * Layer 2 Addresses
>
> * * IEEE 802 MAC addresses
>
> * * used for _**local**_ transmissions between **hardware devices** that **can communicate directly** 
> ex: NIC to NIC 
> 
> * Layer 3 addresses 
> ** Allows for _**indirectly**_ connected devices (on diff. networks) 
> 
> * When you send a request using IP, it is sent one hop at a time, from one physical network to the next
>
> * * At each hop, an actual transmission occurs at the physical and data link layers using MAC addresses 
>
> * * The same happens for each hop, until finally, the router nearest the destination sends to the destination using its data link (MAC) address 
>
> ### Address Resolution
> * Translation from a computer's IP address to an equivalent hardware address is known as _**address resolution**_
> ** and IP address is said to be resolved to the correct MAC address 
> * Address resolution is local to a network
> 
> * The basic operation of ARP involves **encoding the IP address of the intended recipient in a broadcast message**
> * It is sent on a **local network** to allow the intended recipient of an IP datagram to **respond to the source with its data link layer address**
>
> **This is done using a simple request and reply method** 
> 
> ### ARP Order of Request 
> * 1) An Address Resolution Protocol transaction begins when a source device on an IP  network has an IP datagram to send 
> * 2) It must first decide whether the destination device is on the local network or a distant network.
> * 3) If on local, it will broadcast asking for the MAC address of the destination's IP.
> * 4) If on a distant network, it will broadcast asking for the MAC address of the default gateway's (router's) IP.
>
> ### ARP and Default Gateways
> * When a host needs to communicate with a system on a different network- needs MAC of the Default Gateway 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/409e5ca5-37a2-4fe6-b6d4-84fbc3c0e3f2) 

## ARP Caching 
> ## ARP and Performance/Efficiency 
>
> ### Bandwith Issues:
> * Each time a device sends an ARP message, **it ties up the local network** 
>
> * ARP messages aren't large, but having to send **them for every hop of every IP datagram** would represent an unacceptable **performance hit on the network.** 
> 
> ### Performance: 
> * Sending system has to wait for an answer = slow
>
> * The ARP Request message is broadcasted, which means **every device on the local network must use CPU time.**
>
> * **The solution** to the issue is to employ **caching** 
>
> * Along with **reducing network traffic**, caching also ensures the **resolution of commonly used addresses is fast.**
>
> ### ARP Caching and Message Processing
>
> * Sending an ARP request for each datagram is inefficient
> ** Three frames traverse the network for each datagram (an ARP request, ARP response, and the data datagram itself)
>
> * To reduce network traffic
> ** ARP software extracts and saves the information from a response so it can be used for subsequent packets 
> ** The software does not keep the information indefinitely (instead, ARP **maintains a small table of bindings in-memory**.) 
>
> * ARP manages the table as a cache 
> ** The oldest entry is removed whenever the table runs out of space or after an entry has not been updated for a long period of time
> ** ARP starts by searching the case when it needs to bind an address 
>
> ### ARP Cache 
>
> * ARP Info
> ** Kept in an ARP cache in memory on most operating systems 
>
> * Windows-based systems 
> ** Command arp -a is used to view the table contents 
> ** Have utility to view IP and hardware addresses 
>
> * ARP Cache timeouts
> ** Modern OS will set a random initial timeout for an ARP cache entry between 15-45 seconds 
> ** If communication with the entry continues in that time, the timeout can extend to a few minutes. 


## ARP Message Format
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d4642aa6-010b-4bd0-97a2-06743240603d)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fff51b5e-c9c8-44e7-a2f0-1a645a5c8a59)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/cda597ea-21b9-48a1-949a-db87951a7796)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ecf8df99-612d-4f26-b026-b0e6afc82f88)
>
> ### Request Example:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6cfd21fe-3d01-46e1-a801-9a641d77325e)
>
> ### Response Example:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/cc82136a-159c-40f3-b5b5-b3e8fc6d89ec)

## Ethernet 
> ### What is Ethernet
> * Not a cable, but a communications paradigm/protocol 
>
> * Used in Bus, Star, and "Star" like topologies 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3c0e71d8-f525-424e-b036-9fd2aa50cea0)
>
> * Protocol check 
>
> * * Line is checked to see if it's clear, if so, a message sent
>
> * If 2 computers send at the same time -> collision
>
> * Back off for random time and resend 
> 
> ### Protocols and Headers
> * What info do 2 network nodes needs to communicate 
>
> * * Source and destination address 
>
> * * What to do with the data sent 
>
> * * What info would be in an Ethernet Header 
> 
> ### Ethernet Frame Format 
> * The tern frame format refers to the way a packet is organized 
>
> * * Including details such as the size and meaning of the individual fields
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3b18b8bf-d1ca-4c24-8d80-05b2dff3c6a5)
>
> ### What are the addresses used in the Ethernet Header
> * MAC addresses (Media Access Control)
> * 6 bytes - hex
> * * First 3 bytes are the manufacturer address (Dell)
> * * * OUI
> * * Last 3 uniquely identify the device 
> * * * Vendor/address 
>
> ### OUI (Organization Unit Identifier
> * First 25 bits of a MAC address for a network-connected device, which shows the specific vendor for that device.
> * IEEE assigns OUIs to vendors 
> * 2nd 24 bits of MAC is the unique serial assigned to the device by the manufacturer
>
> ###  Ethernet Type Field 
> * Type field in an Ethernet Frame allows a given computer to have many protocols operating simultaneously 
> * Similar to other protocol headers- The **type field** indicates which protocol to send next 
> * 2 Byte Field after the Destination and Source MAC address 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c367265c-4b16-4e41-b0ee-f5e675ff4bdb)
>
> ### EtherType Field in Ethernet Header
> * There are a number of protocols possible, but the most common to see on the data network are:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4fd0382b-f7a6-437e-9299-749789245680)

## MAC ARP Spoofing
>
> ### MAC spoofing
> * MAC addresses are meant to be "unique" but they are easily changed and rarely verified. 
> * * Bypass MAC-based network access controls (switches and/or wireless AP's may restrict access to registered MACs only)
> * * Impersonating another user/system ( harder to trace actions to user/system ) 
> * * Denial of Service / DoS ( Can cause network issues and potentially prevent access to the system from being spoofed )
> * * Redirect Traffic ( Spoofing default gateway or server can result in traffic being redirected to the attacker )
>
> ### ARP Spoofing 
> * A malicious actor sends falsified ARP messages over a local area network
> * This results in the linking of an attacker's MAC address with the IP address of a legitimate computer for a server on the network
> * The attacker's MAC address will begin receiving any data that is intended for that IP address 
> * ARP spoofing attacks can only occur on local area networks (within layer 2 Broadcast Domain)
> * ARP spoofing does not requite the attacker to change their MAC address, just need to convince the victim that the attacker's MAC is what they want.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ee8534ff-fa4c-4b3c-bc69-7108537bc6ea)
>
> * If both the default gateway a n d the attacker respond to an ARP request for the gateway- why does the victim choose the attacker's MAC
> * Gratuitous ARP 
> * * Basically an ARP response that never had a request for it and is how more ARP spoofing programs work.
> * * Used legitimately if an IP or MAC address changes so ARP tables of other hosts can be updated 
> * * Spoofing exploits that by sending out lots of Gratuitous ARP packets 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ef484083-ced8-43e0-ac43-7c1fd54f6650)
>
> ### ARP Spoofing Effects 
> * Denial-of-serve attacks:
> * * Use ARP spoofing to link many many IP addresses with a single target's MAC address
> * * Traffic that is intended for many different IP addresses will be redirected to the target's MAC address, overloading the target with traffic 
> * Session hijacking:
> * * Can use ARP spoofing to steal session IDs, grading attackers to private systems and data 
> * Man-In-The-Middle attacks:
> * * Rely on ARP spoofing to intercept and modify traffic between victims. 


## Preventing ARP Spoofing 
>
> ### Preventing 
> * Layer 2 Switches:
> * * Use a table of MAC addresses to physical port mappings 
> * * Many switches include features to protect against ARP spoofing 
> * Static Mappings 
> * * Associates an IP address to a MAC address on a specific port 
> * * Switch will not allow that MAC used on other ports 
>
> ### Dynamic ARP Inspection (DAI)
> * A security feature that rejects invalid and malicious ARP packets 
> * relies on DHCP snooping on the switch 
> * * DHCP is the service that dynamically assigns IP addresses to hosts 
> * * "DHCP Snooping" listens to the DHCP message exchanges and builds a database of MAC, IP addresses, and physical port
> * When DAI is enabled:
> * * The switch drops ARP packet if the sender MAC address and sender IP address do not match an entry in the DHCP snooping bindings database









