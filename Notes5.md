# Week 6 Preview   

***

## `Subnetting Intro`  

> ## Subnetting
>
> Organizations are "assigned" a network address to use on the Internet 
>
> * Assignment is handled by Internet Assigned Numbers Authority (IANA) 
>
> For example, Champlain College uses **216.93.144.0**/20 (Or 255.255.240.0)
>
> This means that Champlain IPs have to start with the same 20-bits


> ## Champlain Network Assignment 
>
> 216.93.144.0/20 assigned to Champlain
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4bdd7be0-d752-4eca-b2f5-8bbc53254415)
>
> **Green is NetID, Red is Host ID**
>
> All of our system's IP addresses have to use the same first 20 bits
>
> For Hosts - we can use the remaining 12 however we want


> ## Subnetting pt.2
>
> However, most organizations need more than one "Network"
>
> As we have learned, there are limits to how many hosts can be on the network because too many will cause broadcast issues
>
> Therefore, organizations can use some of their host bits to create new networks 


> ## Champlain Network Assignment pt.2
>
> **Remember: Champlain can't change first 20,** 
>
> **But changing the mask to /24 can take some more bits from the host to make more networks**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/aa3095fe-036b-40f4-b42d-8933104e4cc5)
>
> **Green: Original Net ID**
>
> **Orange: New bits for Net ID**
>
> **Red: Host ID**


> ## Champlain Network Assignment pt.3
>
> With /24 (or 255.255.255.0) as the mask, each of these is now different networks
>
> * 216.93.144.0/24
>
> * 216.93.145.0/24
>
> * 216.93.146.0/24
>
> * ...
>
> * 216.93.159.0/24


> ## Rules about IP Addresses
>
> All 0's in the **Host ID** refers to the Network itself- cannot be assigned to a host
>
> All 1's in the **Host ID** is the broadcast- cannot be assigned to a host
>
> But, All 0's or all 1's in a **Subnet ID** is okay


> ## Champlain Network Assignment pt.4
>
> 216.93.144.0/20 assigned to Champlain
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/aa62d480-caec-436f-af9a-9e04f0291323)
>
> **Green is Net ID, Red is Host ID**
>
> All of our system's IP addresses have to use the same first 20 bits
>
> For Hosts- we can use the remaining 12 however we want


> ## Subnet Table:
> 
> How many Host IPs can be assigned
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c79b52bb-92a3-443d-b994-115b76fad9ef)


> ## Private and Reserved IP Ranges
>
> Private Ranges to not routable on Internet 
>
> * 10.0.0.0/8
>
> * 172.16.0.0/12
>
> * 192.168.0.0/16
>
> Reserved Ranges 
>
> 127.0.0.0/8 Loopback
>
> 169.254.0.0/16 Link-Local Host Only
>
> 224.0.0.0/4 Multicast 


## `Classful Addressing`

> ## Classful Addressing
>
> IPv4 was originally designed to have 5 default subnet masks- or **classes:**
>
> * based on the **first 4 bits** in the IP address
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/2f032896-a9cf-4575-be68-e0ec8982a84c)


> ## Classes
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/71e4282f-7220-4342-9b59-bb70f25b9877)


> ## Original Classes of IP Addresses
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/dbc2cb08-4c88-40e0-9130-7645fbc84bd9)


> ## Subnet and Classless Addressing 
>
> As the Internet grew the original classful addressing scheme became a limitation. For Example: 
> 
> * Assigned a class B address:
>
> * The includes 65536 addresses
>
> * So 635536 addresses went unused 
>
> Only ~2.1 Million Networks can be assigned which contributed to IPv4 Address Exhaustion
>
> Classes Inter-Domain Routing (CIDR) was introduced by IETE (?) in 1993 to address the limitations of Classful Addressing 


> ## Classes Inter-Domain Routing
>
> CIDR is based on the **Variable-length subnet masking (VLSM)**
>
> * Allows the specification of arbitrary-length subnet masks (**aka prefix**)
>
> * **CIDR notation**
>
> * * IP Network addresses written with a suffix indicating **the number of bits of the prefix** EX: _192.0.2.0/24_ and _153.104.18.0/22_
>
> * * Basically, the prefix is the number of bites used for the Network portion of the IP address


