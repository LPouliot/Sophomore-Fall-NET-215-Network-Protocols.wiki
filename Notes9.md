# Week 10 Preview

***

## DCHP Intro 

> ## `Dynamic Host Configuration Protocol`
>
> DHCP: Used to dynamically (automatically) assign IP addresses to host
> * Also includes additional network configuration 
> DHCP Server: run a service to assign and track IP addresses

> ## `DHCP`
>
> Dynamic Host Configuration Protocol 
> * What network configuration information does a client need to communicate on the network:
> * * IP address
> * * Subnet Mask
> * * Default Gateway/Default Router 
> * * DNS Server Address 
> * Are you entering that information when connecting to a Cafe's Wi-Fi
> * No, DHCP is a protocol that will assign that info. 

> ## `How does DHCP Work`
> 
> Based on old knowledge of network, how does DHCP work:
> * Client has no IP configuration yet
> * It does not know what network (subnet) it is on
> So it has to call out and ask for an IP address

> ## `DHCP`
>
> The DHCP employs a connectionless service model, using the User Datagram Protocol (UDP)
> 
> It is implemented with **Two UDP port numbers** for its operations which are the same as for the older BOOTP protocol 
> * UDP port number **67** is the **destination port of a server**
> * UDP port number **68** is used **by the client**
> * Therefore, UDP does not use ephemeral port

> ## `DHCP Operations`
>
> DHCP has two primary Operation Phases
>
> DHCP Initialization Process:
> * This is the process that clients use to request, receive, and confirm an "IP Address Assignment" from a DHCP Server
> DHCP Renewal Process:
> * Once a client has an assignment (aka: "lease"), it coordinates with the DHCP server to see if it can continue using the IP 

> ## `DHCP Initialization Operations`
>
> DHCP Initialization Operations fall into four phases:
> * Discover: Client attempts to discover a DHCP server
> * Offer: IP lease offer from server to client
> * Request: Client requests to use the IP lease sent by the server
> * Acknowledgment: The server sends an acknowledgment to the client that the lease was accepted.
> These stages are often abbreviated as DORA for discovery, offer, request, and acknowledgment. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d774b29d-9373-4bcd-8bf2-ece59f4106b5)

> ## `Why the 4 steps (DORA) instead of 2 (DO)`
>
> Why does DCHP require a 4-step process
> 
> Because:
> * Multiple DHCP servers for redundancy - a client could  get multiple offers
> * Users UDP, the Request an Acknowledgement confirms that the offer was received and accepted 
> * With just DO, an attacker could spoof lots of DHCP requests
> * * Without a confirmation process, the server would assign all the available IP's
> * * That means legitimate clients can't get IP's- aka: Denial-of-Service 

> ## `DHCP: Renewal and Rebinding`
>
> **DHCP Operations:**
> * **Initialization** (DORA)
> * **Renewing:** Process for client to request continued use (renewal) of its lease
> * **Rebinding:** If client does not hear back from the original DHCP server- will broadcast a request (Rebind) to see if another DHCP server will let it use the same IP
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c0c9a6a8-a348-493c-ba3a-bb4eef24cf81)
>
> **Renewal**
> * By **Deafult** the renewal time value **(T1)** is 50 percent of the lease period
> * The client generates DHCPREQUEST messages as **unicasts to the server** that holds the lease.
> * If the server and lease are still available, the server responds with a DHCPACK message, which renews the lease and restarts the lease time clock.
> **Rebind**
> If the server does not respond, the client continues to send requests until it reaches the rebinding time **(T2)**
> * **T2 defaults to 87.5 percent of the lease period**
> * The client then sends DHCPREQUEST messages as broadcasts from any DHCP server
> **Expiration**
> * If the lease time expired with no response from any DHCP server, the **client's IP address is released and all client TCP/IP stops**
> * **Except** for the transmission of **DHCPDISCOVER broadcasts** which are used to request **new configuration** parameters from a DHCP server.

## DHCP Header

> ## `DHCP Header - Revisted`
>
> **OpCode**
> * Indicates whether the packet is a request or a reply
> **Hardware Type**
> * The type of hardware address
> **Hardware Length**
> * The Length of the hardware address
> **Hops**
> * Used by relay agents to assist in finding a DHCP server
> **Transaction ID**
> * A random number to pair requests with responses 
> **Seconds Elapsed**
> * Seconds since the client first requested an address from the DHCP server
> **Flags**
> * Types of traffic the DHCP client can accept (Unicast broadcast and so on) 
>
>
> **REMEMBER- DHCP IS AN UPPER-LAYER PROTOCOL**
>
> **The addresses in DHCP are for DHCP Operations and distinct fields from Layer 2 and Layer 3 addresses in packet**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/96d88365-81a2-40b8-9f44-6a617c815602)

