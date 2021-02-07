Since the catalog, blocks and attachments are symmetrically encrypted an encrypted key found in the header, only the recipient with that async private key can actually decode the catalog, blocks and attachments. Not even the sender can decrypt the blocks after the symmetric key is destroyed. Therefore it's not trivial to have a system that deals with multiple recipients.

Proposal:

 - Each recipient gets their own header file, with the SAME symmetric key encrypted with the recipients public key. A client can send multiple headers to a mailserver, but each mail server will only send one single header to the destination mailserver EXCEPT when there are multiple recipients on that server present.

   So when we have 4 recipients (A, B, C and D), and A, C, D are both located on the same server, the sending mailserver will send header A, C, D to the destination mailserver, together with the catalog and blocks. The destination mailserver for B will receive the single B header, and the catalog and blocks.


 - sending mailservers will receive catalogs, blocks, attachments and headers in random order. It might be possible that we send a few headers first, then the catalog, some blocks, a few headers again, and finally an attachment. The sending server must deal with this but ALSO be able to start sending things when all info is present (when we have all the blocks, attachments and the catalog).

  This would mean we need to move some of the information to the header (namely, what kind of blocks and attachments are present). This is a design issue: do we want the header to be able to know this information? If this is present, then a mailserver knows it has all the info present and can start sending.
