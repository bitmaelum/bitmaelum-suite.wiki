This page identifies all the encryption system used in BitMaelum:


# Vault
This chapter defines how the vault is encrypted. The vault holds all account information such as private keys that are used for communication on the BitMaelum network.

In theory, the vault is an optional part of BitMaelum. It is used for many tools and readers, like bm-mail, bm-bridge and bm-client, but custom readers can use their own methods of storing account information in a private environment.

## Vault container
The complete vault is encapsulated in a structure called an `EncryptedContainer`. It uses AES256+CTR. This means that the nonce/IV must NEVER be reused for the same key. It should be accompanied with a HMAC system.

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
We generate the AES key by passing the user's passphrase through a pbkdf2 derivation function with 100002 iterations, the salt and using a sha256 hash function.


# Message

# Communication

