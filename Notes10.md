# Week 11 Preview

***

## DNS Intro 

> ## `Network Connections Over IP`
>
> Consider the following scenario: Alice wants to connect to Bob's server using Python
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/854aa0a5-94f1-4d71-b1d4-b7cfe5f9a9ea)
>
> We can ARP for the default router's MAC, but what happens if Alice doesn't know Bob's IP address?
> * Ex: knowing google or amazon's IP?
> * But do know google.com and amazon.com
> People like names - and computers like numbers
> * It would be very difficult to remember all of the IP addresses for servers we visit
> Sometimes the IP isn't always consistent 
> * Load-balancing, virtualization, and other technologies mean that IP's might change often. 

> ## `Domain Name System (DNS)`
>
> The distributed, hierarchical naming structure for internet systems
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/201d2d8f-fd87-4d82-b77b-470a9b3c6650)

> ## `The DNS Protocol`
> 
> DNS Operates over **UDP**
> * Meets the "short and simple" characteristic of UDP apps
> * If a query is lost - the client can just ask again
> DNS primarily uses **UDP port 53** as the server port and an **ephemeral** port on the client
> * TCP port 53 is sometimes users as well
> DNS is a Request/Response Protocol 
> * Uses a DNS ID Number to match the Query and Responses 

> # Domain Name System (DNS)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/545b2ca2-708a-4399-85bc-b0a64d34423b)
>
> Root DNS Servers: The "Top" of the hierarchy 
> * The authoritative name servers that serve the DNS root size
> Configured as **13 named authorities**
> * But in Physical form, they are a network of hundreds of servers 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ca60e647-6e7c-49a0-be61-56daba46612d)
>
> Top-Level Domain (TLD) Servers
> * Responsible for domains like .com, .net, .org, .gov, and so on.
> Authortaitve Name Servers 
> * The servers that actually provide the answer for a query about a specific name in a zone/domain
> * EX: IP addresses for google.com hosts can be answered by the authoritative name servers for the google.com domain


## DNS Headers
>
> ## `DNS Header`
>
> **Identifier(ID Number):** Associates DNS Queries with Responces 
>
> **Q/R:** Is it a Query or Response 
>
> **AA:** Are answers from the "Authortitiave Server" for that domain 
>
> **RD:** The Client would prefer Recursion
>
> **RA:** the Server supports Recursion
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1eba5a72-6956-4d82-9994-f0846b88108d)

> ## `Simple Query`
>
> Using UDP Port 53
>
> Stand Query 
> * Recursion Desired 
>
> Asking 1 Question
> * What is the A Record of wireshark.org?
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/a4ba131b-c122-4edb-8f99-7f685b522612)

> ## `Simple Response`
>
> 1) DNS ID # (Transaction ID)
> * Matches Query
> 2) Query Response 
> * Recursion was desired
> * Recursion is available 
> * **Not the Authoritative Server**
> * (Got answer from another server)
> An Answer to the Question follows 
> * Question included 
> Answer
> * It was an A record
> * So, IP provided
> * **What is the TTL**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1beaa536-da9e-4e0f-8496-d641dcbd1858)

> ## `DNS Caching`
> 
> Just like with ARP, it would be inefficient to make systems and name servers continually ask the same questions over and over
> * How often do you think the Champlain DNS servers are asked to resolve Google.com
> DNS records include a TTL value
> * Time-To-Live
> * In Seconds 

> ## `DNS TTL`
>
> Time to Live. or TTL, is the **"expiration date"** that is put on a DNS record
> 
> The TTL tells the recursive server or local resolver how long it should be kept said record in its cache 
> * the longer the TTL, the longer the resolver holds that info in its cache
> * The shorter the TTL, the shorter amount of time the resolver holds that info in its cache 
> System and Network Admins have to strategically plan TTL's 
> * Balance query volume to server (Longer TTL) **and**
> * Quicker propagation if Record changes (ex: new IP Address) (Shorter TTL)


