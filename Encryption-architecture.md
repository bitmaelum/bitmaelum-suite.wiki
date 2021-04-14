This page identifies all the encryption system used in BitMaelum:


# Vault
This chapter defines how the vault is encrypted. The vault holds all account information such as private keys that are used for communication on the BitMaelum network.

In theory, the vault is an optional part of BitMaelum. It is used for many tools and readers, like bm-mail, bm-bridge and bm-client, but custom readers can use their own methods of storing account information in a private environment.

## Vault container
The complete vault is encapsulated in a structure called an `EncryptedContainer`. It uses AES256+CTR. This means that the nonce/IV must NEVER be reused for the same key. It should be accompanied by an HMAC system.

This structure contains the following information:

    type    string
    version int
    data    []byte
    salt    []byte
    iv      []byte
    hmac    []byte

In the case of a vault, the type must be set to `vault`, where the version is the actual version of the vault. There can be multiple backward-incompatible versions of the vault. Upon opening a vault, the system should be able to migrate the existing vault to the latest known version.

Data contains the encrypted bytes of the actual vault data.

Salt is a randomized 64-byte string that will change upon each saving of the vault.

IV is the initialization vector for the encryption/decryption and contains a 32byte randomized key.

HMAC is the SHA256 hmac of the ciphertext, secured with a user's passphrase. This is the same passphrase that is used to generate the AES key.

### Generating the AES key:
We generate the AES key by passing the user's passphrase through a pbkdf2 derivation function with 100002 iterations, the salt, and using a sha256 hash function.

## decrypting the container
First, we check if the actual data is of the correct type (`vault`) and a version we support.
Then, we first check the HMAC to see if it matches the given data block in the vault. If this fails, we must assume tampering with the data and should not encrypt the data.

Next, we derive the AES the same way as when encrypting the container with the known salt. Then we stream the data through the AES decryptor which returns the plaintext of the vault.


***


# Message format

A message consists of at least two files: a header file, and a catalog. The header file consists of information for routing a message, to check its validity and contains an encrypted key for the recipient. A catalog consists of fully encrypted data and can only be decrypted with the decrypted key found in the header. Losing the header will result in not being able to decrypt the message again.

Besides the header and encrypted catalog, there can be 0 or more blocks that contain parts of the message or attachments. 
The message is encrypted at the sender's side before it is sent over the wire. Upon receiving the message on the sending server, it will add a server signature to the header so the receiver can be used to validate the sending server. 

## Header
The header contains information to decrypt the catalog. For this we need the following information:

  - crypto (string)
  - transaction ID (string)
  - encrypted key ([]byte)
  - checksum (list of checksums)

First, the catalog checksums are checked. There can be multiple checksums (sha256, crc32, md5, etc). All given checksums should be checked.
If the checksum fails, the message should not be decrypted.

Depending on the crypto, we can use different mechanisms to send messages. Default, we use a AES256+CTR (note: should we use a hmac).

The encrypted key is encrypted with a public/private keypair. The public key pair of the recipient is used to encrypt the key. This key pair could be either an RSA (2048/4096), an ecdsa (P384), or ed25519. 

### RSA keys
The RSA key can be used as-is to encrypt the key with the recipient's public key (as retrieved from the key resolver), and can thus be decrypted by the recipient's private key. The key is encrypted through pkcs1-oaep (older messages did some encryption with EncryptPKCS1v15.

### ecdsa 
TODO: key_ecdsa.go returns false on CanDualKeyExchange(), however, there is provisioning for dual key exchange in the Encrypt() function.


### ed25519 / x25519
Ed25519 is a signing algorithm and by itself cannot be used for encryption. There is a DH function called X25519 based on this curve. However, this has the drawback that it will always result in the same encryption key for a sender/recipient pair. (TODO: does this result in the same cipher on a plaintext, because of the padding/randomization in there?)

Instead, we use a dual key exchange mechanism, which is basically an implementation of ECIES. We generate an intermediate DH key which we encode in the transaction ID. Only the sender and the recipient's DH key can generate together with this transaction ID the correct shared encryption secret. Since the transaction ID will always be different, each encryption key will be different too.


## Catalog decryption

Once we have decrypted the key from the header, we can use this key, together with the IV to decrypt the catalog through AES256+GCM (AEAD). A catalog consists of all meta-information about a message: time, subject, sender/recipient name, size, number of blocks, etc.
For each block, there is additional information: a list of checksums for each block, a key, and IV. Note that the key, in this case, is NOT encrypted (TODO: I don't think it needs to be).

Because each block is encrypted with a random key/iv, it means that when the same data inside a block will be sent to different users, or even to the same user, will result in a different ciphertext. The block will not be padded though and will thus leak information about size. (TODO: could/should we use a padding mechanism of some kind for this?)

### Multiple recipients
It's possible that a message has multiple recipients. In these cases, there is still just one catalog and one or more blocks, but a different header for each recipient. Each header contains the same decryption key but encrypted with the recipient's public key. There is no header that contains multiple decryption keys.


***


# Communication

Communication between client/server and server/server will ALWAYS take place over an HTTPS (HTTP over TLS) channel. TLS 1.3 or higher should be accepted, but not any lower. 

Any authenticated communication between a client and server takes place with JWT bearer tokens. These tokens are signed with the user accounts private key.

***

# Store

An upcoming feature of BitMaelum is the encrypted store. 


***

# OTP 

OTP allows users to log in to sites with just a single code that changes every 30 seconds.

OTP uses a key exchange on ECDSA/ED25519 keys to do a key exchange (ED25519 keys are converted to X25519 before we can do the key exchange).
From this point, we hash a 30-second time interval + secret code through sha256 and retrieve an OTP code from this code.

***

# Miscellaneous

Because we should allow BitMaelum to use different (better) keys in the future, we do not pin ourselves to a specific key. For this to work we have encapsulated all key functionality in the `bmcrypto` package. Here we can generate different key types and have generic functionality for encryption and signing. Pretty much no functionality in BitMaelum knowns about the actual implementation of keys.