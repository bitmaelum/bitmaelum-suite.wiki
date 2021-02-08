Since the catalog, blocks and attachments are symmetrically encrypted an encrypted key found in the header, only the recipient with that async private key can actually decode the catalog, blocks and attachments. Not even the sender can decrypt the blocks after the symmetric key is destroyed. Therefore it's not trivial to have a system that deals with multiple recipients.

Proposal:

 - Each recipient gets their own header file, with the SAME symmetric key encrypted with the recipients public key. A client can send multiple headers to a mailserver, but each mail server will only send one single header to the destination mailserver.

 - When sending multiple headers, the consecutive headers are marked with header-001, header-002. We probably want to limit the number of headers to send to a specific number. (Sending large mailinglists would mean multiple uploads?)

 - sending mailservers will receive catalogs, blocks, attachments and headers in random order. It might be possible that we send a few headers first, then the catalog, some blocks, a few headers again, and finally an attachment. The sending server must deal with this but ALSO be able to start sending things when all info is present (when we have all the blocks, attachments and the catalog). This is done by sending the meta-information on what we are going to upload with a ticket.
So if there are X blocks, there will be a definition of X blocks (their UUIDs) in the ticket. This will let the server know when all the blocks (+ catalog) are uploaded. At that point, whenever there are header files, it can start delivering complete messages. 

 - There is currently no provisioning to deliver multiple headers to a mailserver. However, we can implement this in a later version. This would mean changes in the delivery but also in the sending. This is also a problem, because we can send multiple messages with only a single-proof-of-work.


