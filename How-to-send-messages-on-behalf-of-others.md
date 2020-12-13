Sometimes you want to be able to send mail on behalf of others. This can come in handy when using tooling for instance. Suppose you have a number of apps running that will send emails for notification or transactional purposes. You want to use your "info@myapp!" address for this. 

Normally, sending emails would mean we need to copy the private key to each app in order to let it send mail. This could be tricky, as now your private key is published at multiple places.

So instead, we use an authorization key system and works the following way:

 - Each app generate a keypair
 - The public key gets signed by the originator (the account you want to send on behalf of)
 - The signed public key (the "signature"), gets sent with a message together with the apps public key and the originator account hash. However, the message will be encrypted with the private key of the app, not the private key of the originator.
  
When decrypting a message, the following will happen:
  
 - if a message is sent by an authorized app, it will first check if the signature is encrypted with the origin private key.
 - if this is true, the authorized app public key also send with the message can be trusted for decrypting the message.