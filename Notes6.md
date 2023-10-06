# Week 7 Preview

***

## `IPv6 Intro`  

> ## Why IPv6
>
> IPv4's 32-bit address does not scale to the current size of the internet 
>
> Push for more features within IP
> * A mechanism for carrying real-time traffic to avoid route changes 
> * Ability to work with multiple peer servers 
> * Provide the capability for using shared resources 
>
> Why Version 6?
> * IPv5, or ST, was developed as a steaming protocol 
> * Address still only 32-bits - did not fix address exhaustion
> * It was abandoned before ever becoming a standard 

> ## IPv6 Features
>
> IPv6 retrains may of the successful features of IPv4 design, such as,
>
> IPv4 design, such as:
> * IPv4, IPv6 is connectionless (not bound to route)
> * Like IPv4, the header in a datagram contains a maximum number of hops the datagram can take before being discarded.
>
> Despite retraining the basic concepts from the current version, IPv6 changes all the details. 

> ## IPv6 Features
>
> Address Size:
> * Instead of 32 bits, each IPv6 address contains 128 bits
> * The resulting address space is large enough to accommodate the continued growth of the world-wide internet for many decades 
>
> Header Format
> * The header is completely different from the IPv4 header
> * Almost every field in the header has been changed (some were replaced)
>
> Extension Headers
> * IPv4 tried to **include fields in the header** to handle **any specific issue** that might occur in Internet Traffic
> * IPv6 uses a **standard header** and deals with any **optional IP protocol data** traffic via **extension headers** 

> ## IPv4 and IPv6 Comparision 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/bf556a83-04b9-4925-b824-af9799d68612)

> ## IPv6 Base Header Format 
>
> Although it is twice as large as an IPv4 header (40 bytes), the IPv6 base header contains fewer fields 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/877b0b77-0c9c-4cfe-8253-30de3eaa9567)

> ## IPv6 Base Header Format
>
> The base header contains the following fields, in addition to source/destination addresses
>
> VERS (Version 6)
>
> TRAFFIC CLASS
> * Specifics the traffic class using a definition of traffic types
> * Known as **differentiated services** that a packet might need
> * For example, to send interactive traffic (ex: keystrokes/mouse) 
> * * one might specify a class that has low latency 
> * To send a real-time audio across the internet 
> * * a sender might request a path with low jitter 
>
> PAYLOAD LENGTH
> * corresponds to IPv4's packet length field 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/85905b03-d5ea-41cb-b003-c5eb2f704aca)

> ## IPv6 Base Header Format 
> 
> HOP LIMIT
> * Corresponds to the IPv4 TIME-TO-LIVE field 
>
> Field FLOW LABEL
> * Intended to associate a datagram with a particular path
>
> NEXT HEADER
> * Is used to specify the type of information that follows the current header
> * If the datagram **includes an extension header**
> * * **NEXT HEADER field specified the type of the extension header** 
> * If **no extension header** exists 
> * * **NEXT HEADER field specifies the Next Protocol** (ex: ICMP, IP, UDP)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/0f8eab83-3da6-41ad-bb24-4bebb073192c)

> ## IPv6 Packet Structure 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/76b361f3-72d3-47fe-b989-1a6e5facbabd)

> ## IPv6 Packet Formats
> 
> IPv6 packets
> * Consist of a fixed, **constant formal 40-byte Base header**, optional extension headers, and the payload(data)
> * * All encapsulated within a Data Link layer frame 
> IPv6 header
> * Using the fixed-size 40-byte base is designed to **reduce processing time** at the destination and on intervening routers 
> * Imagine an automated mail sorting system if all envelopes were the same size 

> ## CISCO
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/a007b230-3fbd-4ceb-a589-795bfd3951f0)

## `IPv6 Notation and Subnetting`
>
> ## IPv6 Colon Hexadecimal Notation
>
> IPv6 address occupies 128 bits 
>
> Consider a 128-bit number in the dotted decimal notation!!!
> * 105.220.136.100.255.255.255.255.0.0.18.128.140.10.255.255
>
> The designers of IPv6 chose a more compact notation known as the **colon hexadecimal notation**
> * usually abbreviated **colon hex**
> * each group of **16 bits** is written in hex with a colon separating groups
> When the above number is written in colon hex:
> * 69DC:8864:FFFF:FFFF:0:1280:8C0A:FFFF

