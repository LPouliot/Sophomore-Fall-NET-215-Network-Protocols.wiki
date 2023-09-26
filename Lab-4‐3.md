# Lab 4-3

## Packet Tracer - 2 Router Lab

## Objective: Identify the need for routing protocols and their role in internetworks with multiple routers.

## Goals:
> * Observe the need and purpose of routing protocols
> * Extend the switched network from the previous lab (402) to include a second router
Configure RIP to support route propagation for non-directly connected networks


## Initial Steps
>
> * Open your Packet Tracer File from Lab 4-2 
> * Add another network/LAN
> * * To the right of the 20.20.20.0/24 network, add
> * * * A Cisco 2950-24 switch
> * * * 2 new PC's (PC5 and PC6)
> * This LAN will have the network address:  30.30.30.0/24  (netmask 255.255.255.0)
> * * Configure the workstations with IP addresses 30.30.30.105 and .106  with a gateway of 30.30.30.1
> * * Connect PC's 5 & 6 to the new 2950-24 Switch, using a straight-through cable.  Pick your own FasterEthernet interfaces on the 2950-24
> * * Should look like the image below
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/2e8ffd22-1e2e-4764-87d9-2b126d82ba97)
>
> * Add another 1841 Router for that LAN
> * * Configure Fa0/0 with the IP 30.30.30.1 and mask 255.255.255.0
> * * This will be the default gateway for the new LAN
> * * Connect the switch to the router's interface Fa0/0 so it looks like the image below
> * Verify that PC5 and PC6 can ping one another - and their gateway

## Preparing to connect the 2 Routers - Save Configuration
>
> * The routes will be on their own network connected via serial lines (not Ethernet, note:  this is an example of Network Interface layer that is not Ethernet). 
> * To connect the two routers, you need to add a serial port to each, but there is a step to do first.
> * The current configuration must be saved on both routers. 
> * Under CLI, type exit until you get to the router# prompt.
> * Type  copy run start
> * * Select defaults for Destination filename (hit enter)
> * * This saves the running configuration (recent changes) to the startup configuration- so the changes will persist after a reboot
> * **Make sure to copy run start on both routers**

## Add Serial Ports to Routers
>
> * Select the Physical Tab on Router 0
> * Click the Power Button to Off (see diagram below)
> * Drag a WIC-1T interface card into the left slot (Slot 1)
> * Turn the power back On
> * Repeat Steps 1-4 on Router 1
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d623a0ea-29fe-4231-9101-8cab3fdda3a6)


## Connecting the Routers
>
> * Click on Router0 - Config Tab.
> * * There is now a Serial 0/1/0 interface
> * * Configure that interface to:
> * * * IP: 1.1.1.1 with mask 255.255.255.252 
> * * * That mask (aka /30) limits the number of devices on that network to 2
> * * Remember to enable to interface
> * Repeat the previous step on Router 1 with:
> * * IP address: 1.1.1.2 mask 255.255.255.252
> * To connect the 2 routers, use the cable that looks like a red lightning bolt between the Serial 0/1/0 interfaces
> * Your network should now look like:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4815380a-b4cc-4d9b-90ef-41b6476e2ce9)


## Testing Communication
>
> * PC0 to PC4 should be able to ping one another
> * PC5 and PC6 should be able to ping one another
> * PC0-4 should not be able to ping PC5-6
> * Go to Router0 CLI
> * * From the Router# type show ip route
> * * **SUBMIT (1 Point): Record the networks showing up in Router 0's routing table (either via text or screenshot)**
> * Go to Router1 CLI
> * * From the **Router#** type **show ip route**
> * * **SUBMIT (1 Point): Record the networks showing up in Router 1's routing table (either via text or screenshot)**
> * You should see that Router 0 does not know about the 30.30.30.0/24 network
> * And, Router 1 does not know about the 10.10.10.0/24 or 20.20.20.0/24 networks


## Need for Routing Protocols
>
> * In order for all PCs to be able to communicate, the 2 routers need to be able to communicate their routing information to each other.  They can then build their routing tables so packets can be directed to the proper interface.
> * We will use the Routing Information Protocol (RIP)
> * * With RIP, the routers will broadcast their routing tables so that neighboring > * routers can learn about other networks
> * Click on Router 0:
> * * In Config, select RIP (Router Information Protocol)
> * * You need to add the network(s), so it can advertise them to other routers.
> * * Add the networks: 1.1.1.0, 10.10.10.0 and 20.20.20.0
> * * **Note:  For the networks , the router will assume a netmask of 255.0.0.0 and use 1.0.0.0, 10.0.0.0, 20.0.0.0, 30.0.0.0 as the network addresses.** 
> * This is because RIPv1 was a classful protocol and assumes any address starting with and a first octet < 127 is a Class A address.  This is ok for this lab and will still work.
> * Click on Router 1:
> * * Configure RIP and add the networks 30.30.30.0 and 1.1.1.0.
> * * Again, it will likely to convert those to 30.0.0.0 and 1.0.0.0 which is ok.
> * Save the configuration (copy run start) on both routers
> * Hit "Fast Forward Time" a few times to allow the RIP broadcasts to go between the two routers
> * All PC's should now be able to ping one another


## Validate Routing Tables and RIP
> * **SUBMIT (1 Point) Screenshot of routing table (show ip route) on Router 0 showing all of the networks listed**
> * **SUBMIT (1 Point) Screenshot of routing table on Router 1 showing all of the networks listed**
> * **SUBMIT (1 Point) Successful ping between PC0 and PC6**
> * Switch to Simulation Mode (stopwatch icon in lower right)
> * Click "Edit Filters" and **uncheck** the following
> * * IPV4-ARP
> * * MISC-STP
> * * MISC-CDP
> * * MISC-DTP
> * Start Auto Capture/Play and collect data for a few minutes
> * RIPv1 Packets should populate the Simulation Panel
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d3b83317-8049-4a56-839b-037aa9e4b1c1)
>
> * Find a Router0 to Router1 packet
> * Click on the colored block for that packet
> * Scroll through the Inbound PDU Details
> * **Submit (1 Point) Screenshot of the Inbound PDU Details**
> * **Submit (1 Point): Answer the following question: What is the Destination IP address (IP Header) of that packet?  What does that IP indicate?**
> * **Submit (1 Point): Answer the following question: What network information is included in the "Rip Route Packet" section? Why is that information included?**
