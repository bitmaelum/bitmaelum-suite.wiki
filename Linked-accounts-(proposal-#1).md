In order to minimise the friction when creating organisation accounts we can enforce that the organisation accounts are actually linked accounts to a personal one. This way it will be easier to set them up and the organisation will have the ability to remove the access to it or move it at any time. They also will allow to link personal accounts in case you don't use an old account anymore or because you want to.

## What is a linked account?
A linked account will be basically an account that is associated to another account. When we link `john@acme!` to `john!` all messages sent to `john@acme!` will actually be sent to `john!`. Also `john!` could send messages as if they were coming from `john@acme!`. Basically a new `redirect` field will be added to the resolver.

But not only organisations can link accounts. Also regular users could link their accounts. So if you don't use anymore that fancy `john93747!` because you prefer the `johnsmith!` one, then you can link the old `john93747!` to `johnsmith!`. 

## How to link accounts?
From a user perspective, a way to link personal accounts could be this:
```
john@dev$ ./bm-client link -a john93747! -t johnsmith!
john@dev$ ./bm-client unlink -a john93747!
```
or this one, for organisations
```
john@dev$ ./bm-client organisation account create -a john@acme! -t john!
john@dev$ ./bm-client organisation account link -a john@acme! -t jane!
john@dev$ ./bm-client organisation account delete -a john@acme!
```
Please note that organisation accounts will always be linked accounts, so `routing_id` will be empty.

When you link an account you basically set a new `redirect` field to the resolver pointing to the recipient hash.

## Receiving messages
```
john@dev$ ./bm-client message compose -f someone! -t john@acme! -s "Testing linked accounts" -b "default,Hello!"
```
- When someone send a message to `john@acme!` their client will query for that address on the resolver. 
- The new `redirect` field will be pointing to the hash of `john!`.
- Your client will query the new hash
- It will use the `public_key` to encrypt the message and send it

This way the message is E2EE using the key of the actual recipient. The message will appear as destined to `john@acme!` instead of `john!` so your client can sort the messages appropriately. 

## Sending messages
```
john@dev$ ./bm-client message compose -f john! --as john@acme! -t someone! -s "Replying to someone" -b "default,Hi there!"
```
If `john!` wants to send a message as `john@acme!` then the client needs to set appropriate headers so the message will appear as coming from `john@acme!`.
- The client will use the private key of `john!` to encrypt the message
- It will check that the `--as` parameter is given so it will query the resolver for that address
- If the address is linked to `john!` then it will set the header as from `john@acme!` *Should we set a new `SignedByType`?*
- When `someone!` receives the message, it will see that it's coming from a linked account so it will use the linked account public key to decrypt it

## Questions that arise
### Pros
- no complex organisation stuff anymore on servers (invite tokens, whitelists of organisations etc)
- no key checks for organisations when trying to delete keys
- a good cleanup of the key resolver with the organisational parts (i'm not sure if we need to send both parts anymore)
- we can easily remove a user from an organisation

### Cons
- extra complexity in setting up the symlinking (we need to have extra fields like `redirect = <sha>` and do an extra lookup in the key resolver..  but that transparent for the user
- what about symlink to symlink?
- what about symlink loop  (a to b to c to a)
> We should follow redirects up to a maximum of nested redirects (5?) and check if there is a loop
- **what happen when the organisation links the account to other user? old messages sent by the original user won't be able to be decrypted by the recipients since they can't access the old public key...**
