# Week 3 Videos Preview  

***

# ARP Intro 
## Address Resolution Protocol 

## Need for Address Resolution
> * Layer 2 Addresses
> ** IEEE 802 MAC addresses
> ** used for _**local**_ transmissions between **hardware devices** that **can communicate directly** 
> ex: NIC to NIC 
> 
> * Layer 3 addresses 
> ** Allows for _**indirectly**_ connected devices (on diff. networks) 
> 
> * When you send a request using IP, it is sent one hop at a time, from one physical network to the next
> ** At each hop, an actual transmission occurs at the physical and data link layers using MAC addresses 
> ** The same happens for each hop, until finally, the router nearest the destination sends to the destination using its data link (MAC) address 
>

### Address Resolution





# ARP Caching 

## ARP and Performance/Efficiency 
>
> ### Bandwith Issues:
> * Each time a device sends an ARP message, **it ties up the local network** 
>
> * ARP messages aren't large, but having to send **them for every hop of every IP datagram** would represent an unacceptable **performance hit on the network.** 
> 
> ### Performance: 
> * Sending system has to wait for an answer = slow
>
> * The ARP Request message is broadcasted, which means **every device on the local network must use CPU time.**
>
> * **The solution** to the issue is to employ **caching** 
>
> * Along with **reducing network traffic**, caching also ensures the **resolution of commonly used addresses is fast.**

## ARP Caching and Message Processing
>
> * Sending an ARP request for each datagram is inefficient
> ** Three frames traverse the network for each datagram (an ARP request, ARP response, and the data datagram itself)
>
> * To reduce network traffic
> ** ARP software extracts and saves the information from a response so it can be used for subsequent packets 
> ** The software does not keep the information indefinitely (instead, ARP **maintains a small table of bindings in-memory**.) 
>
> * ARP manages the table as a cache 
> ** The oldest entry is removed whenever the table runs out of space or after an entry has not been updated for a long period of time
> ** ARP starts by searching the case when it needs to bind an address 

## ARP Cache 
>
> * ARP Info
> ** Kept in an ARP cache in memory on most operating systems 
>
> * Windows-based systems 
> ** Command arp -a is used to view the table contents 
> ** Have utility to view IP and hardware addresses 
>
> * ARP Cache timeouts
> ** Modern OS will set a random initial timeout for an ARP cache entry between 15-45 seconds 
> ** If communication with the entry continues in that time, the timeout can extend to a few minutes. 


# ARP Message Format
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d4642aa6-010b-4bd0-97a2-06743240603d)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fff51b5e-c9c8-44e7-a2f0-1a645a5c8a59)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/cda597ea-21b9-48a1-949a-db87951a7796)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ecf8df99-612d-4f26-b026-b0e6afc82f88)
>
### Request Example:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6cfd21fe-3d01-46e1-a801-9a641d77325e)
>
### Response Example:
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/cc82136a-159c-40f3-b5b5-b3e8fc6d89ec)







