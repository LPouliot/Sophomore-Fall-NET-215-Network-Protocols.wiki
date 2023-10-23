# Week 9 Preview

***

## TCP Intro

> ## `TCP: Transport Control Protocol`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/85f9ae3c-0a4d-4ab0-a936-1a30f81a39a1)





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










