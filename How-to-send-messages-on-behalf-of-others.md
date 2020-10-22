Sometimes you want to be able to send mail on behalf of others. This can come in handy when using tooling for instance. Suppose you have a number of apps running that will send emails for notification or transactional purposes. You want to use your "info@myapp!" address for this. 

Normally, sending emails would mean we need to copy the private key to each app in order to let it send mail. This could be tricky, as now your private key is published at multiple places.

So instead, we use a "on-behalf" key system and works the following way:

 - You create an account API key for each app with permission `send-mail`.
 - Each app will receive the API key.
 - Each app will generate a own keypair.
 - The account holder will sign each keypair into a on-behalf key.
 - The app can now send messages with the API key. It will add the "onbehalf" key so the message can be authenticated by the receiver (and mail servers).