> ## IPv6 Address
>
> 3ff3:1900:4545:3:200:f8ff:fe21:67cf
> * Colons separate 16-bit fields (2 bytes, 4 hex digits)
> * **Leading zeros can be omitted** in each field as can seen above where the field :0003: is written :3: 
> For example:
> * fe80:0:0:0:200:f8ss:fe21:67cf
> * Can be written
> * fe80:200:f8ff:fe21:67cf

> ## IPv6 Addresses 
>
> IPv6 addresses are typically composed of two logical parts:
> * A 64-it network prefix used for **routing** (think Net ID)
> * * 48 bits is the "Routing Prefix" assigned to an organization
> * * 16 bits for subnetting - the organization can use for internal routing
> * And a 64-bit interface identifier used to identify a **host** (Think Host ID)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/bb267963-fc40-41af-bf4b-3ef2c621f8b4)

> ## IPv6 Subnetting 
>
> 16 bits for Subnet ID is equivalent to IPv4's Class B Network
> * Therefore, an organization can have over 65 thousand subnets which is more than enough.
>
> It is recommended that 64 bits should always be used for hosts addressed because auto-configuration (to be discussed) requires 64 bits. 
>
> IPv6 subnetting works on the same concept as Variable Length Subnet Masking in IPv4. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/0ac06e4f-27c6-451c-8393-24ecd2381696)

> ## IPv6 Netmask 
>
> So what do netmasks look like in IPv6?
> * If we did equivalent to dotted decimal netmasks
> * ffff:ffff:ffff:0000:0000:0000:0000
>
> CIDER Notation is more effective, particularly since there are no real boundaries
> * 1090::9:900:210D:325F/60 - 60 bits for network address, 68 for host
> * fe80:0:0:0:f8ff:fe21:67cf/24 - 24 bits for network address, 204 for host 

> ## Example Network
>
> Champlain College assigned the Prefix:
>
> 2620:E4:C000/48
>
> So can create subnets: Where Green is Subnet and Blue is Host
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f570f91e-64e4-4c32-8555-098782cc718e)

## `IPv6 SLACC`
>
> SLACC Stateless Address Autoconfiguration 
>
> Technology in IPv6 that allows host to assign a host ID (the second 64 of its address) **Without the reliance on a full DHCP server**
>
> Basically - gets the network prefix from the local Router
> * Uses Router Advertisements to find the prefix (net id)
> * Host then generates its 64-bit id:
> * * Often from its MAC address - but also
> * * Embed IPv4 address
> * * Random (to address privacy concerns)

> ## USE of MAC address in IPv6 Address
>
> MAC addresses are unique 
>
> * What is the size of MAC address
> * A3:21:33:b2:11:03
>
> But what if we could add a Network and Subnet ID in front

> ## EUI-64 format - Mac Address in IPv6
> 
> 64 bit unique identifier for each interface
>
> Ethernet uses MAC address:
>
> 1st 24 bits - manufacturer  2nd 24 bits - unique identifier 
>
> **IPv6 adds FFFE in between to bump to 64**
>
> MAC address: 00-21-9b-41-8B-D5
>
> IPv6 address NET_SUB_64_bits:0021"9bff:fe41:6bd5
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9d27fcbd-e6b5-4974-910c-55f290627c15)

