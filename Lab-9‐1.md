# Lab 9-1: TCP Handshake and Connection Termination

## Objectives: Observe and decode a TCP 3-way Handshake with attention to the SEQ/ACK #'s

## Lab Steps:

### Part 1 - The TCP Handshake - Setting up the Connection

Create a Simple Capture:
> 
> 1. Open a new Incognito browser tab and type: 95.216.26.30 but don't hit enter yet
> 
> 1. Start a Wireshark Capture
>
> 1. Go back to browser tab and hit enter
> 
> 1. Stop Capture
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/5f92d6a3-9bc4-46c8-9e26-5ae6db6788a2)


Analyze Capture:
> 
> 1. Filter the capture file if needed (ip.addr==95.216.26.30)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/307c1771-2bdb-4c38-8471-dc24f7d94e75)
>
> 1. **SUBMIT: Take a screenshot of the 3 packets for the TCP handshake (1 point)**
> * * **Note that there may be more than one connection started here; make sure to get all three packets from at least one of them in your screenshot.**
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/26c3c318-b523-4ffb-b753-4d20c65ac960)
>
> 1. What is the TCP Port used by the client/browser? (Hint: Source on SYN)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/42f36268-cf39-4740-9332-1d95701f2fef)
> 
> 1. What is the TCP Port used by the web server? (Hint: Destination on SYN)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6cab4733-d4c3-430d-8d46-70dc996c85cd)
> 
> 1. Highlight the SYN packet and right-click the Sequence Number
> * * Select Protocol Preferences
> * * Uncheck "Relative sequence numbers"
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9a8d2bb6-46ec-4c3c-a8b7-32633277b433)
>
> 1. **SUBMIT:** What is the initial Sequence # for communication from the Browser to the Server? (1 Point)
>
> 1. Highlight the SYN/ACK
> * **SUBMIT:** What is the initial Sequence # for communication from the Server to the Browser? (1 Point)
> * **SUBMIT:** What is the Ack# indicating that the packet from Browser to Server was received? (1 Point)>
>
> 1. 8. Highlight the ACK (3rd packet in Handshake)
> * **SUBMIT:** What is the Ack# indicating that the packet from Server to Browser was received? (1 Point)



### Part 2 - FIN Flag and Session Termination

Create a new Simple Capture:
> 
> 1. Open a another new Incognito browser tab and type: 95.216.26.30 but don't hit enter yet
> 
> 1. Start a Wireshark Capture
> 
> 1.Go back to browser tab and hit enter
> 
> 1. After page loads - close the tab - this will terminate the session
> 
> 1. Then Stop Capture


Analyze Capture:
> 
> 1. Filter the capture file if needed (ip.addr==95.216.26.30)
> 
> 1. Take a screenshot of the 3 or 4 packets for the the Session Termination 
> * * A FIN is sent in each direction (browser to server and server to browser)
> * * Each side also acknowledges the FIN with an ACK 
> 
> 1. **SUBMIT Screenshot** (1 Point)
> * * Note that there may be multiple FIN/ACKs here; make sure to include at least at least one FIN/ACK sent from the browser to the server and one from > the server to the browser
> 
> 1. Right-click within the TCP Header in Wireshark - Protocol Preferences - Check "Relative Sequence Number"
> 
> 1. Based on the Sequence and Ack #'s found in the FIN/ACK packets you included in your screenshot:
> 
> 1. **SUBMIT: How many bytes were sent from browser to server? (1 Point)**
> 
> 1. **SUBMIT: How many bytes were sent from server to browser? (1 Point)**