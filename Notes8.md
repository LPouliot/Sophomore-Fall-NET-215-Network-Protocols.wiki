# Week 9 Preview

***

## TCP Intro

> ## `TCP: Transport Control Protocol`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/85f9ae3c-0a4d-4ab0-a936-1a30f81a39a1)

> ## `IP uses "best-effort" delivery`
>
> IP is like a railroad, airplane, bus, etc. 
>
> **Gets the data to a primary destination** 
> * What happens if you miss a plane, train, or bus
> * Do they care what happens to you once you get to your destination
> * * If you are traveling in a group, do they do anything to ensure your group arrives intact 

> ## `IP uses "Best-Effort" delivery`
>
> * Do we know if our packet ever reached its destination?
> * If packets arrived out of order can they be reassembled?
> * What to do with them once they arrive?
> * Congestion?

> ## `The Transmission Control Protocol`
>
> TCP is a layer 4 Protocol that improves upon "Best Effort" when needed
> * If a protocol must provide the following:
> * * Guarantee prompt and reliable communication
> * * Data be delivered in exactly the same order that it was sent
> * * There be no loss or duplication
> * Then Transmission Control Protocol (TCP) can provide a reliable transport service

> ## `End-To-End Service and Virtual Connections`
>
> TCP uses IP to carry messages
>
> IP treats each TCP message as data to be transferred 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/5a8ca50c-87d7-47d9-8d49-8176c37c99ad)

> ## `3 The Service TCP Provides to Applications`
>
> TCP has the following features:
> * Connection Orientation
> * * An application must first request a connection to a destination
> * Point-to-Point Communication
> * * each TCP connection has exactly two endpoints
> * Complete Reliability
> * * TCP guarantees that the data sent across a connection will be delivered completely and in order
> * Full Duplex Communication
> * * Allows data to flow in either direction at the same time

> ## `Understanding the TCP Header`
> 
> **Source and Destination Port**
> * 16-bit numbers (0-65,535)
> * Source Ports helps identify "Application" sending the packet
> * Destination Port helps identify "Application' to receive the packet
> **Sequence and Acknowledgement**
> * 32-bit numbers to keep track of communication
> * Sequence tracking what is **being sent in that direction**
> * Acknowledgment is tracking what **has been received in that direction**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/d75524cc-bd33-4edb-b610-2b230732ca63)

> ## `TCP Flags`
>
> * The TCP Flags are found in specific locations in the TCP header
> * A "1" indicates that the flag is set
> * A "0" means it is not set
> * * URG: Bit 106
> * * ACK: 107
> * * PSH: 108
> * * RST: 109
> * * SYN: 110
> * * FIN: 111

> ## `TCP Features`
>
> TCP has many features, we are going to focus more heavily on a few of the important ones:
> * **Connection-Oriented:** Establishing  connections with the **3-way handshake** and session teardown
> * **Sequencing:** Keeping track of data order **In both directions** of the TCP communication
> * **Reliability: Acknowledging** the receipt of packets- so that missing ones are detected are re-sent
 

## TCP3 way Handshake  

> ## `TCP 3-way handshake`
>
> Reliable Connection Startup:
> * TCP allows two applications to reliably start communication using 3-way handshake
>
> During the 3-way handshake to start a connection:
> * Each side sends a control message that specifies an initial buffer size (for flow control) and  sequence number
>
> TCP's 3-way exchange is necessary and sufficient to ensure unambiguous agreement:
> * Despite packet loss, duplication, delay, and replay events
>
> The handshake ensures that TCP will not open or close a connection until both ends have agreed.

> ## `TCP's Three-Way Handshake SYN`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/2be0ff36-276f-4117-bbbc-b3da0de850e3)

> ## `TCP's Three-Way Handshake: SYN/ACK`
>
> The second packet in the handshake is a SYN/ACK
> * It acknowledges (ACK Flag) the SYN and sessions started from the client to the server
> * It sends its own SYN to start the session from Server to Client (Bi-Directional Communication)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1e9466d4-45ef-4a49-ba2f-cd592ad47462)

