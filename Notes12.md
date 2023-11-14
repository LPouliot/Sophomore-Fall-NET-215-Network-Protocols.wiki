# Week 13 + 14 [Preview](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/wiki/Notes11#week-12-preview)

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