> ## `DHCP Options`
> 
> DHCP messages often include lots of Option Fields
>
> However, the only option required in all DHCP packets is the Message type option (Option 53)
>
> There are 8 message types
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6b033c5c-84b3-41c0-be1e-837fd44b227a)

> ## `Discover Packet`
>
> Notice:
> * Layer 2: Ethernet
> * Layer 3: IP
> * Layer 4: UDP
> * Layer 5: DHCP
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/8ef15aaa-4468-4de7-a832-f5135072f0c8)

> # DHCP Relay
>
> Remember: **unconfigured clients have no IP configuration**
>
> They don't know their subnet, default router, DHCP server
>
> All they can do is broadcast into the wild 
>
> **Broadcast are Layer 2 only**
>
> Layer 3 devices (routers, servers) can be configured as DHCP relays (aka: helpers)
> * Pick up broadcasts and forward to the DHCP server

> ## `DHCP Relaying`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3710c7e2-cc73-4ee4-bc65-5d6617ea7491)


## DORA Details

> ## `Breaking down DORA: Discover`
>
> **The Discover Packet:**
> * The client has no IP address, and doesn't know what network it is on.
> * "The shout into the wilderness" from the client
> * **Layer 2:**
> * * The client knows nothing, so the Destination MAC is FF:FF:FF:FF:FF:FF - **The global Layer 2 Broadcast**
> * * The client uses its own MAC as the Source MAC
> * **Layer 3:**
> * * The packet is sent to destination IP: 255.255.255.255.255 **The global Layer 3 Broadcast**
> * * Source IP is 0.0.0.0 because the client doesn't have an IP yet

> ## `Discover Packet`
>
> Notice:
> * Layer 2: Ethernet
> * Layer 3: IP
> * Layer 4: UDP
> * Layer 5: DHCP
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c5f9ce0e-f170-4491-83d1-28683316febb)

> ## `Breaking DOWN DORA: Offer`
>
> **The Offer Packet**
>
> * The second packet in the process is sent from server to the client
> * It includes valid IP addresses in its IP header, showing a packet traveling from 192.168.1.5. to 192.168.1.10.
> * The client doesn't have an IP address yet, so the server will first attempt to communicate with the client using its hardware address, as provided by ARP
> * However, it will include the offered IP address as the destination in its IP header

> ## `Offer Packet`
> 
> Notice:
> * Layer 2: Correct MACS
> * Layer 3: IP
> * * Source is IP of DHCP Server
> * * DST is offered IP address
> * Layer 4: UDP 67 o 68
> * DHCP (BOOTP)
> * Includes the offer with lots of config info
> * IP address, mask, default router, DNS Server, IP of DHCP server
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/517c356b-fa70-4b19-913e-271c54fe2fe4)

> ## `Request Packet`
>
> Notice the Layer 3 Header:
> * Still comes from IP address 0.0.0.0
> * As the client has not completed the process of obtaining an IP address
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/82d793b7-5a2d-4bcd-a2aa-7169f718c36b)

> ## `Breaking Down DORA: Acknowledge`
> 
> **The Acknowledgement Packet**
> * The final step of the process
> * The DHCP server sends the requested IP address to the client in an acknowledgment packet
> * And records that information in its database
> * The client now has an IP address and can use it to begin communication on the network 

> ## `Acknowledge Packet`
>
> Final confirmation
> 
> From Server to Client
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/59a84a2a-586b-4b72-b640-73b8976262f5)

> ## `How long should DHCP Leases Last`
>
> **It depends:**
> 
> How frequently do clients join and leave subnet?
> * Wireless in the Dining Hall vs
> * Lab Machines in Foster or Skiff
> Highly static subnets could have lease times in hours or days
> * Like our lab systems
> * Reduces broadcasts traffic and potential address changes on clients
> Highly dynamic subnets could have lease times in minutes 
> * Like Dining Hall Wireless
> * Prevents server continuing to hold leases long after the client has left the network 


## Ports

> ## `Layer 4 Addressing - Software`
>
> How long can systems support multiple applications using a single IP address:
> * TCP and UDP use the concepts of **ports** and **sockets** for virtual software addressing 
> * Ports and sockets **enable many applications to function simultaneously on an IP device**

