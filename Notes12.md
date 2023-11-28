# Week 13 + 14 [Preview](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/wiki/Notes11#week-12-preview)

***
## Week 13 
***

## HTTP Messages

> ## `HTTP Messages`
>
> **All HTTP messages fall into two types: _Request messages and Response messages_**
>
> `Request messages` request an action from a web server.
>
> `Response messages` carry results of a request back to a client
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/74a03c32-094d-415b-af64-0b51ae9590d8)
>
> Both request and response messages have the same basic message structure:
> * `Start Lines:` The beginning of every HTTP message
> * * For _Requests:_ Tells the server what to do
> * * For _Responses:_ Tells the client what happened
> 
> * `Headers:`Important metadata about the message
> * * Sent in the form "name : value"
>
> * `Content:` The content being returned to the client


> ## `Some Important`Request Headers:`
>
> `Host:` The domain name the browser is looking for.
> * Servers may host multiple sites under the same IP, so they need to know which one you're looking for
>
> `User-Agent:` Information about the requestor
> * Browser data, OS data, system language 
> * Used by server to tailor their response based on the client
>
> `Referer:` What page are you coming from
>
> `If-Modified-Since:` If the page has not changed since this date, we can use the cached version on the client

> ## `Example HTTP Request Message`
>
> The 'Host' Header is required for HTTP 1.1.
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/53ce722a-00ac-4262-87c0-beee1f63ceb3)

> ## `Some important Response headers`
>
> `Cache-Control:` If (and how long) to cache page on client.
>
> `Content-Type:` The type of content being returned
> * Used by clients to decide what problem to use to display the data
> 
> `Last-Modified:` When the page was last modified 
> * If before the data from If-Modified-Since, use cached page instead

> ## `Example HTTP Response Message`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/df1359d0-0ff1-4f96-b5ac-2ac4a170253e)



## HTTP Status Codes

> ## `HTTP Start Lines`
>
> For requests, this is the _Method_ we will use to send data to the server
> * Mostly applies when we're sending form data to a site. If we're not sending form data, we use GET
> * `GET:` Sends data within the message URL
> * `POST:` Sends data within the body of the message 
>
> POST Messages are _Slightly_ more secure:
> * GET can be cached, POST messages are not
> * GET remains on the browser history, POST does not
> GET has length restrictions, POST does not
>
> HTTP Start Lines:
> * For responses, this is the _Status Code_ indicating the result of our request
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9c31b93f-1e59-451f-9f34-a89e8eae1519)

> ## `Important Response Status Codes`
>
> 200: Request Successful
>
> 301: Site has moved (often for switch to HTTPS)
>
> 304: Page not modified since last request
>
> 400: Malformed request from client
>
> 401: Client not authorized to view page
>
> 403: Client forbidden from viewing page
>
> 404: Page not found on server
>
> 500: Internal error on server 
>
> [Status code 418](https://datatracker.ietf.org/doc/html/rfc2324)

***
## Week 14
***

## HTTP GET vs POST

> ## `What we've seen so far`
>
> Remember the basic layers of HTTP Messages:
> * `1- Start Line:`
> * * _Request:_ Method such as GET, HEAD...
> * * _Response:_ Status Code 
>
> * `2- Headers`
>
> * `3- Body:`
> * * Typically Response Only
> * * POST is a Request that uses the body
>
> Based on our captures, what do we know about HTTP Message Privacy
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/2ba04588-1348-4f8d-a654-69cfce56ec00)

> ## `HTTP Message Privacy`
>
> As we have seen in captures, anyone who is able to access an HTTP packet can read the contents
>
> That means all headers (Response and Request)
>
> All HTLP returned from the site (Responses)
>
> And any data sent from the client to the server when completing forms

> ## `A bit about Forms`
> 
> A webform, web from, or HTML form on a web page allows a user to enter data that is:
> * Processed by a script in the browser (client-side)
> * Or sent to a server for processing (server-side)
>
> Forms are enclosed in HTML <form> tag.
> * This tag specifies the communication endpoint the data entered into the form should be submitted to
> * And the method of submitting the data, GET or POST

> ## `Sample Form`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/fe81750a-8f99-48c6-bef2-59bb6a6f1e6a)

> ## `GETs and POSTs`
>
> `GET:` sends form data to the server in the URL
> * Passes them as key/value pairs following in the "Query String" (After the ?)
> * `EX:` GET /test/demo_form.asp**?first_name=adam&last_name=goldstien** HTTP/1.1
> * Host:demo-side.com 
>
> `POST:` sends the data in the **body** of the request
> * `EX:` POST /test/demo_form.asp HTTP /1.1
> * Host: demo-side.com
> * **first_name=adam&last_name=goldstien**
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/8e918c80-a297-4a52-b82b-6c76d519bd8f)
>
> **What is the impact of using the different methods?**
>
> GET:
> * GET requests can be cached
> * GET requests **remain in the browser history**
> * GET requests can be bookmarked
> * GET requests **should never be used when dealing with sensitive data**
> * GET requests have length restrictions
>
> POST:
> * POST requests are never cached
> * POST requests do not remain in the browser history
> * POST requests cannot be bookmarked
> * POST requests have no restrictions on data length

> ## `Useful Comparison Table`
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/45fa5706-d898-45ed-a9f2-1ee6d1f4fdc2)

***
## Review Quiz
***

![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/060981f3-68ad-45c4-b422-3401a037bfce)
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/6f203fbc-6ca4-4c0a-8ed8-765839ba2e8c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/40fda93c-daca-4a1a-930a-eb76098620a1)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/87c5b6c2-6b44-4586-89c7-9eb3e598b94d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3d28fd23-6fe7-418d-be3f-d4bfcf01ddf2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e5b47b3d-c172-4fdc-9b6f-4099e4701510)
















