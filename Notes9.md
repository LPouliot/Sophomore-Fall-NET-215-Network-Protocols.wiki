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
