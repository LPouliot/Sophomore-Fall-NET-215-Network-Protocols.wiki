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
> * ICMP contains Two message Types:
> * * Messages used to report errors 
> * * Messages used to obtain info
> * Echo Request and Echo Reply Obtain Information:
> * * Used by the ping application to test connectivity 
> * * When a host receives an echo request message ICMP software on a host or router sends an echo reply that carries the same data as the request 
> * Errors:
> * * Time Exceeded and Destination Unreachable report errors when a datagram cannot be delivered successfully 
> * * A destination is unreachable if no route exists to the address
> * * A datagram times out if 
> * * * Either the TTL count in the head expires
> * * * Fragments of the datagram do not arrive before the timer expires 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/19c255be-904d-463b-b1fb-8508c6e8de5d)
>
> ## ICMP Header
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/8083b985-9fc5-4293-bc5d-1f23044bb43b)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f614cd5d-db7e-4efa-934b-1f75b923535d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1af4e28c-5124-4f1e-a9c2-d93a072dc3eb)


## OSPF 
> ## Link State Routing Protocols 
> * More scalable method of IGP
> * Routers figure out who their neighbors are
> * After initial convergence:
> * * Only send hello's (keep-alives)
> * * Link State updates with changes 
> * Uses more advanced route-selection methods (notably- **Bandwith**)
> * **Open Shortest Path First (OSPF) is most popular IGP**
>
> ## OSPF and Link State Advertisements 
> * Adjacent Routers:
> * Send "Hello" messages to each other every 10 seconds (default)
> * Changes (such as new network info from R1) are propagated through Link State Advertisements (LSAs) as needed 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/dc83d95f-bd77-4426-8e39-d22ecde96ab2)
>
> ## EX of OSPF LSA
> * LSA for announcing a network 
> * * Network 10.4.0.0/22
> * * Advertised by router 3.3.3.3
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/65b8df6f-e359-496f-9479-80a1385a13ca)

## RIPv2 
> ## Routing Information Protocol (RIP)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/cdecb860-c10a-4246-81e6-f767fd95e163)
>
> * **RIPv2:**
> * * Routers send out broadcasts/multicasts with their routing table 
> * * Other routers listen, and update their tables accordingly 
> * * Typically send tables every 30-60 seconds
> * RIP is a **Distance Vector** Routing Protocol:
> * * Routing preference is based solely on Hops (How many routers between networks)
> * PRO: Very easy to configure (Great for simple/smaller networks)
> * CON: Noisy (lots of broadcasts), slow to converge, does not scale to large or complex networks 
>
> ## RIPv2 - IGP
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/06efd2c7-141b-4d5c-992c-e75c4cdc0856)
>
> ## RIPV2 Protocol 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c9016361-3731-492c-a292-400e626edc1d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fb51c249-f5e7-44e9-b09e-8e48c49da697)

## Routing Intro
> ## Demon Spawn
> * PC0 could not spring PC2
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/246e84bc-9d4d-4fe1-9c19-465c5d94fc15)
>
> * We connected the two routers 
> * by adding their interfaces to another network
> * We can call that network net 5
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/0ae43795-7a1b-418d-99b9-0ac9019bf9ea)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1732b91c-1444-4875-802d-395e8a26cd1e)
>
> ## The Answer: Routing 
> * Routers are devices that transfer packets between different networks
> * * These generally serve as the boundaries between networks
> * IP networks use the Net ID portion of the IP address to identify the specific network
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3a198bde-9c1f-4b1d-b7e8-0812c97d8cff)
>
> * Routers inspect the Layer 3 header of packets 
> * Makes decisions based on the IP address info in the packet
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/70680227-defd-479c-b2a4-deba030e19b5)

## Routing Tables
> ## Routing Tables
> * To determine where to send a packet, routers will consult a routing table that contains the forwarding guidelines that the router should follow.
> * Routing table entries requite 4 pieces of info:
> * * **Network Address:** The address of a network
> * * **Subnet Mask:** The subnet mask for the given network
> * * **Next Hop:** The IP address of a neighboring router it should send packets within the given network to
> * * **Interface:** The router's own physical interface that it can send the packet out of to reach the Next Hop
>
> ## Routing Tables
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/700e8767-a8b6-4a7d-809f-eefe8228426e)
>
> * Routing tables may also have other data items:
> * * **Distance** (how many hops to the network)
> * * **Preference** (If there are more than one entries for same route)
> * Note that the router does not need to know the whole path to the destination, it just needs to know the next router
>
> ## Routing Tables vs. Switch Tables
> * Switching is **Layer 2**:
> * * Look at the Layer 2 headers and monitor the MAC address
> * * Switches keep track of MAC addresses and the ports they are on 
> * * Will forward packets to the appropriate port based on MAC
> * Routing is **Layer 3**:
> * * Builds table of Network IDs and the IP of the next router in that direction
> * * Inspects packets for NetID of IP address and forwards to the next router on the way 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/76e5e7b7-e51f-4f20-9e10-387381f173a5)



 