> ## `TCP's Three-Way Handshake: ACK`
>
> The third packet in handshake is the ACK (Acknowledgement) from the Client back to the server that the Server-to-Client session is set up
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/96514244-25e9-4023-8b78-73a53c68ac08)

> ## `TCP's Three-Way Handshake: Connection Establishment`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/da86d304-eb18-40a6-8d2b-241ec3432686)

> ## `Connection Termination`
>
> TCP also has a session termination process:
> * Graceful Connection Shutdown
> * * TCP insures that both sides have agreed to shut down the connection
> * * A connection that is left open can be a security risk
>
> * TCP FIN segments to close
> * * FIN flag is used to close connection
> * * A fin and ACK is sent in each direction to guarantee that all data as arrived before the connection is terminated

> ## `TCP's Connection Termination`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fdc7c6fb-6956-42f5-ae42-a8a350263713)


## TCP Adaptive Retransmission
> 
> ## `Let's Review our Missing Segment`
>
> We have yet to address the **"stopwatch"**
> 
> This is the "Retransmission Timer"
> * How long the sender waits for an ACK before re-sending
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/64e4cec5-6c8f-4dad-aac3-6498f898a8c8)

> ## `Flow Control Challenges: Congestion`
>
> Congestion results in delay:
> * If congestion persists:
> * * the device will run out of memory and begin discarding packets
> * Retransmission can be used to recover lost packets:
> * * But retransmission sends more packets into the network
> * If the situation persists, the network can become unusable
> TCP attempts to avoid congestion collapse by monitoring the network and reacting quickly once congestion starts:
> * Sliding Window and Retransmission Optimizations

> ## `Adaptive Retransmission`
>
> TCP designers realized that a fixed timeout would not operate well for the internet
> * Thus, they chose to make TCP's retransmission **adaptive**
> If RTT (Round Trip Time) for 4 packets is:
> * RTT1 = 45 ms
> * RTT2 = 50 ms
> * RTT3 = 47 ms
> * RTT4 = 48 ms
> * Average RTT = 47.5 ms
> But what if those same RRT's were:
> * RTT1 = 45 ms
> * RTT2 = 47 ms
> * RTT3 = 48 ms
> * RRT4 = 50 ms
> * Average RRT is still = 47.5 ms
> **But the Network is slowing down...**

> ## `TCP Estimated RTT`
> 
> AS it sends data packets and receives ACKs
> * TCP generates a sequence of round-trip estimates
> * It uses a statistical function to produce an exponential weighted **moving average f RRT** and an estimate of the variance 
> Using a **weighted** average helps TCP reset the retransmission timer
> * if the delay returns to a lower value after a temporary burst 

> ## `Adaptive Retransmission pt2`
>
> How can TCP monitor Internet delays
> * TCP estimates round-trip delay for each active connection by measuring the time needed to receive a response 
> * TCP records the time at which the message was sent
> When a response arrives
> * TCP subtracts the time the message was sent from the current time to produce a new estimate of the round-trip delay for that connection
> Timers are calculated by the system/upper layer application or by using the TCP Timeskip OPTION
>
> TCP adaptive retransmission works well:
>
> When the delay remains constant
> * TCP adjusts the retransmission timeout to a value that is slightly longer than the mean round-trip delay
> When delays start to vary
> * TCP adjusts the retransmission timeout to a value greater than the mean to accommodate peaks 


## TCP Sequence Numbers 
### (Examples in the Video)
>
> ## `TCP's Sequence Numbers`
> 
> TCP requires **each end** to generate a **random 32-bit sequence number**
>
> That becomes the initial sequence in **that direction**

