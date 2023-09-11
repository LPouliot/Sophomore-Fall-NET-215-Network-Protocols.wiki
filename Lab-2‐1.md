#  Lab 2-1: OSI Observation Capture

## Objective: In this lab, students will observe traffic in a simple LAN

## Goals:

> Understand the role of MAC addresses in LAN communication
> Observe ARP communication
> Introduce basic features of Wireshark and traffic analysis

## I. Observe a simple capture - Ping the Default Gateway
>
> * Capture a "ping" to the default gateway (for Skiff, this is 192.168.1.250; from your home network, you can use the "ipconfig /all" command to identify your gateway, or in linux use ip addr)
> * On your classroom Workstation, open a command prompt (start button and then cmd.exe)
> * Type "ipconfig /all" and record the IP address of the default gateway
> * Leaving the command prompt open, start the Wireshark application
> * In Wireshark, start a capture of the Ethernet interface
> * Back in the command prompt, ping the Default Gateway IP address
> * * ping ip_address_of_gateway

> * Inspect the results in Wireshark
> * Click on the ICMP Ping Request packet
> * Record: What are the source and destination MAC addresses
> * Click on the ICMP Ping Response packet
> * Record: What are the source and destination MAC addresses
> * Answer Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?

## II. Observe a simple capture - Ping outside LAN  IP addresses
>
> * Repeat the Wireshark capture of a ping - but this time use the IP address  34.174.229.22

> * Inspect the results in Wireshark
> * Click on the ICMP Ping Request packet
> * Record: What are the source and destination MAC addresses
> * Answer Question:  What is the MAC address of  34.174.229.22? 

> * Repeat the Wireshark capture of a ping - but this time use the IP address of your neighbor's workstation (someone on the same network as you)
> * Note: the ping may fail, but capture anyway

> * Inspect the results in Wireshark
> * Click on the ICMP Ping Request packet
> * Record: What are the source and destination MAC addresses
> * Answer Question:  What is the MAC address of your neighbor's PC? If the ping failed. what do you think might be the cause?


## III. Review the packet headers and relate to the OSI reference model
> 
> * Inspect an ICMP Echo (Ping Request Packet) in Wireshark
> * The middle pane should show 4 headings
> * *  Frame n: This provides general info on the packet
> * * Ethernet: This contains the decode of the bits in the Ethernet Header (Layer 2)
> * * Internet Protocol Version 4: Contains the decode of the IP v4 Header (Layer 3)
> * * Internet Control Message Protocol: Contains the decode of the ICMP Header

> * Answer the following questions:
> * Identify the field in the Ethernet header that indicates the next layer's header
> * Identify the field in the IPv4 header that indicates the next layer's header
> * Look at the very first 6 bytes in the packet- what is the purpose/role of those bytes?