> ## Other Differences Between IPv6 and v4
>
> **IPv6 does not use Layer 3 Broadcast**
> * No special address designated for network broadcast (aka all 1's in shot ID  for IPv4-like 192.168.1.255)
> * This impacts services like DHCP which rely on broadcast in IPv4
>
> **No ARP**: Neighbor Discovery and Router Advertisements/Solicitations used instead. Required ICMPv6 and Link-Local-Addresses
>
> ICMPv6 
> * Recall that ICMPv4 was intended to have much broader functionality than simply pinging between devices 
> * ICMPv6 is critical to the function of IPv6 Network - supports:
> * * Neighbor Discovery 
> * * Router Solicitation and Advertisements
>
> Link-Local Addresses...

> ## Link-Local Addresses
>
> An address that is assigned to an interface when it has not received an address any other way
>
> Again - Used more frequently in IPv6
> * Router Solicitation 
> * Neighbor Discovery
>
> IPv4 169.254.0.0/16 (usually only used to tell you DHCP is not working!)
>
> IPv6 fe80::/10 

## `NAT Intro`
>
> ## Private IP's and Modern Networks
>
> IPv4 "exhaustion" 
> * All IPv4 address have been assigned by IANA
> * Most organizations have their own limited Public IP address, or get some from their ISP 
> * Organizations typically have more systems than public IP's
>
> Must use Private IP Ranges for internal systems
> * 10.0.0.0/18
> * 172.16.0.0/12
> * 192.168.0.0/16
>
> Private IP ranges are **not** routable on the internet 

> ## NAT
>
> **Network Address Translation** (NAT) is a method of:
> * **Remapping on IP address** space into another
> * By modifying network address information in **Internet Protocol (IP)** datagram packet headers 
> * While they are in transit across a traffic **routing device** 

> ## NAT in our Labs
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/b3943b22-1b10-4f14-9c96-c212dbbcf5b9)

> ## NAT and the Enterprise 
> 
> Let's look at our Medical Center Scenario again-
> * Assume that the Center's ISP has provided the Public IP Network:
> * * 210.84.27.0/24 - that is 254 Public IPs
> * * That might be enough for the few dozen public-facing servers they operate 
> * * But what about the 1,000's of clients?
>
> NAT can help!
>
> **General Rule**: Clients make connections outbound
>
> So clients can share public IP's
>
> A "NAT" router has to translate the private-to-public IP's
>
> **AND** keep track to those translation so return packets can go to the right client
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1c581a8e-7511-4b9d-8f3b-06673dc6da36)

> ## Why NAT?
>
> **IPv4 address exhaustion** 
>
> NAT allow us to use private IP addresses on Internal Networks **and** share publically routable addresses on the internet 
>
> Ex: An organization with 1,000 user might be assigned 202.202.202.128/25 by their ISP - which is 126 public IPs

> ## NAT and Security
>
> NAT can provide some security - but it is not the primary purpose
>
> Hosts using private IPs cannot typically directly accessed from outside (inbound)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9f5ace3e-1173-4de7-ad05-8ed5a7da046b)

## `PAT Intro`
>
> ## NAT - IP Masquerading
>
> The type of NAT we use in our labs can be called **IP Masqurading**
>
> This is very common on "client" networks
> * Those making outbound connections
> * No servers that need to be accessed from the internet
> 
> In IP masquerading 
> * The **Private Source IP** address that is changed into a **Public** IP address as the "**new**" source address of the outgoing IP packet 
>
> Enables communication through the routy only when the conversation orginated inside the masquerarded network
>
> For example, a client inside the masqueraded network can browse a website outside,
> * but a web client **outside could not browse a website hosted inside** the masqueraded network. 
>
> "Masquerading" routers keep **stateful** translation tables of each conversation to "remember" the original source address when packets return during this conversation
>
>  ## How PAT Works
>
> PAT devices use the Source TCP port number as a way to keep track of different sessions:
>
> (We will cover TCP ports in detail soon)
>
> For client to server packets:
> * Desitination Port is the service (22/SSH, 80/HTTP)
> * Source Port is the "Ephemeral" (1-65535)
> * * (Client just picks one to use)
> * PAT router uses Source Port to track sessions
> * **PAT router uses a table for tracking**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/625ffe88-7f3e-4aeb-b9a8-9336f731ea80)
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e4e30579-b8ac-4eba-8b4f-f11dc0bec5f2)
>
>

> ## Other Considerations for NAT
>
> IP Masquarading and PAT is one common implementation of NAT
>
> However, there are other methods (static, dynamic, port forwarding...) that address such issues as:
> * Internet access to servers using private IP addresses (invound NAT)
> * Remapping from one private network to another
> * And more that you will cover in SYS Admin and Net Desgin classes 

> ## Key Takeaway on NAT for NET-215
> 
> Just like a router will re-write the Layer 2 header of a packet at every hop
>
> A router preforming **NAT** will also rewite the **Layer 3 Header with a new source IP**
>
> And, that router needs to build a table to keep track of those translations, so response packets are sent to the proper client 




