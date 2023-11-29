# Week 

***

## Crypto Intro 

> ## `Cryptology Terms`
>
> Cryptography: "Lock and key" that protects data through "disguise"
> * `Cipher:` Method to disguise text
> * `Plaintext:` the original text
> * `Ciphertext:` the disguised text
> * `Encrypt:` the process of disguising 
> * `Decrypt:` Remove Disguise 

> ## `Cryptology Terms`
>
> * `Algorithm:` Step-by-step procedure for calculations
> * * Think Flow Chart of calculations
> * `Key:` a piece of information that determines the functional output of a cryptographic algorithm of cipher
> * `Hash Function:` an algorithm that takes an arbitrary block of data and returns a fixed-size bit string
> * * `Message Digest:` Result of a hash function

> ## `Cryptography and Computing`
>
> What do we want to preserve:
> * `Confidentiality:` Using cryptography to keep data private
> * `Integrity:` Crypto to ensure that data has not been altered
> * `Authentication:` Verify that user is who they claim 
> * `Non-repudiation`: ensure that user performed activity (proof that they cannot deny) 

> ## `Confidentiality and Crypto`
>
> Use encryption to prevent unauthorized disclosure of data 
> 
> Two common applications
> * Encryption of data in transit
> * Encryption of data at rest
>
> Two basic methods 
> * `Symmetric Encryption:` Secret Key
> * `Asymmetric Encryption:` Public Key
>
> Some Processes combine both types

> ## `Encryption Schemes`
>
> `Symmetric Encryption`
> * A secret key ( a number, word, or random string ) is applied to a message to change the content in a particular way
> * The same key is used to encrypt and decrypt messages
>
> `Pros:` Fast, simple, effective 
>
> `Cons:` Privately exchanging the key is a challenge 
> * May require out-of-band channel
> 
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/0dfc6b60-9cef-45de-b8c1-6e93fc5e5c28)

> ## `Encryption Schemes`
>
> `Asymmetric Encryption`
> * Uses "key pairs"
> * * Public key - A key made available to anyone
> * * Private key - Only the key owner knows
> * Any message encrypted using the _public_ key can only be decrypted by matching _private_ key
> * Any message encrypted using the _private_ key can only be decrypted by the matching _public_ key.
>
> `Pros:` Easy key exchange
>
> `Cons:` Slowers, more complex
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/50db1a1c-8908-4517-a5d3-2c4ae7f87b43)

> ## `Digital Certificates`
>
> Q: How do you share public keys?
> 
> A: Generally, we can use `Digital Certificates`
> * Identifies a user or a server (subject)
> * Contains information such as:
> * * the organization's name
> * * the organization that issued the certificate
> * * the subject's e-mail address and country 
> * * the subject's private key 


## Transport Layer Security (TLS)

> ## `What is TLS`
>
> Transport Layer Security (TLS)
> * Cryptographic protocol designed to secure network traffic
> * Layer 6 Protocol (though there is some debate over this...)
> * Relies on both `Symmetric` and `Asymmetric` encryption 
> * * Uses asymmetric encryption to exchange a symmetric key
> * * Uses symmetric encryption to encrypt the rest of the communication
> * * Best of both worlds

> ## `How TLS Works`
>
> 1) Client and server go through the usual 3-way handshake 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/3faf4f0a-d53a-4ad5-831f-eb63e056a63a)
>
> 2) Client sends a `Client Hello` message containing:
> * The versions of TLS it supports
> * The session ID to use for the connection
> * A random number to use for symmetric key encryption later 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/bfb0f97d-c891-4bcb-a173-3136a1ce795e)
>
> 3) Server responds with a `Server Hello` message containing:
> * The version of TLS to use for the connection
> * A second random number for symmetric key encryption
>
> 4) The server sends a digital certificate containing its public key
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/ac52c2c4-7600-4e51-8620-9dd55aa54694)
>
> 5) Server sends a `Server Hello Done` message to indicate that its finished
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/774ea5a9-42c1-49a1-a364-869f348d44c9)
>
> 6) The client sends a `pre-master secret` to the server.
> * This secret is encrypted with the server's public key, so only it can read it.
> * The `Master Key` for the session can then be generated using the pre-master secret and the random numbers exchanged earlier.
> * This is the symmetric key used for the rest of the connection 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e6b97a21-4763-4ad3-8001-c552f61f307e)
>
> 7) Client sends a `Handshake Finished` message to indicate that it's done and ready to encrypt data
>
> 8) The server will then send its own `Handshake Finished` message
>
> 9) We can send encrypted data now!
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/9b067c22-5da3-4599-8b79-2cd656bae707)

> ## `How TLS Works`
>
> What TLS Doesn't Protect/Encrypt
> * IP Address of Client and Server
> * Ports of Client and Server
> * The relative size of the files/sites you receive
> * The DNS request your browser may have made to connect to the server 
>
> `Certificate Authorities (CAs)`
> * Entitles that issue digital certificates to organizations
> * Act as a trusted third party
>
> Many of these CAs are backed into your browser, so it can automatically choose who ( and who not) to trust
>
> You can generate self-signed certificates, but browsers won't trust them by default. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-NET-215-Network-Protocols/assets/113251856/e4fe2b22-729d-47af-a691-2c8648293290)



