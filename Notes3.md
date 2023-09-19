# Week 4 Videos Preview  

***

## Dynamic Routing Intro 
> ## Routing Protocols 
> * Routing Protocols are just that - Protocols 
> * Routers use "Routing protocols" to exchange routing information with each other 
> * * They send packets to one another about networks and how to access them 
> * Routers use the info to build their routing tables 
>
>  ## Routing Protocols 
> * Types of Routing Protocols:
> * * Interior Gateway Protocols (IGPs):
> * * * Refers to processes running on routers inside an organization's network
> * * Exterior Gateway Protocols (EGPs):
> * * * Refers to processes running between routers bordering directly connected ISP networks
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4ac14005-be66-4f78-a0bb-3b402a2c54fd)
>
> ## What is an IGP:
> * Interior Gateway Protocol
> * Within an Organization
> * Carries information about internal infrastructure prefixes
> * Widely used IGPs:
> * * RIPv2 (Routing Information Protocol)
> * * OSPF (Open Shortest Path First)
>
> ## What is EGP:
> * Exterior Gateway Protocol
> * Used to convey routing information between Organizations 
> * De-coupled from the IGP
> * Current widely-used EGP is **BGP (Border Gateway Protocol)**
>
> ## Why do we Need an EGP:
> * Scaling to a large network
> * Define Administrative Boundaries/Policies 
> * * Control reachability of prefixes
> * * Connect multiple IGPs

## Default Routes 
> ## Switching and Routing Tables 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/a48e974f-c573-4005-aec7-00b320f534e6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4a573a2a-ae89-414b-9212-09c985385ff6)
>
> ## Default Route or Gateway of Last Resort
> * Routers can also add a "Default Route" to their  table 
> * This route will be used by default if the destination network is not in the table 
> * This is commonly used to send all internet traffic to ISP
> * That way, routers on a network like Champlain only need to know the internal Champlain network addresses 
> * All other networks can be sent to the ISP
>
> * This is for Routers- not to be confused with the Default Gateway
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/8322b87d-b414-4f53-9b46-f29f84aecb6b)

## IP Intro
> ## Function of Layer 3
> * The primary job of Layer 3 is delivering messages between devices- **including those on different networks.**
> * In most data networks, IP (Internet Protocol) is the primary Layer 3 protocol
>
> ## Internet Protocol- Important Functions 
> * **Addressing:** Mechanism to identify both the network address, as well as a unique host address of a device interface
> * **Routing/Indirect Delivery:** 
> * * The final destination of a packet is often on a distant network
> * * NIC to NIC - layer 2 transmission - won't work in that case
> * * Therefore, the datagram must be delivered indirectly. (Intermediary devices, and routers, need to route the packet using IP addresses)
> * **Fragmentation and Reassembly:**
> * * Layer 1 (Physical) and Layer 2 (Data Link) have limits on maximum frame size
> * * IP includes the ability to fragment IP datagrams into pieces
> * * The receiving device uses the reassembly function to re-create the whole IP datagram
>
> ## IP Header
> * Other Fields of Interest:
> * Version IPv4 or v6
> * Header Length: Multiply 4 to get byte count
> * TTL: Time to Live 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f5e80597-6bbf-4ecf-ac00-919bc04e593a)
>
> ## Time to Live
> * Why do we need to be concerned about packets roaming forever?
> * Imagine the Postal Scenario:
> * * Letter is sent to an undefined zip code - 00789
> * * Each postal sorting facility decides to send it to their "default" net facility - it could loop through the system forever
> * The same could happen with an IP packet 
>
> ## Prevent Packets from Roaming Forever
> * TTL in IP Header
> * Vale set when Datagram is created
> * 255 is the max
> * Deceased by one as it passes each router
> * If it gets to 0, routers discard
> * * Discarding Router may send an ICMP TTL expired to the sender 
>
> ## TTL in WireShark>
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f0b350b8-aca5-4504-a7e3-5973be6ff733)
>
> ## Different OS Default TTL
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4ad952e9-e199-4a37-8849-f2ce3ee565c9)

## ICMP 
> ## IP Support Protocols
> * White IP is the primary Layer 3 Protocol:
> * Some additional protocols operate within Layer 3 to support IP
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6d15f29b-0e77-40f2-abb6-ef7ba39f7030)
>
> ## ICMP
> * ICMP - Internet Control Messaging Protocol 
> * * IP Support Protocol 
> * * Designed as a health and maintenance protocol 
> * * Not interested in carrying user data- Just system messages 
> * Ping Command typically uses ICMP messages
ICMP contains Two message Types:
Messages used to report errors 
Messages used to obtain info
Echo Request and


 
