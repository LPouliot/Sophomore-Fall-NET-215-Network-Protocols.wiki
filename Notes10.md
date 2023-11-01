# Week 11 Preview

***

## DNS Intro 

> ## `Network Connections Over IP`
>
> Consider the following scenario: Alice wants to connect to Bob's server using Python
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/854aa0a5-94f1-4d71-b1d4-b7cfe5f9a9ea)
>
> We can ARP for the default router's MAC, but what happens if Alice doesn't know Bob's IP address?
> * Ex: knowing google or amazon's IP?
> * But do know google.com and amazon.com
> People like names - and computers like numbers
> * It would be very difficult to remember all of the IP addresses for servers we visit
> Sometimes the IP isn't always consistent 
> * Load-balancing, virtualization, and other technologies mean that IP's might change often. 

> ## `Domain Name System (DNS)`
>
> The distributed, hierarchical naming structure for internet systems
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/201d2d8f-fd87-4d82-b77b-470a9b3c6650)

> ## `The DNS Protocol`
> 
> DNS Operates over **UDP**
> * Meets the "short and simple" characteristic of UDP apps
> * If a query is lost - the client can just ask again
> DNS primarily uses **UDP port 53** as the server port and an **ephemeral** port on the client
> * TCP port 53 is sometimes users as well
> DNS is a Request/Response Protocol 
> * Uses a DNS ID Number to match the Query and Responses 

> # Domain Name System (DNS)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/545b2ca2-708a-4399-85bc-b0a64d34423b)
>
> Root DNS Servers: The "Top" of the hierarchy 
> * The authoritative name servers that serve the DNS root size
> Configured as **13 named authorities**
> * But in Physical form, they are a network of hundreds of servers 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ca60e647-6e7c-49a0-be61-56daba46612d)
>
> Top-Level Domain (TLD) Servers
> * Responsible for domains like .com, .net, .org, .gov, and so on.
> Authortaitve Name Servers 
> * The servers that actually provide the answer for a query about a specific name in a zone/domain
> * EX: IP addresses for google.com hosts can be answered by the authoritative name servers for the google.com domain


## DNS Headers
>
> ## `DNS Header`
>
> **Identifier(ID Number):** Associates DNS Queries with Responces 
>
> **Q/R:** Is it a Query or Response 
>
> **AA:** Are answers from the "Authortitiave Server" for that domain 
>
> **RD:** The Client would prefer Recursion
>
> **RA:** the Server supports Recursion
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1eba5a72-6956-4d82-9994-f0846b88108d)

> ## `Simple Query`
>
> Using UDP Port 53
>
> Stand Query 
> * Recursion Desired 
>
> Asking 1 Question
> * What is the A Record of wireshark.org?
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/a4ba131b-c122-4edb-8f99-7f685b522612)

> ## `Simple Response`
>
> 1) DNS ID # (Transaction ID)
> * Matches Query
> 2) Query Response 
> * Recursion was desired
> * Recursion is available 
> * **Not the Authoritative Server**
> * (Got answer from another server)
> An Answer to the Question follows 
> * Question included 
> Answer
> * It was an A record
> * So, IP provided
> * **What is the TTL**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1beaa536-da9e-4e0f-8496-d641dcbd1858)

> ## `DNS Caching`
> 
> Just like with ARP, it would be inefficient to make systems and name servers continually ask the same questions over and over
> * How often do you think the Champlain DNS servers are asked to resolve Google.com
> DNS records include a TTL value
> * Time-To-Live
> * In Seconds 

> ## `DNS TTL`
>
> Time to Live. or TTL, is the **"expiration date"** that is put on a DNS record
> 
> The TTL tells the recursive server or local resolver how long it should be kept said record in its cache 
> * the longer the TTL, the longer the resolver holds that info in its cache
> * The shorter the TTL, the shorter amount of time the resolver holds that info in its cache 
> System and Network Admins have to strategically plan TTL's 
> * Balance query volume to server (Longer TTL) **and**
> * Quicker propagation if Record changes (ex: new IP Address) (Shorter TTL)


