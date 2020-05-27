# Users and Organisations

Instead of email addresses, we should use IDs. This could be something like a handle like 

	`user!organization` 

or something. We should be able to differentiate between users of an organization and an organization itself.

Like domain-names, it's possible to have organizations to which users belong. This way we can differentiate between John at organization 1 and john at organization 2.

Users and organization names should be [a-z0-9\-\.], case insensitive. Users have a minimum of 3 chars. Organisations have a minimum of 2 chars.

All chars are ascii-7 encoded (only one byte per char is used). This means that we do not accept non-ascii chars (like emoticons, umlauts, accents etc) (Why not? Would this make things easier for users? How does email do this?)

Good:

    joshua
    jthijssen
    joshua.thijssen
    jay
    joshua-thijssen

Bad:
    fo
    fo_bar
    !kadfs
    [{]]1}}
    

# Should organisations have sub-organisations?

for instance:

  john!finance.acmecorp
  
  
# Catchall?
Catchall is not possible anymore, as every address must be identified. (it's possible to have different mailservers for different users)

It might be possible to send email to a generic address:

	!acmecorp
	
This would receive on a dedicated mailbox. This means that the user part may be empty when using a (sub)organisation.



# Finding public keys from senders and receivers
When creating an email, it's possible to do this offline. Since these emails cannot be send anyway, they remain in the users' outbox until a connection is available to the sender's account.

At this point, the mail client can ask the mail server for public keys for the receiver(s). These are either cached or found by a DHT system called Kademlia. This is a peer-to-peer system running on mail servers that are connected to each other.

Since we need a bootstrap to get onto Kademlia, a list of peer hubs should be available online. Think of this as the root-servers of DNS.


Users have a minimal length of 3 chars. Organizations have a minimal length of 2 chars. Note that due to the nature of sending emails, it's still possible to generate and publicize accounts of less.


# Who can register an account
A mail server can accept the registration of accounts. This can be done for everybody (any handle/organization is welcome), or strict (only certain organizations are welcome) or whitelisted (only certain handle/organizations are welcome)

# Validation of users
Users are not validated and are as-is. As soon as a user registers on a mailserver, it can create a verified account by signing the account with its private key (TODO: is this not an open-proxy kind of system, where hostiles scan mailservers, create accounts and send (illegal) data to others?)

# Validation of organizations
Let's assume we're AcmeCorp and have the following handle:

     info!acmecorp

what stops me from setting up my own mailserver and create the account `service!acmecorp`?

Theoretically, nothing, so we should be able to make sure that we cannot do this. One way maybe could be to have a "postmaster@acmecorp" account on each organisation. Since this is an mail address, we can fetch information, like its public key, but also organization information. 

We could let `postmaster@acmecorp` SIGN any accounts from `acmecorp` domain. If not signed, it cannot be used for sending and receiving.

TODO: how would signing work? Is this just another call on the mailserver:

     /account/<hash:postmaster!acmecorp>/organisation/enrol

How can we start organisations?
Organisations should have a very high proof-of-concept. It should take hours before an organisation is created just to make sure we don't flood the network with organisations (TODO: what happens if it does? Does it matter).

# Trust your organisation
Organisations should be able to be verified. For instance, how do we know that acmecorp organisation is indeed acmecorp?

One way would be through signing with the X509 certificate of the domain.

The mailclient could then display the certificate name found in the cert(and maybe even domain name, but that should not really interessting)

This will leverage the certificate network of x509 certificates (could we even automatically generate certificates through AcmeProvider?)


# How to deal with double/fake accounts?
Creating an account requires CPU effort. For every account that is available to the outside world, a proof-of-work should be completed. Mail servers can define how many bits of work are needed before an address is accepted.

Accounts should be signed: we should always know for sure that the sender is actually the sender.

TODO: Could an account be created called `not-a-spam!my-corporate-bank` and send you phising mails?





