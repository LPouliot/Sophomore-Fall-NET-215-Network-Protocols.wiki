# Lab 7-1: NAT Observations in Packet Tracer

## Objectives: Using a simplified model of the Skiff and Foster 202 Labs, configure simple NAT (PAT) to access an Internet Web Server

## Goals:
>
> * Observe Layer 3 Header changes as a packet crosses a NAT router
> * Configure Cisco router for IP masquerading using PAT

## LAB Steps

1) Open Lab 7-1 Starter file: [NET-215-NAT-Packet-Tracer-Starter-with nat interfaces.pkt](https://champlain.instructure.com/courses/2088096/files/280038941/download?wrap=1)[Download NET-215-NAT-Packet-Tracer-Starter-with nat interfaces.pkt](https://champlain.instructure.com/courses/2088096/files/280038941/download?download_frd=1)

2) Examine the network configuration. Skiff 100 and Foster 202 networks are on private networks (192.168.1.0/24 and 192.168.3.0/24 respectively)

>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/391277c8-f5f7-4c7b-9bdc-25adf1abca38)
>

3) We want to configure NAT on the Cyber.Local Router so that all Skiff and Foster pc's can "share" the public Champlain address 216.93.144.10 on the Internet

4) To do that, you need to finish configuring the cyber.local router
> * Click on cyber.local router and go to CLI Tab
> * Use proper commands to get to the Router#(config) prompt
> * * You made need to type "enable" and then "config t"
> * * or "exit" if at the Router(config-if)# prompt
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/582e23fd-a090-41fb-a3a8-f155ebe95f2c)


5) First step is to create an Address Pool called "champ" for the Public IP addresses that 192.168 clients can use. We only have 1 IP in the pool (216.93.144.10) as we are setting up PAT. So you type that IP twice- as the start and end of the pool
> * `Router(config)#ip nat pool champ 216.93.144.10 216.93.144.10 netmask 255.255.255.0`

6) Next, create an access-list  called "1" that defines which internal IP's can use the Public IP pool champ. We are allowing both Skiff and Foster so can simplify and use 192.168.0.0/16 to cover both. _**Note: This command uses Wildcard Subnet Mask - 0.0.255.255**_
> * `Router(config)#access-list 1 permit 192.168.0.0 0.0.255.255`

7)  Assign the pool and access rule to interfaces with a nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "champ" when going from the "inside" interfaces (Skiff and Foster)  to "outside" interfaces (Internet). **Overload** states that the IP can be used by many (up to 64,000) clients.
> * `Router(config)#ip nat inside source list 1 pool champ overload`

All of the commands written down on the prompt:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3323af48-78a6-4967-8d11-eba82928c45e)

**If PAT is working, you should be able to ping the Burlington Telecom server from multiple PC's!**



## Submissions

> ## `I. Capture ICMP`
>
> * Put Packet Tracer in Simulation Mode (Stopwatch in Lower Right)
> * Under Event List Filters - Click Show All/None - to uncheck all protocols
> * Then click Edit Filters and Select ICMP (ICMP should be the only one selected)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/abc74d1c-2e94-4b1d-bdef-da501f210b7e)
>
> * Ping the Burlington Telecom Server IP Address (104.27.144.81) from the Skiff 3 Workstation
> * Hit capture/forward a few time as the ICMP packet traverses the network.
> * In the Simulation Panel - find the packet that says 
> * * Last Device: -
> * * At Device: Skiff 3
> * * Click the colored Info block
> * * This is the packet as it leaves the PC - make note of the SRC IP (and layer 2 MAC addresses)
> * * _**Take Screenshot of OSI Model Layers**_
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6b7f9e10-2984-4efb-9ee6-be65d90c7ca7)
>
> * Next, find the packet that says 
> * * Last Device: Skiff 100 Switch
> * * At Device: Cyber.Local Router
> * * Click the colored Info block
> * * This is the packet as crosses the router- make note of the SRC IP (and layer 2 MAC addresses) _**changes**_ between inbound and outbound - _**this is NAT at Work!**_
> * * _**Take Screenshot of OSI Model Layers showing In and Out Layers**_
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/b342adc2-6750-4109-9b91-502691917121)
>
> * Finally, Capture/Forward until the ping response goes all the way back to Skiff 3. Find the packet that says
> * * Last Device: Burlington Telecom
> * * At Device: Cyber.Local Router
> * * Click the colored Info block
> * * This is the packet as it returns to Cyber.Local - make note of the _**DST**_ IP header as it crosses ti router. _**This is NAT response translation Work!**_
> * * _**Take Screenshot of OSI Model Layers showing In and Out Layers**_
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6c9f06da-1440-4e88-af96-c6787a999ba2)


> ## `II. Show NAT Translation Table`
>
> * Return Packet Tracer to Realtime Mode (Clock in Lower Right)
> * Click on a PC and go to Desktop Tab
> * Open the Web Browser and inter 104.27.144.81 to see the BT Test Webpage
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1c45e58b-c8f7-4514-88e3-54bca0c736ad)
>
> * Repeat steps 1-3 on at least 4 PC's
> * Then, to view the NAT Table that the router is using to track sessions:
> * * Go to Cyber.Local router and  get the Router# prompt (type exit if at Router(confg)#)
> * * Then type the following command: `Router#sh ip nat translations` 
> * * This shows the NAT Table and how TCP ports are used to track connections for the different Skiff and Foster Clients all using the same 216.93.144.10 address!
> * * Table headings should look like the example below - but using the IP addresses from our network
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/59630aaa-02f2-46e8-9116-df76309de197)
>
> * **Take Screenshot of sh ip nat translations output**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/34a659ae-13ff-4442-ad58-27a415555cfc)
