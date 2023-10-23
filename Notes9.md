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