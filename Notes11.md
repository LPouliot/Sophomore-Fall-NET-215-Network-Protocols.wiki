# Week 12 Preview

***

## Intro to HTTP

> ## Foundation of the Web
>
> 3 Foundations of the Web:
> * 1) Consistent Formatting of Resources/Documents
> * * HyperText Markup Language (HTML)
> * 2) Addressing scheme to **Uniquely** locate any resource on the web
> * * Uniform Resource Locator(URLs)
> * 3) Protocol for Exchanging Resources/Documents between systems
> * * HyperText Transfer Protocol (HTTP)

> ## HTTP Overview
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/b4836f89-03b8-4da4-a075-36d0d1f9be1d)

> ## HTTP and TCP
>
> HTTP relies on **TCP/IP** for network communications
>
> TCP Provides reliable, connection-oriented transmissions
>
> TCP provides sequencing and error-checking - which is needed for HTTP to work on a complex and dynamic network like the Internet

> ## Simple HTTP Connection
>
> In TCP, you need **The Ip address of the server** computer and the **TCP port number associated** with the specific software program running on the server 
>
> 1) http://207.200.83.29.80/index.html
> * The first URL has the machine's IP address "207.200.83.29", and port number, "80"
>
> 2) http://www.netscape.com:80/index.html
> * The second URL doesn't have a numeric IP address;
> * Hostnames can be converted into IP addresses through Domain Name Service (DNS)
> 
> 3) http://www.netscape.com/index.html
> * The final URL has no port number. When the port number is missing from an HTTP URL, the client assumes the default of 80

> ## Web Resources 
> 
> A web resource is the source of web content. 
>
> **Static** file on the web server's filesystem. These files can contain anything:
> * Text Files
> * HTML Files
> * Microsoft Word Files
> * Adobe Acrobat files, JPEG image files, AVI movie files, or any format you can think of.
>
> **Dynamic** content resources can generate content based on the request you make. For example:
> * Based on your identity
> * Or on the time of day
> * Or a live image from a camera
> * Or let you trade stocks, search real estate databases, or buy gifts from online stores 

## URLs

> 