> ## `Why Random SEQ #'s`
>
> Random SEQ's are used to prevent against **people guessing the sequence number and stealing someone's session**
>
> The probability of selecting a random value that matches the sequence and is used on a previous connection is low 
>
> If an application attempts to establish a new TCP connection after a computer reboots
> * TCP chooses a new random number
> * So **TCP avoids replay problems - sequence numbers on the new connection will be different from the sequence numbers used on the old connection**

> ## `TCP SEQ Numbers`
>
> SYN, SYN/ACK, FIN, and FIN/ACK packets will always increase the sequence number by **ONE**
> 
> Every time a system sends a packet with data - it will increase the **SEQ#** by the number of **BYTES** it sent in the **prior packet**
>
> Imagine the starting sequence number is 500:
> * This is **one direction** of the communication
> * **Sequence numbers increase based on bytes**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/69b24aaa-4628-4b75-b6fb-54f330a4fd87)

> ## `SEQ and ACK Example`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/4e270d95-0778-44b7-a43f-ef2549f72762)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/1ffa92ff-41ac-4885-9765-1857e086aa39)

> ## `Sequence Numbers`
>
> To Recap:
> * A random starting Sequence number is selected for **each direction** of the communication
> * The **Sequence numbers increase from the starting number** by the **total number of bytes in the session so far**
> * Using bytes allows for the packets to be placed in the correct order when received
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e8d88fc4-0aa5-4427-8c80-4520fc5a1913)

> ## `Acknowledgement Numbers`
>
> To Recap:
> * Acknowledgement numbers indicate what has been received so far
> * Simply, the initial SEQ number plus all of the Bytes received 
> * **Acknowledgements don't have to be sent for every packet received**
> * * Like below, could receive 3 packets and then send an Acknowledgement
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/95ef76f2-e89f-42ca-bb1a-b948005186f3)

> ## `SEQ and ACK - Sequencing / Retransmission`
>
> A couple of additional points:
> * Sequence and acknowledge numbers can also indicate dropped or missing packets
> * If a system does not receive a proper ACK number, it can re-send. 

> ## `Sequence Numbers in Wireshark`
> 
> Sequence Numbers can be hard to read by humans
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c2699568-4d52-4c64-9fce-1f0617ec8467)
>
> 32-bit numbers are big in decimal 
> 
> Wireshark includes the option to view Realitve Sequence Numbers
> * Displays initial SEQ number as 0


## TCP Sliding Windows
>
> ## `TCP: Sliding Window Acknowledgement System`
>
> This is the process TCP uses to deal with **Reliability** and **Flow Control**
>
> As Learned:
> * Assigns a **unique consecutive sequence number** based on bytes sent
> * The **receiver** uses the numbers to put data in the correct order
> * Can also be used to discard duplicate packets and identify missing ones

> ## `TCP uses Positive Acknowledgment with Retransmission (PAR) with enhancements`
>
> The following Diagram:
> * Message 4 was lost in transit
> * Using message IDs (SEQ numbers in TCP)
> * Receiver is setting a limit on messages it can receive with each ACK
> * Sender is using a timer 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/77b1daa7-6593-478d-9d7a-2b89d094ea7c)

> ## `TCP: Sliding Windows`
>
> Sequence numbers on their own are not enough
>
> What happened when Device A sends all its packets:
> * What if B cannot handle all of them at once
> * What if B needs time to put the packets back in order
> * What if B needs time to realize a packet is missing and notify A
> * Shoud B acknowledge every packet, or could they acknowledge a bunch at a time
> How could this be addressed 

> ## `TCP Window Size`
>
> The receiver can inform the sender of a "limit" to the number of bytes it can receive 
> 
> This is set in the 16 but "Window" field in the TCP Header
> 
> Also known as the "TCP Reveice Window"
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/cdff331c-72bc-43cc-9b4e-0d6a32c9747d)
>
> This field tells the sender how much data can be sent on the wire before an acknowledgment is received 
> 
> If the receiver is not able to process the data as fast as it arrives,
> * gradually the receiver buffer will fill
> * and it will reduce TCP window size in its ACKs
> * This will alert the sender to reduce the amount of data sent
> * and/or allow the receiver time to clear the buffer
> **AKA: Slidinw Window**

