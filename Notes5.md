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