## `Creating Subnet With VLSM`


> ## VLSM Tables - Knowing the Increments 
>
> As we see with /23, there are certain patterns that can help us figure out network addresses:
>
> /23 - 3rd octet increment of 2 (always even) 
>
> /22 - 3rd octet increment of 4 (always multiple of 4)
>
> /21 - 3rd octet increment of 8 (always multiple of 8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/b12aa8d4-93f3-48f2-b2f0-f73911b61417)


> ## Subnetting Techniques: Divide in Half Method
>
> Another technique to figure out the subnets:
>
> Whenever you want to divide a network in half, move the netmask to the right by one>
>
> Each resulting subnet will have half as many possible nodes>
>
> Keep dividing in half until you reach the desired number


> ## Subnetting Patterns 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/790287cf-a7b9-4f4c-8230-e5c08185c84e)


> ## Divide in Half Method (continued)
>
> Interpreting network addresses becomes more difficult with subnetting 
>
> In radiation class C address:
>
> * 192.168.1.**2**  255.255.255.0
> 
> * 192.168.1.0 is the network address
>
> * **2 is the host address **
>
> 192.168.1.**130**  255.255.255.0
>
> * 192.168.1.0 is the network address
>
> * **130 is the host address**


> ## But if we divided that network in half
>
> 192.168.1.0  255.255.255.255.128  or /25
> 
> we now have 2 networks 
>
> 
> 192.168.1.0  255.255.255.255.128
>
> and
>
> 192.168.1.128  255.255.255.255.128


> ## 192.168.1.0 Divide in Half
>
> Netmask 255.255.255.192 or /25
>
> * 11111111.1111111.11111111.00000000
>
> * **"lower"** Subnet 
> 
> * 11000000.10101000.00000001.00000010
>
> * 192     .168     .1       .128
>
> * * Host Range: 192.168.1.129-254


> ## Network and Host Address 
>
> 192.168.1.0 - 127
>
> * The useable nodes are .1-.126
>
> * 192.168.1.24  255.255.255.128 or /25
>
> * The network address is still 192.168.1.2 and the host address is still **2**
>
> This changes for the upper subnet:
>
> * 192.168.1.128-255
>
> * Useable addresses .129-254
>
> * Network addresses 192.168.1.128
>
> * So for 192.168.1.**130**, the network address is 192.168.1.128 and the host address is: ? 

***

## `Subnetting Examples`  

> ## Subnet Example One
>
> Network Address: 129.170.8.0/22 (Subnet Mask 255.255.252.0)
> * Goal: Split this network into four equal-sized subnets 
>
> How many bits do we need for our subnet ID?:
> * 1 bit: Either 0 or 1 -> 2 possible subnets
> * 2 bits: 00, 01, 10, 11 -> 4 possible subnets 
> * 3 bits would give us 8 subnets, 4 would give us 16, etc. 
> 
> How many bits do we need for our subnet ID?: **2 bits**
> * 129 in binary: 10000001 (128 + 1)
> * 170 in binary: 10101010 (128 + 32 + 8 + 2)
> * 8 in binary: 00001000 
> * *  Binary IP: 100000001.1010101010.00001000.00000000
>
> Binary IP: (**/24** with Subnet ID)
> * Network                     Subnet Host
> * 10000001  10101010  000010  00   00000000
>
> First Subnet: Subnet ID = 00 
> * 10000001  10101010  000010**00** 00000000 -> 129.170.8.0 /24
>
> Second Subnet: Subnet ID = 01
> * 10000001 10101010 0000100**1** 00000000 -> 129.179.9.0 /24
>
> Third Subnet: ID = 10
> * 10000001 10101010 000010**10** 00000000 -> 129.170.10.0 /24
>
> Last(Fourth) Subnet: ID 11
> * 10000001 10101010 000010**11** 00000000 -> 129.170.11.0 /24


