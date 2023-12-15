# Final Exam Study Guide
# Review midterm questions (Need to find them)

### Practice Quiz:
* [Pratice for Final Review](https://docs.google.com/forms/d/1C8HWXQWrLBcsUWuAKESYa3zR117-JSzWrThGrxw1UWs/viewform?pli=1&pli=1&edit_requested=true)
*
* [VLSM calculator (For splitting subnets with nodes)](https://subnettingpractice.com/vlsm.html)

## Possible Question Types:

### Part 1: 
* will feature primarily multiple-choice and short-answer questions. There will also be some math questions based on the numerical values of certain network concepts (server port numbers, header field sizes, HTTP status codes), so be ready for those!

### Part 2: 
* will feature larger questions that will involve investigating packet captures with Wireshark, building small networks with Packet Tracer, and making networking decisions based on scenario criteria (for example, would you use protocol A or protocol B in this situation?)

## Exam Topics:

`Network Protocols Overview`
* Definition of a Network Protocol
* Definition of Protocol Suite
* OSI Model: Order and basic purpose of the 7 layers
* Encapsulation: The role of “headers”

`Ethernet and ARP`
* Ethernet Frame Format
* MAC Address format and OUI
* Need for Layer2-Layer 3 Address Resolution
* Address Resolution Protocol - Order of Request
* ARP general message format
* ARP and Default Gateways
* ARP Caching
* Security concerns with MAC Spoofing
* Security concerns with ARP Spoofing

`VLANs (Not Previously Tested)`
* VLAN Definition and Purpose
* VLAN and implementation of Subnetting
* VLAN Access vs. Trunk Ports
* Purpose of 802.1Q header

`Layer 3- Internet Protocol (IP)` 
* IP Important Functions
* IP Header Fields
* Time-to-Live
* Routing Principles
* Routing Tables
* Need for Routing Protocols
* Distance Vector vs Link-State Routing Protocols

`Layer 3 - NAT`
* Purpose of NAT
* Functions of a NAT'ing Router
* IP Masquerading
* Port-Address-Translation (PAT)

`Layer 3 - IPv6`
* IPv6 address format (size, colon hex, zero compression, leading zeros)
* IPv6 Standard Subnetting (16-bit ID)
* IPv6 Header and differences with IPv4

`Subnetting`
* The following table will be provided - KNOW how to use it!
* * [VLSM-Table.pdf](https://champlain.instructure.com/courses/2088096/files/280038721/download?wrap=1)[Download VLSM-Table.pdf](https://champlain.instructure.com/courses/2088096/files/280038721/download?download_frd=1)
* IP addresses for broadcast and network itself
* Useable host IP ranges per subnet
* CIDR and standard Subnet Mask notation

`Layer 4 - General Layer 4 and UDP`
* Layer 4 Multiplexing/De-multiplexing (UDP and TCP)
* Layer 4 ports (UDP and TCP) if the header has ports then UDP (and TCP)
* Sockets (UDP and TCP)
* Types of Applications that use UDP
* UDP Header

`Layer 4 - TCP`
* Features of TCP (connection-oriented, reliability...)
* 3-way Handshake and TCP "Flags" (SYN, FIN, ACK)
* Sequence and Acknowledgement Numbers
* Connection Termination 
* TCP Window Size
* TCP Sliding Window (basic operation)
* TCP Zero Window
* TCP Retransmission
* If the header has ports then TCP (and UDP)

`Upper Layers - DHCP`
* DHCP Operations Phases
* DHCP Initialization and understanding of 4 steps (DORA)
* DHCP Leases
* DHCP Renewal and Rebinding
* Parsing DHCP Headers

`Upper Layers - DNS`
* The need for address resolution
* DNS Hierarchy and Levels (Root, TLD, Authoritative)
* Role of Resource Records
* Iterative and Recursive Queries
* Parsing DNS Requests and Responses


`Upper Layers - HTTP (Not Previously Tested)`
* Decoding a simple URL
* HTTP Messages (Request/Response)
* Parts of a HTTP Message
* Request Packet Format/Syntax
* Common HTTP Methods 
* Response Packet Format/Syntax
* HTTP Status Code Ranges
* Purpose and example of HTTP Request and Response Headers
* Differences between GET and POST requests

`Upper Layers - HTTPS (Not Previously Tested)`
* Cryptography Terms
* Basic definition, benefits, and function of Symmetric Key Cryptography
* Basic definition, benefits, and function of Asymmetric Key Cryptography
* Basic function of TLS
* Role of Digital Certificates in TLS
* General understanding of TLS Handshake
 













