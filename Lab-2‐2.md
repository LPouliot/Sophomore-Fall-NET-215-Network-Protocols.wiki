# Lab 2-2: Packet Headers

## Objective: In this lab, students will observe the headers added by various layers of the OSI Model. Items to include in your lab submission are BOLDED below.

## Instructions:

> 1. Open the following packet capture file in Wireshark: [tcipg.pcapng](https://champlain.instructure.com/courses/2088096/files/280038693/download?wrap=1)[Download tcipg.pcapng](https://champlain.instructure.com/courses/2088096/files/280038693/download?download_frd=1)
> 
> 2. For this lab, we will be looking at the raw bytes of the packets, which will be shown in the bottom-most window of Wireshark.

![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/17a2cca6-1bd7-43d7-8d14-4559b783d5a6)

> 3. Click on the 'Ethernet II' line in the middle Wireshark window. This will highlight the bytes that make up the Ethernet header within the packet. Answer the following questions (1 point each):
> * How many bytes are included in the header?
> * Which bytes represent the destination MAC? Which bytes represent the source MAC?
> 
> 4. Now click on the 'Internet Protocol Version 4' header in the middle window. Answer the following question: 
> * How many bytes are included in this header? (1 point)
>
> 5. Answer the following question: 
> * Why is the packet's Ethernet header the first bytes we see in the packet? (1 point)
> 
> 6. Now, open the following packet capture file in Wireshark: [switch_ping.pcapng](https://champlain.instructure.com/courses/2088096/files/280038763/download?wrap=1)
> 
> 7. Answer the following questions (1 point each):
> * How many bytes are included in the Ethernet header of the ARP response packet (the second one in the capture)? How many are included in the Ethernet footer (i.e. padding)  of this packet?
> * Why is there a footer/padding included in the response packet? (Hint: Check out the 'ARP Request' section at [https://www.practicalnetworking.net/series/arp/traditional-arp/Links to an external site.](https://www.practicalnetworking.net/series/arp/traditional-arp/)!)








> 