> ## Subnet Example Two
>
> Network Address: 129.170.8.0/24 (Subnet Mask 255.255.252.0)
> * Goal: Split this network into four equal-sized subnets 
>
> How many bits do we need for our subnet ID?: **2 bits**
> * 129 in binary: 10000001 (128 + 1)
> * 170 in binary: 10101010 (128 + 32 + 8 + 2)
> * 8 in binary: 00001000 
>
> IP Address: **/26** with subnet IP included 
> * Network                     Subnet Host
> * 10000001 10101010  00001000 00 000000 
>
> Subnet 1: ID = 00
> * 10000001 10101010  0000100000 00000000 -> 129.170.8.0 /26
> 
> Subnet 2: ID = 01
> * 10000001 10101010  0000100000 **01**000000 -> 129.170.8.64 /26
>
> Subnet 3: ID = 10
> * 10000001 10101010  0000100000 **10**000000 -> 129.170.8.128 /26
>
> Subnet 4: ID = 11
> * 10000001 10101010  0000100000 **11**000000 -> 129.170.8.193 /26


> ## Subnet Example Three
>
> Given: Two Subnets 
> * 129.170.8.0 /24
> * 129.170.9.0 /24
>
> Questions: For each subnet,
> * What is the network address?
> * What is the Broadcast address?
> * What are the FIRST and LAST useable IPs?
>
> * 129 in binary: 10000001 (128 + 1)
> * 170 in binary: 10101010 (128 + 32 + 8 + 2)
> * 8 in binary: 00001000 
> 
> Network ID                     Host ID
> * 10000001.10101010.00001000.  00000000
> * **The Subnet ID is included in the network ID here** 
> 
> Network Address: Network ID + Subnet ID + All 0's in the Host ID
> * 10000001.10101010.00001000.00000000 -> 129.170.8.0 /24
>
> Broadcast Address: Network ID + Subnet ID + all 1's in the Host ID
> * 10000001.10101010.00001000.11111111 -> 129.170.8.255 /24
>
> First Useable IP: Network ID + Subnet ID + all 0's with trailing 1 in the Host ID
> * 10000001.10101010.00001000.00000001 -> 129.170.8.1 /24 
>
> Last Useable IP: Network ID + Subnet ID + all 1's with a trailing 0 in the Host ID 
> * 10000001.10101010.00001000.11111110 -> 129.17.8.254 /24
>
> **Subnet 2: 129.170.9.0 /24**
>
> Network Address:
> * 10000001.10101010.00001001.00000000 -> 129.179.9.0/24
>
> Broadcast Address: 
> * 10000001.10101010.00001001.11111111 -> 129.170.9.255 /24
>
> First Useable IP:
> * 10000001.10101010.00001001.00000001 -> 129.170.9.1 /24
>
> Last Usable IP:
> * 10000001.10101010.00001001.11111110 -> 129.170.9.254 /24


> ## Subnet Example Four
>
> Example Photo:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ff1a6d45-a357-4fe7-b7aa-9b6bece118be)
>
> Always start with the largest subnet first: Larget subnet boundaries are always valid for smaller ones, but smaller boundaries are *not* always valid for larger ones.
>
> For example: consider arranging /22 and /24 subnets for 129.170.8.0/16:
> * If we start with /22:
> * * 129.170.8.0./22 (ranges from 129.178.8.1 to 129.170.11.254)
> * * 129.170.12.0/24 (ranges from 129.170.12.1 to 129.170.12.254)
> * Net ID            Subnet     Host
> * 1000001 10101010  00001100   00000000 (OK- Subnet covers it)
> BUT, if we start with /24:
> * * 129.170.8.0/24 (ranges from 129.170.8.1 to 129.170.8.254)
> * * 129.170.9.0/22 (ranges from 129.170.9.1 to 129.170.12.254)
> * Net ID            Subnet   Host
> * 1000001 1010101   000010   00 00000000
> * (Won't work because the subnet can't cover the entire range, 9 in binary - 0000**1**00, 12 in binary = 00001**1**00! 
>
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f6dc3822-0bcf-4031-b6d4-a218b0f122b6)
>
> Review Subnet Table:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/a3232b02-6c80-4ee2-b67f-e8827abb055b)





