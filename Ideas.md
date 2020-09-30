# Users and Organisations

Instead of email addresses, we should use a more generic address. This could be something like a handle like 

	`user@organization!` 

or even without an organization: 

        `user!`

Like domain-names, it's possible to have organizations to which users belong. This way we can differentiate between John at organization 1 and john at organization 2.

Users and organization names should be `[a-z0-9\-\.]`, case insensitive. Users have a minimum of 3 chars. Organizations have a minimum of 2 chars.

All chars are ASCII-7 encoded (only one byte per char is used). This means that we do not accept non-ASCII chars (like emoticons, umlauts, accents, etc) (Why not? Would this make things easier for users? How does email do this?)

Current regular expression to validate BitMaelum addresses:

      (^[a-z0-9][a-z0-9\.\-]{2,63})(?:@([a-z0-9][a-z0-9\.\-]{1,63}))?!$

Good:

    Joshua!
    jthijssen!
    joshua.thijssen!
    jay!
    joshua-thijssen!
    jay@my-organisation!

Bad:

    fo!
    fo_bar!
    !kadfs
    [{]]1}}
    

# Should organizations have sub-organizations?

for instance:

       john@finance.acmecorp!
  
  
# Catchall?
The catchall is not possible anymore, as every address must be identified. (it's possible to have different message servers for different users)

It might be possible to send a message to a generic address:

	@acmecorp!
	
This would receive on a dedicated mailbox. This means that the user part may be empty when using a (sub) organization.
NOTE: this would make it a special address. Do we want this?



# Finding public keys from senders and receivers
When creating an email, it's possible to do this offline. Since these emails cannot be sent anyway, they remain in the users' outbox until a connection is available to the sender's account.

Since finding public keys is difficult to do decentralized (can we leverage DHT for this?), we use a centralized server for now. This server is running at https://resolver.bitmaelum.org 


# Who can register an account
A mail server can accept the registration of accounts. This can be done for everybody (any handle/organization is welcome), or strict (only users in certain organizations are welcome) or whitelisted (only certain handle/organizations are welcome)

We can create invitations for accounts that expire after a certain number of days. Each invitation is a token. Users are allowed to register that specific account on the server with that token. 


# Who got there first?
What happens if two people try to register the same address. We need some kind of system that allows us to decide race-conditions for instance. For instance, you can register your twitter handle, but as soon as this is registered, nobody else can. Since this system is intended to be decentralized, we need a decentralized way of figuring out if an account exists of not.

(I can hear already things like blockchain and such. How would that even work? What if the chain consists of a gazillion records? Do we need a separate system to manage this?) 

Somehow, it seems inevitable to have a centralized system somewhere. Either a central resolve-server where we can add addresses and as soon as an address is added, nobody else can add that same address (do we need a large proof-of-work in order to create addresses this way in order to combat address hijackers?) Do we need to signup somehow with a (re)captcha?

It might be ok that multiple users "use" the same address. I can setup a "facebook.com" mailserver and add my own facebook email accounts. It's the fact that OTHER mailservers will not use my mailserver to send mail, but rather the one configured in the DNS record of facebook.com. 

In our case, multiple users could use the same address, but only the one registered to the resolve-system will be able to resolve. (standing on the shoulder of giants: seems we are redesigning DNS, and badly?)

# Validation of users
Users are not validated and are as-is. As soon as a user registers on a mailserver, it can create a verified account by signing the account with its private key (TODO: is this not an open-proxy kind of system, where hostiles scan mailservers, create accounts and send (illegal) data to others?)

# Validation of organizations
Let's assume we're AcmeCorp and have the following handle:

     info@acmecorp!

what stops me from setting up my own mailserver and create the account `not-a-pishing-email-account@acmecorp!`?

~~Theoretically, nothing, so we should be able to make sure that we cannot do this. One way maybe could be to have a "postmaster@acmecorp" account on each organization. Since this is a special address, we can fetch information, like its public key, but also organization information.~~

~~We could let `postmaster@acmecorp!` SIGN any accounts from `@acmecorp` domain. If not signed, it cannot be used for sending and receiving.~~

~~TODO: how would signing work? Is this just another call to the mailserver:~~

~~     /organisation/<hash:@acmecorp!>/enrol/<user>/<token>~~

~~Only users that are explicitly invited with a token are allowed to create this account.~~

~~hostile mail-servers: how do we know the organisation did this? Maybe the organisation signs each account with their private key, so we can use the organisation's public key to validate if it's a legal user.~~

~~What happens when an email account is deleted or retraced (person fired or moved to another company?)~~

We are dealing with this with organisation tokens. An organisation generates a token that you must enter in order to register an organisation account. See proposal #4 for more information.

# How can we start organizations?
Organizations should have very high proof-of-work. It should take hours before an organization is created just to make sure we don't flood the network with organizations (TODO: what happens if it does? Does it matter?).

# Trust your organization
Organizations should be able to be verified. For instance, how do we know that acme corp organization is indeed acme corp?

~~One way would be through signing with the X509 certificate of the domain.~~

~~The message client could then display the certificate name found in the cert(and maybe even domain name, but that should not really interesting)~~

~~This will leverage the certificate network of x509 certificates (could we even automatically generate certificates through AcmeProvider?)~~
We will use organisation validations for this. This can be either through DNS (_bitmaelum TXT record with hash of organisation), keybase or gpg (maybe others).


# How to deal with double/fake accounts?
Creating an account requires CPU effort. For every account that is available to the outside world, a proof-of-work should be completed. Mail servers can define how many bits of work are needed before an address is accepted.

Accounts should be signed: we should always know for sure that the sender is actually the sender.

Could an account be created called `not-a-spam@my-corporate-bank!` and send you phishing mails? No, since you cannot control the organisation.
You can, however, create:  `my-phishing-bank!` regular address.



# Setting up webhooks
It should be fairly easy to setup webhooks based on events on your account. For instance, when a message is received. See Webhooks




# Receiving while sending
When sending a large message (for instance, a large number of attachments), you can send the header and catalog first. This is the only thing needed for a reciepient in order to start viewing the mail. So it can send the H & C to the recipient. The recipient can view this info (maybe with some message blocks as well).. and will be notified that an attachment is not yet available.

Maybe we could also do pulls as well?