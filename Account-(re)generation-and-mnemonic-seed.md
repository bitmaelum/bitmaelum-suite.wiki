Each account is accompanied by a private key and public key pair. The public part is used by others to communicate with the account, and the private part is used to decrypt any incoming communication, and the signing of different aspects, like updates on the key-resolver, etc.

Since losing the private key means the account cannot be used anymore, and no recovery is possible, we like to change the way the accounts are generated.

* We generate a 192bit random number (e)
* From this number (e), we generate a mnemonic seed that is easily readable and writable.
* This number is stretched from 192 to 256 bit through a key derivation function (hkdf).
* The number is used as the seed to generate an ED25519 key pair.
* This keypair is the account key pair.

The mnemonic seed is generated through BIP39, which uses English words to generate a random number. Such a mnemonic could be:

    spy thank opera firm damp whale hybrid grow brand steak holiday cable

These words are easily written onto a piece of paper and stored offline.

In case the account is lost, all we need is to regenerate the account keys by typing the mnemonic words. This will result in the generation of the SAME keypair.


We use this system to generate accounts, mail server routing id's, and organizations. The system is only capable to generate RSA and ed25519 (but not ecdsa) keys. Even though RSA and ecdsa can be generated deterministically, the current implementation of key generation in Go does not allow deterministic key generation. Therefore this system cannot be used for generating RSA keys and we rely on a custom implementation (from cloudflare).
