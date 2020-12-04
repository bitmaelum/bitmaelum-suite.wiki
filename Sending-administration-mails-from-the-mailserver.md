Sometimes we need to send messages to others when things go wrong. For instance, a mail has bounced / could not be delivered.

Since we don't know the actual user who has send the message, and even if we did, we cannot use it since we don't have their private key, we must send it through somebody else.

We already have something like this in place with the on-behalf keys.

* A mail cannot be delivered, or something happened that we must send a message back to the sender.
* The mail server creates a message:

   ```from: <server routing id hash>
   to: <recipient hash>
   type: "server-message"
   client_signature: "server priv key signed"```
  