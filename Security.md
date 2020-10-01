I'm in no way a security expert, which makes it scary when trying to create a secure system for dealing with (personal) emails.

These are the things we thought about, or that still pose problems:

  - MailServer to MailServer and Client to MailServer communication uses HTTP over TLS (https).
  - Most things depends on a single RSA key (2048/4096 bits). It is used for the following:
     - logging into the mail server to read emails
     - logging into the mail server to send emails
     - decrypting emails (which are encrypted through its public key)

RSA can be used for encryption and signing. It would be nice if we can use separate systems for both encryption and signing.

  - Once a private key is exposed, the following can happen
    - we can write emails on behalf of somebody
    - we can decrypt the catalog-key inside each message-header, which results in:
    - we can decrypt the blob-keys inside each message-catalog, which results in:
    - we can decrypt each blob of each message
 - Exposing a public key by itself means you need to know the actual email address. The only unencrypted email address reference is a SHA256 sum. 

# Issues we are aware of
We are aware, and still trying to figure out solutions to the following problems:

## Perfect forward secrecy
Since all messages are encrypted with the recipients public key, we cannot guarantee perfect forwarding secrecy. Since these messages are communicated without a direct channel betweeen the sender and recipient, we cannot use systems like DiffieHelman to exchange temporary session keys. 


# What and how are things encrypted?
Encryption works the following way:

- We fetch the public key from the receiver. This can be done by contacting the receiver's mail-server, or maybe even through a DHT system.
- We encrypt with AES-256-GCM the body blocks and attachments of the message. Each with their own key and nonce.
- We generate a catalog with information about these blocks and attachments like checksums, size and keys (keys in the catalog should NOT be encrypted, since the catalog will be encrypted as well and we encrypt the catalog key in the header per recipient).
- We encrypt the catalog with AES-256-GCM.
- We create a message header, with the checksum and size of the catalog, together with the key that is encrypted with the public RSA key of the receiver.


# Could we?
 - Private key should have a pass-phrase. Can we force this? Theoretically, we can (and do) by encrypting the account key with AES with PBKDF2 key based on the users password.
 - Can we store the private key securely in for instance the OSX keychain for example?
 - Can we decrease the attack surface? When a private key is compromised, we might be able to send/receive emails (provided we also know the actual email address for this private key), but can we somehow make sure we can't decrypt the emails?
 - Could every email be encrypted with a different key (like DH?). Could we use for instance a key derivation function to generate keys? How would this work?