> ## `TCP Sliding Windows`
>
> General Principles:
> * Improve efficiency and reliability by:
> * * Receiver indicating how many bytes they can handle right now (aka: how many pieces of paper can be received)
> * * Sender knows how many bytes it can send
> * * Sender knowing how many bytes it should send between acknowledgments from receiver

> ## `TCP Sliding Windows - Handshake`
>
> During the handshake:
> * Client and Server set their initial Window Size
> * Server often smaller (it sends data)
> * * 5,840 in this example
> * Client is larger (it receives a lot)
> * * 65,535 in this example
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/b2098e29-4a27-4f50-b88c-f166bacb79ac)
>
> As data is transferred:
> * We can see the Client adjust its received Window
> * Setting to 62,215, then 59,965 in ACKs
> * Although the number is slightly reduced, there is still plenty of room in the buffer
> * In many cases, the client can catch up and increase the window value
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/c94031a3-386e-41eb-ade8-7b1ae4fdcf3d)

> ## `TCP Zero Window`
>
> When a client advertises a **zero value for its window size:**
> * This indicates that the TCP receive buffer is full and it cannot receive any more data
> * It may have a stuck processor or be busy with another task
> * When the client resumes processing data, it will send a TCP Window Update Packet
> * This will advertise an increased window size and the flow will resume
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fa1ae2ed-0d6a-4d54-887f-02e52218bfcd)


## TCP Window Scale Factor
>
> ## `TCP Window Size`
>
> On **High-performance/reliable networks,** 65,535 bytes between ACKs may be too low
>
> A TCP Option was introduced to allow an exponential increase in Windows Size: **Window Scale Factor**
>
> Remember those options:
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/f37209ab-2f7b-4b37-a23b-0bfa5a425a26)

> ## `Window Scale Factor`
>
> OPTION Set in TCP Header during SYN headers of Handshake
> * Used for the rest of the session/connection
> * Window Scale = 2^X * 65,535
> * Where X = scale factor _1-14), found in the OPTION header
> If the factor is 14, the Window Size can be just over 1 Gigabyte

> ## `Window Scale Factor Example`
>
> SYN Packet:
> * Options Field
> * Window Scale = 7
> * 2^7 = 128
> So Window Size will be multiplied by 128 in subsequent packets
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/15c7460e-953c-4eb5-92c5-ec131f2f84de)

> ## `Window Scale Factor Example #2`
>
> A later packet in same session
>
> Scale Factor:
> * Multiply by 128 bytes
> * Window size=229
> * 229*128 =
> * 29312 window
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/88938835-aca6-44ec-9e90-6398225b63bf)

## Quiz Notes
### Question Four
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/21cbb4f8-8f71-43da-aff7-f29e4371046e)
>
> The 3-way Handshake is annotated in Yellow:
> * The first part of the handshake is  SYN. This is the initial setup, as each side sends a control message that specifies an initial buffer size and sequence number. 
> * The second part of the handshake is SYN/ACK. It acknowledges(ACK) the SYN and sessions started from the client to the server and then sends its own SYN to start the session from Server to Client, otherwise known as Bi-Directional Communication.
> * The last highlighted packet in the handshake is the Acknowledgment(ACK)from the Client back to the server that the Server-to-Client session is set up. 
>
> The Session Termination Sequence is annotated in Blue:
> * TCP has a special process used when having a session termination called Graceful Connection Shutdown, as TCP makes sure that both sides have agreed to shut down to avoid security risks. 
> * The FIN flag in this process is used to close a connection.
> * Both Fin and ACK flags in the process are sent in each direction to guarantee that all data has arrived before the connection is terminated. 