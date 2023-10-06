# Lab 6-2 Simple Subnetting with Packet Tracer

## Objectives: Demonstrate simple subnetting by dividing a network into 2 subnets

## Goals:
>
> * Successfully divide a /24 subnet into two /25 subnets
> * Correctly configure IP addresses, subnet masks, and default gateway to support a subnetted network on router interfaces and host nodes

## Pre-Lab:
>
> Open your Packet Tracer File from LAB 4-3: Packet Tracer with Two Routers (alternatively, you can use [this file](https://champlain.instructure.com/courses/2088096/files/280038873/download?wrap=1)[ Download this file](https://champlain.instructure.com/courses/2088096/files/280038873/download?download_frd=1)).

## Lab Steps:
>
> In this lab, you will subnet the 30.30.30.0/24 network into two subnets: 
> * Subnet 1: 30.30.30.0/25
> * Subnet 2: 30.30.30.128/25
>
>The end result should look like below, and all PC's should be able to ping one another:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/8b91a9c2-c1b0-44b0-b91f-488d0721cb5c)


## To complete that objective, you will need to do the following:
>
> * Add a new switch (Switch 3) and two PCs (PC7 and PC8)
> * You will need to update the subnet mask on PC5 and PC6
> * You will need to update the subnet mask of Fa0/0 on Router 1
> * You will need to configure the Fa0/1 interface on Router 1 to be the default gateway for the new subnet
> * You will need to connect Switch 3 to the Fa0/1 interface on Router 1
> * You will need to configure the IP Address, Subnet Mask, and Gateway on PC7 and PC8
> **Once configured, PC7 and PC8 should be able to ping all other PC's**

## Submission:
>
> * Open the CLI on Router 1:
>  * *  From the Router# prompt, type "show ip route"
>  * *  The route table should show that 30.0.0.0/25 is subnetted
>  * * **Submit screenshot of correct command output (2 Points**)
> * Go to PC8-Desktop-IP Configuration
>  * * **Submit Screenshot of correct configuration (2 Points)**
> * Ping PC1 from PC8
>  * *  **Submit Screenshot of successful ping (1 Point)**

## When working with 30.30.30.0/25 network for the two sections:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/df600001-5981-4be5-a15f-0313fb9c2532)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4689fbac-b17c-423e-8061-42381dbd11b4)

