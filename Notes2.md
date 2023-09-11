# Week 3 Videos Preview  

## ARP Caching 

## ARP and Performance/Efficiency 
>
> ### Bandwith Issues:
> * Each time a device sends an ARP message, **it ties up the local network** 
>
> * Arp messages aren't large, but having to send **them for every hop of every IP datagram** would represent an unacceptable **performance hit on the network.** 
> 
> ### Performance: 
> * Sending system has to wait for an answer = slow
>
> * The ARP Request message is broadcasted, which means **every device on the local network must use CPU time.**
>
> * **The solution** to the issue is to employ **caching** 
>
> * Along with **reducing network traffic**, caching also ensures the **resolution of commonly used addresses is fast.**


