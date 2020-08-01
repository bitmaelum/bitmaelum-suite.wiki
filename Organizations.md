Organizations are the last part of an address.

An organization can be accessed the same way as a regular account, but with just a bitmaelum@ in front:
  
  bitmaelum@microsoft!
  bitmaelum@apple!
  bitmaelum@facebook! 

This address holds all the organization information. For instance, if you are allowed to actually register, if you may register from another domain etc.





An organization should be verifiable. For instance, by signing the organisation account with a X509 certificate of the domain.

Something like:

     organisation:
       name: Microsoft Coorporation
       country: US
       domain: microsoft.com
       signed by: microsoft.com cert

It should not be possible to generate an account inside an organisation. When creating an account for a organisation (like: `joshua@microsoft!`, it should contact the `@microsoft!` organisation and ask if this is allowed. 

  Client: resolve @microsoft!
  Server: @microsoft! is at bitmaelum.microsoft.com
  Client: POST bitmaelum.microsoft.com/sign/joshua@microsoft!
  Server: signature is SHA256:12345678910


- An organisation signs each account inside the organisation.
- An organisation should be able to retract an account (how?)
- how does the signing work? Is it an automated system? Does it mean we need a private key at the server? (do we want this?)
