Organizations are the last part of an address and they have their own rules on how and when to accept new mail accounts.

FOr instance, an organization might prohibit creating new accounts on servers beyond their control. This for instance allows an organization to only host their email on their own servers.


An organization automatically generates a few special addresses:

    _config@<organization>!            # Hold configuration of the organization which can be downloaded
    _sign@<organization>!              # Address with public key that is used for signing user accounts
 
This address can be found on the key resolver and allows us to download a configuration with information about the organization.

config {
  allow_servers: {
    ... list of servers that are allowed to register
  }
}


# Creating a new organization

* Step 1: request an invitation token for a server

* Step 2: create organization

       ./bm-client create-organisation --name acme-inc --invite-token <token> --server bitmaelum.acme-inc.com

* Step 3: configure organization

       ./bm-client organisation-set --organisation acme-inc --key single_server_registration --value true

* Step 4: request invitation token for regular user

* Step 5: create account

       ./bm-client create-account --name user@acme-inc! --invite-token <token> --server bitmaelum.acme-inc.com



# Verifications

Q: How can we be sure an address is really part of the organization:
A: the organization signs with a private key from _sign@org! that can be verified by checking it's public key by anybody. The keyserver does not accept organisation keys that are not signed with the public key from _sign@org!

Q: how do we sign this? 
A: the creation process should contact the organization mail-server that holds _sign@org! and call the /organisation/<id>/sign method. This will return a signature OR will fail if we are not allowed.

Q: How do we remove a user?
A: can we remove a user? Could we remove the email address from the organization without consent from the user? In that case, we probably need to add a list of keys that are allowed to modify keys on the server.


# Problems / Challenges:
   - a server could accept invites to organizations it is not allowed to host. How do we deal with this? Should we check on the recipient's email? 
   - what happens when we have an organization account that we host on a rogue server. Should this be information that will be checked at the organization account?