## DNS Records Resolution 
>
> ## `Domain Name System (DNS)`
> 
> Authoritative Name Servers contain "records" for the domains they are responsible for 
>
> Resource Records (RRs): Contain the name-resolution information. Includes:
> * Name (Fully-qualified Domain Name (FQDN))
> * Type (The Type of Record)
> * TL (Time is seconds that the answer can be cached 
> * Value (What the FQDN resolves to- either an IP or other FQDN)

> ## `Some Resource Record - Types`
> Type = A ( A = IPv4 and AAA = IPv6 ) 
> * Name is the hostname 
> * **Value is the IP Address**
> * This type is simply a hostname-to-IP Address mapping
> Type = NS
> * Name is the domain ex: champlain.edu
> * **Value is the hostname of the authoritative name server for this domain**
> * This type is used as a routing function for queries 
> Type = CNAME
> * Name is the alias name ex: www.champlain.com
> * **Value is the canonical name** ex: serverest.backup2.amazoneast.com
> Type = MX
> * Name is domain name 
> * **Value is the name of the mail server associated with this domain**

> ## `Domain Name System (DNS)`
> 
> One method of name resolution:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/aec2bae5-06b5-4900-abf0-f1005b36131f)

> ## `DNS Resolution Techniques`
>
> DNS has two methods of resolution:
> * Iterative
> * Recursive 
> 
> For Iterative:
>
> When a client sends an **iterative request** to a name server:
> * **The server responds the name of another server** that has the information
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1ef3b14c-ee42-48cd-a540-0f3489875ab7)

> ## `DNS Resolution - Recursive`
>
> **Recursive Resolution**
> * A client sends a request to a server
> * That server then sends requests to other servers (iterative) to find the necessary records
> * And then returns, them to the client 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/28ec74da-76f0-49a8-8fa2-8d81d5122fcc)

> ## `DNS Recursion`
> 
> Not all servers support Recursion
>
> Typically, local DNS servers will support recursion only for clients on it's local  network 
> * EX: Champlain Name Servers would only perform recursions to clients on the Champlain network
>
> This is for security and performance issues

> ## `Open Resolves and Amplification Attacks`
>
> If a DNS server supports recursion to the outside world:
> * Known as Open Resolver
> * Can be used for Denial-of-Service Attacks
>
> DNS uses UDP, so the source address of requests can be spoofed
>
> The spoofed requests use victim's IP
>
> All answers get sent to victim
>
> Can "Amplify": Small Question and Large Answer 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/43d89084-5b8e-43c4-aa0d-c3bcdc87c17b)

## VLAN Intro
>
> ## `LANs So Far:`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fc15d915-d0ac-4949-9134-3df37d4293be)

> ## `Imagine This Scenario`
>
> Company has a 3-story office building
>
> Workers from Engineering, Marketing, and Accounting are spread across all 3 floors
>
> For security reasons, Engineering, Marketing, and Accounting each require their own network
>
> This could be a problem if you needed a switch for each network on every floor.
>
> **_Big Mess!_**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9339f5ba-f163-45dc-a429-700cf9a7b36f)

> ## `Virtual LANs to the Rescue`
>
> A VLAN IS:
> * A group of devices one or more LANs that are configured to communicate as if they were attached to the same wire 
> * When in fact, they are located on a number of different LAN segments
> * Because VLANs are based on logical instead of physical connections, they are extremely flexible.
>
> **_VLAN DIAGRAM_**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/eb0bdf12-7eec-46d2-9a4c-7f521c505473)

> ## `A but about VLANs`
>
> VLANs define broadcast domains in a Layer 2 network
> * A broadcast domain is the set of all devices that will receive broadcast frames originating from any device within the set 
> * Broadcast domains are typically bounded by routers because routers do not forward broadcast frames 

> ## `A Switch with VLANs`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/02bcf6e8-c5c3-493c-b042-bd094c2bf358)

> ## `VLANs Span Switches`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/5084769f-1ff3-4e1f-a68c-7a724b982a14)

