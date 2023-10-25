# Assignment 9-1: TCP Analysis - Chapter 8 from Practical Packet Analysis

## Chapter 8 from the book:
>
> [Chapter Link](https://library.champlain.edu/search~S0?/XPractical+PAcket+Analysis&SORT=DZ/XPractical+PAcket+Analysis&SORT=DZ&extended=0&SUBKEY=Practical+PAcket+Analysis/1%2C9%2C9%2CB/frameset&FF=XPractical+PAcket+Analysis&SORT=DZ&2%2C2%2C)

## Notes:
>
> `Transmission Control Protocol (TCP):`
> * The ultimate goal of the Transmission Control Protocol (TCP) is to provide end-to-end reliability for the delivery of data.
> * Handles data sequencing and error recovery, and ultimately ensures that data gets where it’s supposed to go.
> * Connection-oriented protocol- since it establishes a formal connection before transmitting data, tracks packet delivery, and usually attempts to formally close communication channels when transmission is complete.
> * Application-layer protocols rely on TCP and IP to deliver packets to their final destination.

> `TCP Packet Structure (Header)`
> * Source Port:   The port used to transmit the packet.
> * Destination Port:   The port to which the packet will be transmitted.
> * Sequence Number:   The number used to identify a TCP segment. This field is used to ensure that parts of a data stream are not missing.
> * Acknowledgment Number:   The sequence number that is to be expected in the next packet from the other device taking part in the communication.
> * Flags:   The URG, ACK, PSH, RST, SYN, and FIN flags for identifying the type of TCP packet being transmitted.
> * Window Size:  The size of the TCP receiver buffer in bytes.
> * Checksum:   Used to ensure the contents of the TCP header and data are intact upon arrival.
> * Urgent Pointer:   If the URG flag is set, this field is examined for additional instructions for where the CPU should begin reading the data within the packet.
> * Options:  Various optional fields that can be specified in a TCP packet.
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f749fd80-925e-43cd-a1c2-1f2db0e92549)

> `TCP Ports`
> * All TCP communication takes place using source and destination ports, which can be found in every TCP header.
> * like the jack on an old telephone switchboard. A switchboard operator would monitor a board of lights and plugs. When a light lit up, he would connect with the caller, ask who she wanted to talk to, and then connect her to the other party by plugging in a cable.  Every call needed to have a source port (the caller) and a destination port (the recipient). TCP ports work in much the same fashion.
> * To transmit data to a particular application on a remote server or device, a TCP packet must know the port the remote service is listening on.
> * The source port in this sequence isn’t incredibly important and can be selected randomly.
> * The remote server will simply determine the port to communicate with from the original packet it’s sent
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/78e97e98-a0b3-4293-a18f-dfda2b8dfe2e)

> `system port group`
> * also known as the standard port or well-known port group
> * 1 through 1023 (ignoring 0 because it’s reserved). Well-known, established services generally use ports that lie within the system port grouping.

> `ephemeral port group`
> * 1024 through 65535 (although some operating systems have different definitions for this)
> * Only one service can communicate on a port at any given time, so modern operating systems select source ports randomly in an effort to make communications unique. 

> `TCP Packet Example 1`
> *  have the HTTP communication of a client browsing to two websites. 
> * As mentioned previously, HTTP uses TCP for communication, making it a great example of standard TCP traffic.
> * In the first packet in this file, the first two values represent the packet’s source port and destination port. This packet is being sent from 172.16.16.128 to 212.58.226.142. The source port is 2826, an ephemeral port. (1)
> * The destination port is a system port, port 80 ➋, the standard port used for web servers using HTTP. (2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9b0e0185-9746-4e10-94cb-e088b9b74904)
> 
> * labels these ports as slc-systemlog (2826) and http (80). Wireshark maintains a list of ports and their most common uses
> * Although system ports are primarily the ones with labeled common uses, many ephemeral ports have commonly used services associated with them.

> `TCP Packet Example 2`
> * Sent back from 212.58.226.142 to 172.16.16.128. As with the IP addresses, the source and destination ports are now also switched (1). 
> * In most cases, TCP-based communication works the same way: a random source port is chosen to communicate to a known destination port. Once this initial packet is sent, the remote device communicates with the source device using the established ports.
> * This sample capture file includes one more communication stream.
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/347bef7c-4afe-4cc3-b99e-4cd1944b4956)

> `The TCP Three-Way Handshake`
> * All TCP-based communication must begin with a handshake between two hosts. This handshake process serves several purposes:
> * * allows the transmitting host to ensure that the recipient host is up and able to communicate.
> * * lets the transmitting host check that the recipient is listening on the port the transmitting host is attempting to communicate on.
> * allows the transmitting host to send its starting sequence number to the recipient so that both hosts can keep the stream of packets in the proper sequence.

> `TCP Three-Way-Handshake Steps:`
> * Step One:
> * * the device that wants to communicate (host A) sends a TCP packet to its target (host B). 
> * * This initial packet contains no data other than the lower-layer protocol headers.
> * * The TCP header in this packet has the SYN flag set and includes the initial sequence number and maximum segment size (MSS) that will be used for the communication process. 
> * Step Two:
> * * Host B responds to this packet by sending a similar packet with the SYN and ACK flags set, along with its initial sequence number. 
> * Step Three:
> * * Finally, host A sends one last packet to host B with only the ACK flag set. Once this process is completed, both devices should have all of the information they need to begin communicating properly.
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/928c2c11-8f10-4ea9-bd87-2bfdb623549a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e64dc865-2717-462e-8e4e-4bb911ba4e74)

> `Three-Way Handshake in Wireshark`
> * Packet One:
> * * The first packet in this capture represents our initial SYN packet (2)
> * * The packet is transmitted from 172.16.16.128 on port 2826 to 212.58.226.142 on port 80.
> * * We can see here that the sequence number transmitted is 3691127924 (1)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/7a7c6deb-0f8d-4ebd-a437-c5a70d05ffc6)
>
> * Packet Two:
> * * The second packet in the handshake is the SYN/ACK response (3) from 212.58.226.142
> * * This packet also contains this host’s initial sequence number (233779340) (1) and an acknowledgment number (3691127925) (2)
> * * The acknowledgment number shown here is 1 more than the sequence number included in the previous packet, because this field is used to specify the next sequence number the host expects to receive.
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/38b9425b-0720-45e3-b16e-1026382e3474)
>
> * Packet Three:
> * * The final packet is the ACK (2) packet sent from 172.16.16.128 
> * * This packet, as expected, contains the sequence number 3691127925 ➊ as defined in the previous packet’s Acknowledgment number field.
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/5242e406-56ee-4536-9e2a-bb8c07a38ff6)
>
> A handshake occurs before every TCP communication sequence. When you are sorting through a busy capture file in search of the beginning of a communication sequence, the sequence SYN-SYN/ACK-ACK is a great marker.

> `TCP Teardown`


## Question 1:


## Question 2:


## Question 3:


## Question 4:

