So send a message to a server, either as a client sending an outgoing message, or a server passing a message to a destination server, it must be done with authorization with a ticket.

A ticket is simply an ID that is connected to the tuple <from-hash, to-hash, subscription-id>. If there is no subscription ID available, this is empty.

       {
          ID               string
          From             address.Hash
          To               address.Hash
          SubscriptionID   string
          Pow {
             Bits  int
             Data  string
          }
          Valid            bool
       }

When a client composes a message and sends it to the outgoing server, it will fetch a ticket through authenticated access. These tickets are always valid and thus can be used straight away to send the message to the outgoing server.

A server sending a message to another server will fetch a ticket through unauthenticated access. If the tuple <from-hash, to-hash, subscription-id> is known on the server, it will respond with a valid ticket. If no subscription id is present, or the tuple is not known on the server, it will respond with an unvalidated ticket.

The requesting server can validate the ticket by supplying proof-of-work based on information found in the ticket. The amount of work that needs to be done is located in the ticket.

Once completed, the ticket is resubmitted to the requesting server, and if found correct, it will issue the same ticket back, but validated. From this point on we can use the ticket for sending the message to the server.

