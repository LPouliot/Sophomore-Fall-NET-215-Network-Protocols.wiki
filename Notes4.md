# Week 5 Preview   

***

## `IP Address Intro`  
> ## Network Addressing
> REMEMBER - Most modern networks have two types of addresses 
>
>*MAC Address:**
> * Layer 2
> * "Burned" into the NIC (Network Interface Card)
> * Used by the NIC to "pick-up" packets addressed to it 
>
>*IP Addresses:**
> * Layer 3
> * Assigned by Network Admin
> * It is the "Street address and Zipcode" that uniquely identifies a host on the network 


## IP Address
>
> Operate at layer 3 (Network Layer)
> 32-bit number - just a string of 32 1's and 0's
> Typically displayed as a four 8-bit numbers with dots in between 
> * called dotted decimal notation
> * Each 8-bit number is called an octet 
> Computer sees: 10000001101010100001001011011100
> We interpret it as a dotted decimal: 129.170.18.220


## IP Place Values
>
> Learning the first 8 place values in Binary can help
> The highest value in an octet is 255
> Looking at the place values, all 1's in the 8 bits is 
> * 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
> 35 in Binary: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fb6e4e69-904a-4ba3-88d2-8a0ad073d279)


## Network Addressing: IP Address 
>
> IP Address includes both the Network ID (Zip Code) and Host ID (Street Address)
> **Net ID** is **always at the beginning** of the address
> Tricky Bit:
> IP address is always 32 bit but,
> Net IP can be different lengths - anywhere from 8 to 30 bits
> **Host ID is whatever is left over**
> **Subnet Mask** - defines how many bits are in the NET ID


## Subnet Mask
>
> The subnet mask uses 1 and 0 bits to indicate that the corresponding bit of the IP address if part of either:
> * **The Network ID** (but set to 1), or **the Host ID** (bit set to 0)
> * Since their network ID always comes first, the subject mask will always be a series of 1's followed by a series of 0's 
> Basically, a Subnet Mask indicates how many bits are used for the Network and how many for the Host 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/76d5a270-4c26-44a9-a118-26a11eb18233)
>
> We can display a subnet mask in two ways:
> * Dotted Decimal Notation: Break it up and display it like an IP address 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/39ce54a0-5ddc-483b-9b1d-8513a92c22ac)
>
> CIDR Notation/Prefix Mask/"Slash" Notation: Show the number of 1's 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6fb573ca-a392-4f83-b6c6-93e58d07a8dc)


## Network Addressing: IP Address(3)
>
> Example:
> Binary IP Address:
> * 10000001101010100001001011011100
> Translated to dotted decimal:
> * 129.170.18.220
> Subnet Mask is /24
> * Means first 24 bits are Network ID
> So,
> * Network ID is 129.170.18 (The first 24 bits of the IP)
> * Host ID is 220 (The last 8 bits)


## Subnet Mask
>
> Converting CIDR Notation to Dotted Decimal:
> Determine in which octet the transition from 1's to 0's occurs.
> * All octets _before_ this will be set to 255 (all 1's).
> * All octets _after_ this will be set to 0 (all 0's).
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f29448b3-27e4-4f07-8654-7c86f665dd46)
>
> Converting Dotted Decimal to CIDR Notation:
> Count the number of 1's in each octet
> * Octet is the group of 8 digits in the total 32 digits. So  11111111.1111111.11111111.11111111 is Octet 1. Octet 2. Octet 3. Octet 4
> * Ex. 255.255.192.0 --> **8** 1's in octets 1 and 2, **2** in octet 3, **0** in octet 4
> Add the 1 counts together and add a slash!
> * **8 + 8 + 2 + 0 = 18 --> /18**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ffd95e27-82e4-4bfc-8cd1-75066461228a)









