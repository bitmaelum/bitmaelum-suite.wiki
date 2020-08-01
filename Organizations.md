Organizations are the last part of an address.

An organization can be accessed the same way as a regular account, but with just a bitmaelum@ in front:
  
  bitmaelum@microsoft!
  bitmaelum@apple!
  bitmaelum@facebook! 

This address holds all the organization information. For instance, if you are allowed to actually register, if you may register from another domain etc.


- Problems / Challenges with organization accounts:

   - we assume hostile servers. The information must be somehow be verified by signature of the private key of the bitmaelum@..! account.
   - adding users work the same way as regular invites.
   - a server could accept invites to organizations it is not allowed to host. How do we deal with this? Should we check on the recipient's email?
   - we should be able to expire accounts. This could be done by expiring through a signed command from bitmaeulum@..! account to the resolvers?
   - bitmaelum@..! account has additional information about the organization. Should this info be added to the mail server? if not, where then?
   - what happens when we have an organization account that we host on a rogue server. Should this be information that will be checked at the organization account?



An organization should be verifiable. For instance, by signing the organization account with an X509 certificate of the domain.

Something like:

     organization:
       name: Microsoft Coorporation
       country: US
       domain: microsoft.com
       signed by: microsoft.com cert

It should not be possible to generate an account inside an organization. When creating an account for an organisation (like: `joshua@microsoft!`, it should contact the `@microsoft!` organization and ask if this is allowed. 

      Client: resolve @microsoft!
      Server: @microsoft! is at bitmaelum.microsoft.com
      Client: POST bitmaelum.microsoft.com/sign/joshua@microsoft!
      Server: signature is SHA256:12345678910
