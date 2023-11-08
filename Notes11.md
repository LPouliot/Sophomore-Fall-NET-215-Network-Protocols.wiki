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

> ## Identifying and locating Resources 
>
> URls
> * Each web server resource has a unique name, so clients can point out what resources they are interested in
> * The server resource name is called a **uniform resource identifier**, or URl.
> * URls are like the postal addresses of the internet, uniquely identifying and locating information resources around the world.

> ## URLs
>
> URLs
> * **Uniform Resource Locator** (URL) is the most common form of URl.
> * * EX: HTTP://www.joes-hardware.com/specials/saw-blade.gif
> * URLs describe the **specific location** of a resource on a **particular server**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/849ae800-ad6e-48e6-89eb-934b941f6417)

> ## URLs
>
> Most URLs follow a standardized format of three main parts:
> * The first part of the URL is called the _Scheme_, and it describes the protocol used to access the resource. This is usually the HTTP protocol (HTTP://)
> * The second part gives the server's Internet Address (EX: www.gones-hardware.com).
> * The rest names a resource on the web sever (EX: /specials/saw-blade.gif).
>
> Today, almost every URl is a URL
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e2120f5e-fda2-4c4c-9b2d-9617638841a9)

> ## Absolute and Relative Paths
>
> **Absolute paths** _always_ include the domain name of the website, including **"HTTP://www**
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6468382d-ae79-4ff3-9fb1-1f8784ded94f)
>
> **Relative paths** only point to a file or a file path
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/22cea077-3da8-4894-afd2-2857e3e5327c)

> ## Rekative Paths
>
> When a user clicks a relative path, the browser takes them to that location on the current site.
> 
> for that reason, **you can only use relative paths when linking to pages or files within your site**, and you must use absolute paths if you're linking to a location on another website.
> * <a href="linkhere.html">Click Me</a>
>
> This link points to a filename, with no path provided. This means that **linkhere.html** is located in the same folder as the page where this link appears

> ## Understanding "Web Roots"
>
> Paths in URLs are not the same as full file system paths on the server
> * They start at the "web root" directory 
>
> Web Root Directory:
> * The folder which web server software uses to publish web resources
> * EX: in Apache on Linux it is often /var/www/html
> * In IIS for Windows, it is often c:\InetPub

> ## URL and Web Root Example
>
> Imagine the URL: http://text.com/cncs/cyber.html
> * cncs is a folder
> * cyber.html is the file (resource)
>
> So where would you find cyber.html on the local filesystem
> * On an Apache server, cyber.html could be found in **/var/www/html**/cncs/cyber.html
> * On an IIS server, cyber.html could be found in **c:\InetPub**\cncs\cyber.htm
>
> So if Apache is used, could **http://test.com/var/www/html/cncd/cyber.html** locate the same cyber.html file?
>
> NO, because URL path starts from the Web Root
>
> So, the **filesystem** path in that URL would be:
> * **/var/www/html**/var/www/html/cncs/cyber.html

> ## URL and Web Root Example
> 
> Imagine the URL: http://text.com/cncs/cyber.html
> * cncs is a folder
> * cyber.html is the file (resource)
>
> So where would you find the cyber.html on the local filesystem?
> * On an Apache server, cyber.html could be found in **/var/www/html**/cncs/cyber.html
> * On an IIS server, cyber.html could be found in **c:\InetPub**\cncs\cyber.htm






