<dl>
<dt>Address</dt>
<dd>A BitMaelum address to unique identify an account. ie: `john!` or `john@example!`.</dd>

<dt>Hash or HashAddress</dt>
<dd>A BitMaelum address hashed with an algorithm that results in a large hexadecimal number. It's possible to convert from address to hash addres, but not from hash address to address back.</dd>

<dt>Routing</dt>
<dd>An IP address, or hostname that points to a BitMaelum server.</dd>

<dt>Key server</dt>
<dd>A server that holds routing information for accounts. It also contains the public keys for the accounts.</dd>

<dt>BitMaelum server</dt>
<dd>A server that can send and receive emails. All mails are sent and stored in encrypted form which means that no BitMaelum server can actually read the mails it processes. Currently, the only BitMaelum server is `bm-server`.</dd>

<dt>BitMaelum client</dt>
<dd>A client that contains bitmaelum accounts, can send and receive emails and actually decrypt them. There is currently only `bm-client`, but there could be many other clients at a later stage.</dd>

<dt>Public Key</dt>
<dd>The public key of a RSA, ECDSA or ED25519 keypair. It is used to verify data signed with a private key. Only RSA keys can be used for actually encrypting/decrypting data.</dd>

<dt>Private Key</dt>
<dd>The private key of a RSA, ECDSA or ED25519 keypair. It is used to sign data which can be verified with a public key. Only RSA keys can be used for actually encrypting/decrypting data.</dd>
</dl>