> ## `VLANs and Layer 3`
> 
> Traffic **cannot pass directly to another VLAN** (between broadcast domains) within the switch or between two switches. To interconnect two different VLANs, you **must use routers** or **Layer 3 switches**
>
> VLANs are often associated with IP subnetworks. EX: all of the end stations in a particular IP subnet belong to the same VLAN. **Traffic between VLANs must be routed**
> * EX: Engineering, Marketing, and Accounting are all different subnets 


## Configuring VLANs
>
> ## `VLANs and Switch Interfaces`
>
> When using VLANs, switchports need to be configured/defined for the appropriate VLAN
>
> Two types of port configurations:
> * **Access:** An access port is for end-devices. Can only be assigned a single VLAN
> * **Trunk:** Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLANs to span across multiple switches 
> * * Trunk ports "tag" the packets with the VLAN ID #
> * * The VLAN ID #s must be consistent across switches 

> ## `Access and Trunk Ports`
>
> EX: is we look at the picture, the ports with the Blue and Red computers would be **Access Ports**
> * Those ports can only be in **one VLAN**
> * Either VLAN 10 (Blue) or VLAN 20 (Red)
> The Ports connecting the two switches are Trunked
> * **Those ports can send packets on multiple VLANS (10 and 20)**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/047a66fc-fb44-4525-a753-1edfc36c13d8)

> ## `Which systems can ping each other`
>
> Machines can only reach other machines within their VLAN
> * VLAN 10 can only ping VLAN 10
> * VLAN 20 can only ping VLAN 20
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/268b09c2-b7c8-45a7-8546-3d7b6134b3af)


> ## VLAN Tagging 
>
> ## `VLAN Tagging`
>
> So how do Trunk ports know what VLAN a packet is for
> * In other words, how do the switches know that a packet between 1st Fl Marketing PC and 3rd Fl Marketing PC are on VLAN 20 (Marketing?) 
>
> In general, a technique known as **VLAN tagging** is used
>
> As packets are sent from one switch to another
> * A "tag" is added to the Ethernet header with the VLAN ID
> * Or if untagged, the switches assume it is on the "Native" VLAN
> * * The Native VLAN is essentially a default VLAN
> * * Native VLAN can be defined by Admin

> # `IEEE 802.1Q (Dot1q)`
>
> Dot1q is a common VLAN tagging standard for Ethernet 
>
> The 802.1Q header is inserted into Ethernet frame before crossing **Trunk Ports**
>
> 32 Bit Header (4 byte)
> * 16 bits is the Tag Protocol ID
> * Last 12 Bits is the VLAN ID Number
> * * EX: 10 for Engineering, 20 for Marketing
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/790bf4bf-4fde-4026-be1a-571f45faf733)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/02f6ffa5-a741-4a98-9a23-bb75b7304b53)

> ## `802.1Q Format`
>
> **Tag protocol identifier (TPID)**
> * A 16-bit field set to a value of 0x8100 in order to identify the frame as IEEE 802.1Q-tagged frame.
>
> **Tag control information (TCI)**
> * A 16-bit field containing the following sub-fields:
> * * **Priority code point (PCP)**: A 3-bit field which refers to the IEEE 802.1p class of service 
> * * **Drop eligible indicator (DEI)**: A 1-bit field. May be used to indicate frames eligible to be dropped in the presence of congestion
> * * **VLAN Identifier (VID)**: A 12-bit field specifying the VLAN to which the frame belongs 
> * * * * The hexadecimal values of 0x000 and 0xFFF are reversed 
> * * * * All other values may be used as VLAN identifiers, allowing up to 4,094 VLANs
> * * * * **However**, many **devices have limits on how many VLANs they can support**
> * * * * So, any valid VLAN number can be used but switch may only support 255 VLANs total

> ## `VLANs and Routing`
>
> What needs to be added to allow VLAN 10 and 20 to communicate
> * A Router
>
> If you mirrored (grabbed) packets from a switch ports - which ports would let you see a 802.1Q field in the header?
> * The ports that connect the two switches (trunk ports)
> 
> Which layer header has the 802.1Q Field
> * Layer 2 (added to Ethernet Header)