> ## `Layer 4- Process Multiplexing/Demutliplexing`
>
> This example shows different applications communication between a client and a server
> 
> **Sent data is multiplexed for transmission** using the same IP and physical connection
> 
> **Received data is de-multiplexed** and passed to the appropriate application 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3f8a3ef6-379e-4edf-b03c-0dfea8a76e97)

> ## `How do Systems Keep Track? TCP/UDP Ports`
> 
> Source and Destination port numbers are included in the TCP and UDP Headers
>
> 16-bit fields allow for 65,535 possible ports 
>
> Each port within a particular IP device identifies a particular software process
>
> (De)Multiplexing with port numbers 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d33a8121-3050-4be8-8720-99ef76c79dd4)

> ## `Port Number Assignments`
>
> IANA Manages port-number assignments to ensure universal compatibility around the global internet.
> * The numbers are divided into three ranges:
> * * Well-known port numbers used for most common applications: **0 TO 1023**
> * * Registered port numbers for other applications: **102 TO 49151**
> * * Private/dynamic port numbers that can be used without IANA registration: **49152 TO 65535**
> * That being said- System admins can configure/change port numbers easily 

> ## `Ports and the Client-Server Model`
>
> Think about how ports need to work in our typical Client-Server communication:
> * Clients initiate communication using TCP and UDP
> * * So **they need to know the port number of the server process**
> * Servers must port numbers known by their clients
> * * **Thus, well-known/registered port numbers identify server processes**
> Therefore, **Clients send requests** using the **known server port number**as the **Destination port number**
> 
> For example: a request to a web server with Destination Port 80
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e5a69101-4eb4-4e0e-b9a0-3d4c8c9df238)

> ## `Client (Ephemeral) Ports`
>
> As Servers respond to Clients
> * The client does not need a "Known" port
> * It can pick a random one and include it as the source port in the initial request
> * The server will then know, what port to send the response to
> Ex: 3022 as the Client Host
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/b78794ec-c81e-452d-8eae-bae4281977f3)

> ## `Sockets`
>
> **Socket:** The overall identifier of a TCP/IP application process on a device is the **combination** of its **IP address** and **port number**
>
> Specified using the notation <_IP Address_>:<_Port Number_>.
>
> EX: if you have a website running on IP address 41.199.222.3, the socket corresponding to the HTTP server: **41.199.222.3.80**

> ## `Socket Pair`
>
> **Socket Pair:** Each **Connection** is uniquely identified using the combination of the **client socket and server socket**
> 
> Contains four elements:
> * 1) The Client IP address
> * 2) The Client Port
> * 3) The Server IP address
> * 4) The Server port 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/76ddd9a0-6c2b-4974-8643-0f57eb58f398)

## Intro to UDP

> ## `What is UDP`
> 
> When it comes to transport layer protocols, we have two options to consider:
> * **Transmission Control Protocol (TCP)**
> * * Provides ports for transport layer addressing
> * * Guarantees that data will arrive, arrive completely, and arrive in order
> * * Handles flow control with sliding window systems
> * **User Datagram Protocol (UDP)**
> * * Provides ports for transport layer addressing 

> ## `UDP Header`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3539e291-32e7-4d1e-be2f-de917a96a236)

> ## `Why Use UPD`
> 
> UDP is designed to be simple and fast
> * TCP requires much more overhead
> * More overhead means more complexity, which means less performance
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/29642664-4aa7-420a-a4c0-71ad6f4ab724)
>
> UDP is a viable option when:
> * **Performance Is More Important Than Completeness**
> * * Streaming is a common example
> * * Humans only notice significant disruptions
> * * Retransmissions are not helpful for a prior point in the stream
> * Your Exchanges Are "Short but Sweet"
> * * Simple request/reply exchange, such as DHCP and DNS
> * Your Applications Handles Reliability Elsewhere
> * * Some modern protocols use UDP and add some TCP-like features in the application layer (Layer 7) 

> ## `UDP vs TCP Applications`
>
> **TCP Apps:**
> * Need **reliability and flow control**
> * Don't care about the performance loss due to overhead
> * For example, transferring files between machines uses TCP, because the loss of any portion of the file renders the data useless 
>
> **UDP Apps:**
> * **Don't really care if some of the data gets lost,** such as if you are streaming video or multimedia
> * **Don't require acknowledgment or flow control functionality**
> * UDP is also a good match when the **application itself chooses to provide some other mechanism** to make up for the lack of functionality in UDP. 
