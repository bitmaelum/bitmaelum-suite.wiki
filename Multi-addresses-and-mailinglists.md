When sending a message to a single address, it's easy to create a header which a single key/iv for the recipient address.

With a single user:

1. Encrypt blocks & attachments with IVs/Keys
2. Generate the catalog
3. Generate a header for the given user by encrypting the catalog with the public key of the recipient

But what if we have multiple recipients?

1. Encrypt blocks & attachments with IVs/Keys
2. Generate the catalog
3. For each recipient: generate a header for the given user by encrypting the catalog with the public key of the recipient

So basically, sending to multiple users is just generating a custom header for each recipient. However, this is not something a mail server should do: it would mean that the mail server has the unencrypted header (and thus catalog and blocks) of a message. Instead, the mail client should do this.

This means:
- when sending to 1000 users:
- send blocks and attachments to mail server
- send catalog to mail server
- send 1000 headers with key per catalog/recipient