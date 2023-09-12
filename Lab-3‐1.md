# Lab 3-1: ARP Observation Lab
# Please answer the questions. A screen shot or snip is not an answer to the question. It is a picture. 

## Objective: Observe Address Resolution Protocol operations and draw conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate

## Goals:
> * Understand how ARP is used between hosts on a LAN
> * Recognize the basic flow of ARP
> * Identify the role of broadcasts with ARP

## Pre-Lab Setup
> * This lab requires the use of a Kali Linux workstation. If you do not have one set up, refer to [Lab 1-0: Import Kali Linux](https://champlain.instructure.com/courses/2088096/modules/items/100526805) for instructions on how to do so.

### I. Capture and Analyze an ARP Request
> * Open a terminal on your Kali VM
> * Run the command "ip route" and make note of the IP address of the default gateway. Also note the instructor's workstation is 192.168.x.100 where x is 1 in Skiff, 3 in Foster, and 7 in Joyce.
> * Run the following command (This will delete any saved ARP results):
> * * ip neigh flush all (you may need to add 'sudo' to the beginning of the command to get the necessary privileges)
> * Open Wireshark in Kali and start a capture
> * Back in the terminal- ping the Instructor's workstation
> * Stop Capture
> * Analyze Capture for ARP packets:
> * * Answer: Find the ARP broadcast that your computer used to find the Instructor's MAC address. What is the source MAC address? What is the destination MAC address? (Hint: Data Link Layer Header)
> * * Answer: Find the ARP reply from the instructor's workstation back to your computer. What is the source MAC address? What is the destination MAC address? (Hint: Data Link Layer Header)
> * * Answer: What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?
> * Flush the arp cache again with "ip neigh flush all"
> * Repeat the capture and ping- but this time ping Google's Public DNS server - 8.8.8.8
> * * Answer: What do you see in the ARP request and reply? Can you explain what happened? If there is no arp request/reply try again, but start Wireshark before flushing the cache. 